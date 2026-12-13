---
title: 昇腾 910C 部署 DeepSeek V4.1 Flash 笔记
date: 2026-12-10 15:20:00 +0800
categories: [Tech, AI]
tags: [tech, ai, ascend, 910c, deepseek, vllm, codex]
description: 记录 12 月 1 号到 9 号在八模组（16 逻辑 NPU）昇腾 910C 上部署和调优 DeepSeek-V4.1-Flash-1017-w4a8-heretic 的过程，包括半机图桶踩坑、整机通宵横评、社区 8+8 CED PD 分离上线排障，以及最后缩回四模组 DSpark K5 腾卡。
---

上个月刚把四张 910B 跑 `Qwen3.8-Flash-Next` 的过程整理完（见《[四张 910B 部署 Qwen3.8-Flash-Next 笔记]({% post_url 2026-11-21-ascend-910b-4card-qwen38-flash-next %})》），12 月初手头又多了一台八模组昇腾 910C（Atlas A3，共 16 个逻辑 NPU，宿主机驱动 26.1.1），准备把 `DeepSeek-V4.1-Flash-1017-w4a8-heretic` 放上去给实验室和本地工具用。

本以为在 910B 上踩过一轮 `vllm-ascend` 的坑，换到 A3 上能省点事。结果从 12 月 1 号折腾到 12 月 9 号，我们把半机四模组、整机 16 die 的 `DP4/TP4/EP16`、对称 `TP8 Mooncake PD`、社区的 `8+8 CED PD` 全跑了一遍，最后又为了给别人腾卡缩回了四模组 `DSpark K5`。这篇把这九天的实测数据、踩过的坑和最终留在机器上的配置按时间线记一遍。

## 权重和镜像准备

这次用的权重是社区基于 `DeepSeek-V4.1-Flash` 量化好的 Ascend W4A8 版（叠加了 Heretic 去拒答改动），整套目录大约 490 GiB：

- 主干权重共 72 个分片，W4A8 动态量化，占 273 GiB。
- Engram 词表在 `engram_int8/` 下，四个逻辑文件共 206 GiB。受仓库单文件 50 GB 上限限制，下下来的时候有两个大文件被切成了 6 片，直接起服会报错，必须先跑 `reassemble_engram_weights.sh` 校验 SHA-256 并拼回完整文件。运行时用 `--engram-config '{"cpu_offload":true,...}'` 卸载到主机内存里。
- DSpark 草稿权重（`mtpq`）对应模型内置的 3 层 MTP，从主干第 37、38、39 层取隐状态。官方原始 FP4/FP8 分块格式昇腾不认，反量化成 BF16 又要占 28.97 GiB；转成 Ascend 量化格式（路由专家 W4A8、注意力和共享专家 W8A8）后压到 9.90 GiB，分摊到 8 个逻辑 die 上每张卡能多留出 2.38 GiB 给 KV 缓存。
- 剩下的还有 926 MiB 视觉权重、旋转矩阵和索引文件。

官方基础镜像用的是 `quay.io/ascend/vllm-ascend:v0.32.0rc1-a3`（本地实测锁定在 `sha256:a2693e133114a44d6483513004b8e6edc4a54ae3e53a56783111ce2a310e034c`），后面试社区 CED PD 方案时再切对应镜像包。对外入口接在 LiteLLM 后面发虚拟 Key，vLLM 这边加上 `--no-enable-log-requests --no-enable-log-outputs`，聊天原文不落盘。

## 半机四模组调参：撞上 192 图桶悬崖

12 月 1 号到 2 号，我们先只用前半台机器，也就是 0 到 3 号物理模组（逻辑 NPU 0–7），跑 `DP1 / TP8 / EP8`，逐项对比异步调度、静态内核、批次预算（4096 和 8192）、图捕获上限（192 和 384）以及 DSpark5 投机解码。

第一轮 A/B 跑下来，64 并发短输入（64 token）这一档差别最大：

| 配置（均在 0–3 模组，TP8+EP8） | 1 并发单路（tok/s） | 32 并发单路（tok/s） | 64 并发单路（tok/s） | 64 并发聚合（tok/s） | 128 并发聚合（tok/s） |
| --- | ---: | ---: | ---: | ---: | ---: |
| A：async + DSpark5 + 4096 + graph192 | 47.87 | 29.07 | 6.02 | 349.85 | 491.09 |
| B：sync + DSpark5 + 4096 + graph192 | 41.33 | 27.42 | 5.78 | 340.73 | 509.68 |
| C：async + 关 DSpark + 4096 + graph192 | 39.58 | 28.80 | 21.27 | 1,212.47 | 1,771.75 |
| F：async + DSpark5 + 4096 + graph384 | 56.65 | 27.69 | 19.49 | 965.00 | 623.97 |

表里有两个原因很明确。

先看 192 图桶为什么一到 64 并发就突然掉速。开 `DSpark5` 后，每条请求每步要验证 `1 + 5 = 6` 个 token。32 并发时总验证 token 数刚好是 192，能进 ACLGraph 静态图；到 64 并发变成 384，超了 192 上限，整批退回 eager 执行，单路速度从 29.07 tok/s 掉到 6.02 tok/s，TPOT 从 34.4 ms 拉长到 166.1 ms。把图桶上限放宽到 384（F 组）后，64 并发立刻拉回 19.49 tok/s，单并发也从 47.87 涨到 56.65 tok/s。

再看 DSpark 在高并发下的表现。关掉草稿的 C 组，1K 混合输入单并发只有 38.56 tok/s（开了 DSpark5 的 A 组和 E 组能到 68.33 和 74.36 tok/s），但并发拉到 64 和 128 时，关草稿的聚合输出反而冲到 1,212.5 和 1,771.8 tok/s。验证草稿多出来的计算要全 batch 一起扛，低并发时算力闲着，草稿是在白赚带宽；高并发时算力本来就满了，草稿反倒挤占了正常 decode 的预算。

12 月 2 号晚上第一次切现网时还踩了个宿主机内存的坑：旧容器内存没完全释放就起新容器，主机可用内存掉到 6 GiB，护栏脚本直接中止了切换。重启宿主机之后，我们先用 4 模组 `4096 / 384 / async / 关闭 DSpark` 顶住线上，4 到 7 号物理模组继续留空做实验。

## 12 月 3 号整机 16 die 通宵横评

12 月 3 号晚上 8 点 50 分到次日早上 7 点 12 分，趁着晚上没人用卡，我们停掉现网容器，独占全部 8 个物理模组（16 个逻辑 NPU），把手头能配出来的五套形态放在同一把尺子下测了一遍：

- `prod_exact`：半机 DP1/TP8/EP8，256 GB CPU KV，关 DSpark；
- `guarded_matched`：同拓扑，把 CPU KV 收紧到 8 GB；
- `K5`：半机 DP1/TP8/EP8，开 DSpark K5，8 GB CPU KV；
- `全节点 DP4/TP4/EP16`：用满 16 个逻辑 NPU，开 `dp_shared_memory=true`；
- `PD 对称 TP8`：前 8 die 跑 Prefill（eager），后 8 die 跑 Decode（FULL decode 图），走 Mooncake 跨进程传 KV。

测试全程固定输出 1024、`temperature=0`、`seed=9102026`，事先写死 Goodput 门槛（1K/64K/128K 的 TTFT 上限分别为 2/20/40 秒，流式 TPOT ≤ 100 ms），出现复读输出或热测试缓存命中不到 90% 的组直接剔除，不参与排名。

主要的可比结果如下：

| 配置与工况 | 有效/总数 | TTFT P95 | TPOT P95 | 输出吞吐 | 备注 |
| --- | ---: | ---: | ---: | ---: | --- |
| prod_exact，冷 64K×1 | 1/1 | 11.46 s | 27.18 ms | 26.08 tok/s | 4 模组，现网对照 |
| K5，冷 64K×1 | 1/1 | 11.86 s | 13.39 ms | 40.07 tok/s | 4 模组，解码快一倍 |
| prod_exact，冷 128K×1 | 1/1 | 24.34 s | 28.14 ms | 19.30 tok/s | 4 模组 |
| K5，冷 128K×1 | 1/1 | 26.59 s | 12.88 ms | 25.70 tok/s | 4 模组，首字慢 2.25 s |
| prod_exact，热 128K×1 | 1/1 | 3.12 s | 28.21 ms | 32.03 tok/s | 命中 118,016 token |
| K5，热 128K×1 | 1/1 | 3.20 s | 13.79 ms | 59.16 tok/s | 命中 118,016 token |
| 全节点 DP4/TP4/EP16，冷 128K×8 | 8/8 | 108.01 s | 104.17 ms | 59.30 tok/s | 8 模组，双阈未过 |
| 全节点 DP4/TP4/EP16，热 128K×8 | 8/8 | 8.07 s | 34.01 ms | 208.00 tok/s | rank-affinity 复测，缓存 944,384 token |
| 对称 TP8 Mooncake PD，热 128K×1 | 1/1 | 3.40 s | 28.27 ms | 31.68 tok/s | 8 模组，独立补测，缓存命中 90.04% |

跑完这一夜，没有哪一套能同时赢下延迟、吞吐和稳定性。单路解码明显是半机 `K5` 最快，冷 128K×1 的 TPOT P95 从 28.14 ms 降到 12.88 ms，热 128K×1 单路能到 59.16 tok/s，代价是冷请求首字慢了大概 2 秒。高并发吞吐是全机 `DP4/TP4/EP16` 最高，但得做好 rank 亲和路由并且命中热缓存（热 128K×8 跑出 208 tok/s，折合 26 tok/s/模组）；普通随机路由下缓存经常打空，冷 128K×8 也没过 Goodput 门槛。原生对称 TP8 Mooncake PD 证明了远端 KV 交接确实在干活（探针里 P 侧算完 131,072 token、发了 1,035 个块，D 侧 `external_kv_transfer` 实打实涨了 131,071 token），但主矩阵里出了几次复读、也没开草稿，单路速度和半机原配持平，平白多占了一倍卡。

那天晚上顺带踩出两个挺有用的教训。

一个是 256 GB CPU KV 叠静态图编译很容易撞穿 cgroup。原配试验第一次把容器内存和 swap 限在 336 GiB，256 GB 的主机 KV mmap 刚建完，静态图桶编译阶段直接 `OOMKilled`。放宽到 448 GiB 并加上 `op_compiler -j 8` 限并发后才稳住。而且拿 8 GB CPU KV 的 `guarded_matched` 一对比，单路 128K 几乎没有时延差，没必要默认划 256 GB 出去。

另一个是“逐 token 一致”不代表答对了。那晚回归题里有道正确答案是 `27` 的数学题，`prod_exact` 和全节点答 `20`，`guarded_matched` 和 `K5` 答 `24`，四组全答错，从第 9 个 token 开始分叉；128K 大海捞针虽然把 `748291` 找出来了，四组都卡在复读里用满 64 token 输出上限。逐 token 对齐只能看出改动有没有让输出飘掉，不能代替正确率验收。

## 切上社区 8+8 CED PD 分离，以及上线后踩的四个坑

通宵实验刚结束，12 月 4 号早上我看到社区仓库 [chiro2001/deepseek-v4.1-flash-ascend910B](https://github.com/chiro2001/deepseek-v4.1-flash-ascend910B) 的 `a3-ced-pd-v3` 镜像层补丁包。它的切法刚好顺着 DeepSeek V4.1 Flash 的网络结构走：模型虽然有 40 层，但 Decode 需要的全局 KV 源只来自第 2、8、14、20 层（`kv_source_layer_ids`），20 层之后的 SWA 滑动窗口注意力只看最近 128 个 token。

按这个结构拆分 PD 之后，Prefill 容器（die 0–7）只算第 0–19 层加第 20 层的全局源投影就结束，prefill 计算量直接少了一半；Decode 容器（die 8–15）收到 KV 后，先做 128-token 的有界重放补齐上层 SWA 状态，再跑全 40 层 decode 并挂载 DSpark 草稿（草稿依赖主干 37/38/39 层隐状态，P 端根本不算这三层，所以天然只开在 D 端）。

我们留着原来的 `DeepSeek-V4.1-Flash-1017-w4a8-heretic` 权重没动，直接搭上这套 `8+8 CED PD`（D 端开 `DSpark7`，批次预算 8192，每引擎并发上限 4，挂 `v41_decode_guard` 护栏）。停掉 LiteLLM 入口直测了一轮完整压测：

| 工况（CED 8+8 PD + DSpark7） | P 端 Prefill（tok/s） | 中位 TTFT | 中位单路 Decode（tok/s） | 平均接受长度 A |
| --- | ---: | ---: | ---: | ---: |
| 冷 1K × 1（输出 1024） | 8,590 | 0.54 s | 57.58 | 1.63 |
| 冷 64K × 1（输出 1024） | 12,463 | 5.82 s | 101.41 | 3.07 |
| 冷 64K × 4（输出 1024） | 10,617 | 14.45 s | 68.43（聚合 127.32） | 2.32 |
| 冷 128K × 1（输出 1024） | 11,782 | 11.86 s | 49.30 | 1.58 |
| 冷 128K × 4（输出 1024） | 11,478 | 28.61 s | 59.59 | 2.10 |
| 冷 256K × 1（输出 64） | 11,755 | 23.43 s | 101.17 | 3.10 |
| 冷 512K × 1（输出 64） | 10,445 | 51.99 s | 102.82 | 3.42 |

对比前一晚的半机基线，64K 首字从 11.5 秒降到 5.8 秒，128K 首字从 24.3 秒降到 11.9 秒，256K 和 512K 单路接受率高的时候解码能顶到 100 tok/s 出头。当天中午我就把这套 CED 切成了现网默认服务，写进 `systemd`（`deepseek-heretic-ced.service`）管着。

不过一上生产，四天里陆续碰上了四个实打实的故障。

### 全机锁页内存爆 `CANN 207001 / EL0018`

P 和 D 两个容器同时往锁页主机内存塞权重、Engram 表和 DSpark 元数据，很容易触发 `207001`。后来把启动流程改成严格串行：先清宿主机缓存，拉起 Prefill 并在权重加载期再回收一次内存，等 P 就绪后再起 Decode，最后起 proxy；同时给 DSpark 元数据主机 OOM 加上同步拷贝回退，之后启动就没再撞过这个错。

### 1M 边界撞出 `GatherV3` 越界与 `CANN 507035`

压测 `cold_1048512_c1_o64_r1` 贴近 1,048,576 位置表上限时，worker 报 `aclrtSynchronizeEvent` 错误码 `507035` 退出了。翻日志看到位置查表里冒出了 `1,048,576` 和 `1,048,577` 两个越界索引，原因是靠近 1M 边界时 DSpark 往后多猜几个草稿位置，一脚踩出了表外。现网我们先保护性地把上限锁在 512K（实测 `524,224` 输入加 32 输出返回 200，超窗直接 400 拒绝）。12 月 8 号凌晨 4 点安排维护打上草稿边界回退补丁后，确实跑通了 `1,048,512` 输入加 64 输出，8 个 Decode worker 都按预期触发了草稿回退；但 15 条短样本回归里有 1 条没对齐逐 token，按规矩还是继续留在了 512K。

### LiteLLM 后台一直看不到前缀缓存命中

12 月 5 号用着觉得奇怪：服务明明开着前缀缓存，LiteLLM 统计里的 `cached_tokens` 怎么老是 0？查完启动参数才发现 Prefill 侧漏传了 `--enable-prompt-tokens-details`。12 月 8 号重启补上后，Chat Completions 和 Responses 流式接口全都吐出了准确计数，实测同一把虚拟 Key 命中 3,712 token，换一把 Key 首次请求命中 0 token，顺便确认不同用户之间不会串缓存。

### 多图上限和 Decode 防误打护栏

上游脚本默认单条请求最多带 4 张图，多图任务很容易撞上限，改成 `{"image": 1048576}` 并跳过启动期多模态 profiling，实测 6 张内联图全链路通过。另外社区文档里提到的 `--middleware v41_decode_guard.decode_guard` 一定得挂上，用来直接 400 挡掉不带 `kv_transfer_params` 的普通请求，不然一条打错端口的普通请求就能把整个 D 实例打死，重新加载权重得等二十分钟。

顺手还给 LiteLLM 写了套管理员命令，输个名字就自动生成密码建账号并申请虚拟 Key，删账号时顺带吊销 Key，省得老进数据库手动改。

## 12 月 9 号缩回四模组 DSpark K5

8+8 CED 跑单路长文很快，代价是整台 910C 的 16 个逻辑 die 全被 DeepSeek 占满了。到 12 月 8 号晚上，组里其他人要用卡，我自己后面也打算在 910C 上试别的模型，继续独占整机不行。

12 月 9 号凌晨 4 点，我们走 `cutover.sh` 把服务切了回去：停掉 `deepseek-heretic-ced.service`，释放 4 到 7 号物理模组（逻辑 NPU 8–15），只在前 4 个物理模组（逻辑 NPU 0–7）起一套单实例 `TP8 + EP8 + 异步调度 + DSpark K5 + 384 图桶 + 静态内核 + 8 GB CPU KV + SWA 有界重放 + 1M 上下文` 的容器。

留在 0–3 号模组跑生产的核心启动命令（去掉了本地调试和缓存挂载细项）如下：

```bash
docker run -d --name deepseek-heretic-four-card \
  --restart unless-stopped --network host --ipc host --init \
  --memory 400g --memory-swap 400g --memory-swappiness 0 \
  --device /dev/davinci_manager --device /dev/devmm_svm --device /dev/hisi_hdc \
  --device /dev/davinci0 --device /dev/davinci1 --device /dev/davinci2 --device /dev/davinci3 \
  --device /dev/davinci4 --device /dev/davinci5 --device /dev/davinci6 --device /dev/davinci7 \
  -v /usr/local/dcmi:/usr/local/dcmi:ro \
  -v /usr/local/bin/npu-smi:/usr/local/bin/npu-smi:ro \
  -v /usr/local/Ascend/driver/lib64:/usr/local/Ascend/driver/lib64:ro \
  -v /usr/local/Ascend/driver/version.info:/usr/local/Ascend/driver/version.info:ro \
  -v /etc/ascend_install.info:/etc/ascend_install.info:ro \
  -v /usr/local/Ascend/driver/tools/hccn_tool:/usr/local/Ascend/driver/tools/hccn_tool:ro \
  -v /etc/hccn.conf:/etc/hccn.conf:ro \
  -v /data/deepseek_docker/models:/models:ro \
  -e ASCEND_RT_VISIBLE_DEVICES=0,1,2,3,4,5,6,7 \
  -e VLLM_USE_V2_MODEL_RUNNER=1 \
  -e PYTORCH_NPU_ALLOC_CONF=expandable_segments:True \
  -e HCCL_BUFFSIZE=1024 \
  -e HCCL_OP_EXPANSION_MODE=AIV \
  --entrypoint vllm \
  quay.io/ascend/vllm-ascend:v0.32.0rc1-a3 \
  serve /models/DeepSeek-V4.1-Flash-1017-w4a8-heretic \
  --served-model-name deepseek-v4.1-flash-1017-w4a8-heretic \
  --host 127.0.0.1 --port 8900 \
  --data-parallel-size 1 --tensor-parallel-size 8 --enable-expert-parallel \
  --additional-config '{"ascend_compilation_config":{"enable_static_kernel":true,"enable_super_kernel":false}}' \
  --compilation-config '{"cudagraph_mode":"FULL_DECODE_ONLY","max_cudagraph_capture_size":384,"cudagraph_capture_sizes":[1,2,4,6,8,12,16,24,32,48,96,192,240,288,384]}' \
  --async-scheduling --swa-bounded-replay \
  --enable-prefix-caching --enable-prompt-tokens-details \
  --limit-mm-per-prompt '{"image":1048576}' \
  --kv-transfer-config '{"kv_connector":"OffloadingConnector","kv_role":"kv_both","kv_connector_extra_config":{"spec_name":"TieringOffloadingSpec","cpu_bytes_to_use":8000000000,"blocks_per_chunk":1,"ascend_split_worker_pages":true,"eviction_policy":"lru","secondary_tiers":[],"report_context_capacity":true}}' \
  --max-model-len -1 --max-num-batched-tokens 4096 --max-num-seqs 256 \
  --gpu-memory-utilization 0.95 --quantization ascend --block-size 128 \
  --safetensors-load-strategy lazy --no-enable-log-requests --no-enable-log-outputs \
  --tokenizer-mode deepseek_v41 --reasoning-parser deepseek_v41 \
  --tool-call-parser deepseek_v41 --enable-auto-tool-choice \
  --engram-config '{"cpu_offload":true,"dp_shared_memory":false}' \
  --speculative-config '{"method":"dspark","num_speculative_tokens":5}'
```

有三个地方需要注意一下：`--memory 400g --memory-swap 400g --memory-swappiness 0` 留够了 Engram 主机内存加静态图编译的空间，同时避免换到磁盘；`cpu_bytes_to_use` 压在 8 GB，省得撞 cgroup OOM，也给另一半物理模组留出主机内存；如果宿主机是多网卡环境，记得把 `HCCL_SOCKET_IFNAME` 和 `GLOO_SOCKET_IFNAME` 指到实际业务网卡（我们机器上是 `bond0`），顺便把 Triton、vLLM 和静态核编译缓存挂到宿主机，省得每次重启重编。

## 按场景怎么选

这九天试下来，几种形态各有各的用处。如果整台 8 模组只跑这一个模型、长上下文冷输入多且并发不高，社区 `8+8 CED PD + DSpark` 的体验最好，128K 首字压在 12 秒左右、单路解码能贴着 100 tok/s 跑，只要做好串行起服、挂好 `decode_guard`，并留心 1M 边界的草稿越界就行。要是并发经常打到几十路，就把 DSpark 关掉，或者直接上全机 `DP4/TP4/EP16` 配前缀亲和路由，聚合吞吐比开草稿高得多。像我们这种共用机必须留出半台卡的，还是 4 模组 `TP8+EP8 + graph384 + async + DSpark K5 + 8 GB CPU KV` 最省心：冷 128K 解码 TPOT P95 在 13 ms 左右，热 128K 单路近 60 tok/s，4 到 7 号模组也彻底空了出来。

空出来的那四张卡，后面正好可以拿去试跑别的昇腾适配。至于权重名里一直带着的 `-heretic` 后缀，前几天刚翻完源码单独写过一篇（见《[Heretic 原理笔记：权重里的定向投影，以及送别 p-e-w]({% post_url 2026-12-06-heretic-projection-and-tribute %})》），这里就不重复展开了。
