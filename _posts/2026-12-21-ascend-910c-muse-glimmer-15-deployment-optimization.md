---
title: 昇腾 910C 部署与优化 Muse Glimmer 1.5 笔记
date: 2026-12-21 21:00:00 +0800
categories: [Tech, AI]
tags: [tech, ai, ascend, 910c, muse-glimmer, vllm, ascendc, codex]
description: 记录在昇腾 910C 空闲的四张物理模组上用 vllm-ascend 部署和优化 Muse-Glimmer-1.5-30B BF16 的过程，包括单模组 TP2 配置、DFlash-2 投机解码实测、手写 Ascend C GEMV 把单模组推到 41.94 tok/s，以及 Static Kernel 复读和多容器绑核冲突两个坑。
---

月初把 910C 上的 DeepSeek 缩回半机四模组（见《[昇腾 910C 部署 DeepSeek V4.1 Flash 笔记]({% post_url 2026-12-10-ascend-910c-deepseek-v41-flash-deployment %})》）后，机器另一半的四个物理模组（8 颗 64 GiB 逻辑芯片）一直空着。12 月 21 号早上我让 Codex 连上去，在空闲卡上试跑了一下 `meta-models/Muse-Glimmer-1.5-30B` 的 BF16 权重，推理引擎选 `vllm-ascend`。

原本只打算跑通看看速度，顺手把单模组部署、DFlash-2 投机解码，以及不带量化的纯 BF16 算子优化都试了一圈，最后单模组双芯从原版 33.12 tok/s 压到了 41.94 tok/s，挂上 DFlash-2 在双模组上跑到了单路 203 tok/s。下面按实际折腾的顺序，把能直接复现的部署参数、几组实测数据和踩出来的坑记一遍。

## 权重、镜像和单模组 TP2 部署

权重由 910C 直接从魔搭下载 [`meta-models/Muse-Glimmer-1.5-30B`](https://modelscope.cn/models/meta-models/Muse-Glimmer-1.5-30B)（修订 `756e0962972550775cf5180e2cc2fe643945ec7e`），12 个 safetensors 分片加配置文件共 25 个文件逐一校验 SHA-256，全量 BF16 权重占 59.55 GB。

这是一个 52 层的稠密多模态模型：隐藏维 6656，FFN 中间维 19968，GQA 32Q / 2KV（`head_dim = 128`），词表 202,048；每 4 层里有 3 层是 2,048 窗口的滑窗 RoPE 注意力，第 4 层是全注意力 NoPE，带注意力输出门控和 `muse_glimmer` 推理解析器。

宿主机驱动 26.1.1、CANN 9.3.0，基础镜像直接拉官方的 `quay.io/ascend/vllm-ascend:v0.34.0rc1-a3`（内置 vLLM 0.34.0 `62d4bc3c`、vLLM-Ascend `f76408ca`、`torch_npu 2.10.0.post7`）。

原版镜像不用改推理代码就能拉起真实权重。离线脚本走默认 `fork` 启动会让子进程初始化 NPU 失败，环境变量里要加上 `VLLM_WORKER_MULTIPROC_METHOD=spawn`。单颗 64 GiB 逻辑芯片（TP1）勉强塞得进去，光权重就占 52.63 GiB（开 `FULL_DECODE_ONLY` 图捕获再占 0.39 GiB），纯文本短测开图后单并发能从 Eager 的 15.29 提到 18.93 tok/s，四并发从 57.41 提到 70.51 tok/s，但卡上剩不下多少 KV 缓存。

实际部署用单物理模组双芯（TP2，两颗 64 GiB 芯片）最合适：带视觉塔每芯权重加载约 29.83 GiB，纯文本约 26.69 GiB，每芯划出 16 GiB 给 KV 缓存就能跑 128K 上下文和图像输入。实测稳妥的 128K 多模态启动命令如下（假设容器只映射了同一模组的两颗 `/dev/davinci*` 设备）：

```bash
export ASCEND_RT_VISIBLE_DEVICES=0,1
export VLLM_WORKER_MULTIPROC_METHOD=spawn
export HCCL_OP_EXPANSION_MODE=AIV
export OMP_NUM_THREADS=4

vllm serve /models/Muse-Glimmer-1.5-30B \
  --generation-config auto \
  --dtype bfloat16 \
  --tensor-parallel-size 2 \
  --no-enable-prefix-caching \
  --max-model-len 131072 \
  --max-num-seqs 16 \
  --max-num-batched-tokens 4096 \
  --kv-cache-memory-bytes 17179869184 \
  --limit-mm-per-prompt '{"image":1,"video":0}' \
  --mm-processor-kwargs '{"max_image_tokens":512}' \
  --compilation-config '{"cudagraph_mode":"FULL_DECODE_ONLY","decode_cudagraph_capture_request_sizes":[1,2,4,8,16]}' \
  --reasoning-parser muse_glimmer
```

这套 128K 默认档单请求流式解码中位数是 34.24 tok/s，图片识别、16 路批量算术和 130,944 token 长文检索开头数字（`73921`，总计 130,980 token，耗时 26.80 秒）都能通过。要是只跑低延迟纯文本，去掉图像参数、加上 `--language-model-only`、上下文收成 4096、KV 减到 4 GiB/芯并只捕 batch 1，单请求解码为 34.34 tok/s。128K 是输入加输出的总上限，16 条并发共用每芯 16 GiB KV，没法 16 路同时满长。这份单模组部署配置我顺手给上游提了个 Recipe PR（[#27491](https://github.com/vllm-project/vllm-ascend/pull/27491)）。

基础部署时撞出了两个实打实的坑，直接避开省得排查：

一个是别在这个镜像上开 `enable_static_kernel`。之前 910C 跑 DeepSeek 顺手开着静态内核没事，到 Muse 1.5 上一开就出毛病：16 道短选择题居然全对，代码题跑分还虚高到 35.17 tok/s，日志里也没报错，但两道带 EOS 的中英文自由推理题全顶满 640 token 停不下来（原版分别是 239 token 答出 `12`、114 token 答出 `150`），中文题同一个 token 重复了 191 次，英文题重复了 149 次。更离谱的是 `temperature=0` 下连发三次同一道代码题，能吐出三条不一样的序列。关掉 SuperKernel 只留 Static Kernel 照样复现，顺手给上游报了 [Issue #27414](https://github.com/vllm-project/vllm-ascend/issues/27414)。

另一个是同一台 910C 上并排起多个 TP2 容器时，记得在 Docker 里用 `--cpuset-cpus` 给每个容器分互斥的 CPU 核。每个容器只挂一张模组，容器里看到的逻辑卡号全都是 `0,1`，`vllm_ascend/cpu_binding.py` 按这两个逻辑号切整机 CPU，结果把四个容器的 `acl_thread` 全绑在了宿主机同一对核（我们机器上是 318 和 638）上。单个实例跑着稳稳 33.7 tok/s，一有邻居容器跑 8K×4 prefill，正在 decode 的实例就被堵在运行队列里干等快一秒（最慢一步卡了 1,110.5 ms，其中 ACL 线程排队就占了 966 ms），速度腰斩到 16.6 tok/s。起容器时划开 `--cpuset-cpus` 后，四个容器错峰压测最大解码间隔压回 30 ms 出头，解码速度稳在 33.69 tok/s。

## TP2、TP4 与 DFlash-2 投机解码

原版跑顺后，拉了官方 BF16 草稿助手 [`meta-models/Muse-Glimmer-1.5-30B-assistant`](https://modelscope.cn/models/meta-models/Muse-Glimmer-1.5-30B-assistant)（5 层 DFlash-2，32Q / 8KV，`block_size = 16`），把 TP2 和 TP4 的普通模式、投机模式拉通测了一遍。

TP2 一开 DFlash-2 启动就报编译错：

```text
ValueError: Split sizes add up to 2304 but got the tensor's size of 3072
```

主模型是 32Q / 2KV，TP2 下局部 QKV 宽度 2,304；草稿模型是 32Q / 8KV，宽度 3,072。`vllm-ascend` 的 QK Norm + RoPE 图融合规则把主模型的切分尺寸错套到了草稿模型上。在 `additional_config` 里把 `fuse_qknorm_rope` 设成 `False` 就能绕过，或者给融合规则补一个形状判断（本地单测 7/7 通过）。

下面这组是每条请求固定生成 512 token（忽略 EOS，预热后三次取中位数，含 prefill）的结果。B1 是一条 Python 代码请求，B4 是 Python、中文数据库、C++、英文科普四路混合的总吞吐：

| 并行配置 | 普通 B1 | DFlash `k=7` B1（接受率） | DFlash `k=15` B1（接受率） | 普通 B4 | DFlash `k=7` B4（接受率） | DFlash `k=15` B4（接受率） |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| TP2（1 模组） | 32.80 | 111.17（57.4%） | 138.08（37.4%） | 125.44 | 223.25（33.8%） | 215.53（18.5%） |
| TP4（2 模组） | 53.29 | 157.24（56.7%） | 201.14（38.9%） | 199.50 | 316.50（34.1%） | 297.28（19.1%） |

给 TP4 `k=15` 叠上 `HCCL_OP_EXPANSION_MODE=AIV` 和形状守卫补丁后，单请求摸到 203.30 tok/s，但四并发降到 292.53 tok/s。

用法和之前在 DeepSeek 上测 DSpark 差不多：单人交互直接开 `k=15`，TP4 能跑到 200 tok/s 出头；并发一上来，草稿接受率从 38% 掉到 19%，验证开销反过来拖速度，把 `k` 缩回 7 反而让 TP4 四路混合总吞吐从 297.28 涨到 316.50 tok/s。按单卡产出算，还是 TP2 更经济。

在 DFlash-2 里还试了一个小算子改动：把候选评分里的两次高级索引换成 `F.embedding`。8 组实卡微测逐位一致，单算子耗时砍了六七成（B1 从 116.71 降到 41.08 μs，B32 从 237.10 降到 70.82 μs），不过放回整机里 TP2 `k=15` 只涨了 0.6%–1.3%（B1 从 138.08 到 139.85 tok/s），影响很小。

另外有件事要注意：三道短问答（算术 `42`、常识 `巴黎`、2,499 token 检索 `73921`）DFlash 全答对了，但在 512 token 长测里，DFlash 和普通贪婪解码的输出序列都有分叉（B1 分别在第 321 和 354 个 token 后开始不同，15 条里 0/15 逐字相同）。不能当成严格逐 token 无损来用，真上生产前还得拿自己的任务跑一遍评测。

## 单模组 TP2 还能压出多少速度

测完 DFlash，我把重心收回到纯 BF16、不开量化和投机解码的单模组双芯 TP2，拿四个空闲模组并行跑消融，看看离双芯显存带宽差多远。每次改动都跑同一套 22 条固定贪婪回归（1 次预热、中英文各 8 道选择题、3 轮 168 token 的 Python 归并代码题、2 道保留 EOS 的中英文组合数学自由题），既对最终答案，也对逐 token 哈希。

### 先算权重账和抓热点

扫一遍 12 个 safetensors 文件头，59.55 GB 总权重里，纯文本单步解码不会扫视觉塔和整张输入嵌入表，真正每步要读的线性投影权重是 53.02 GB（含 2.69 GB 词表头），其中 52 层 FFN 的 `gate_up`（27.65 GB）和 `down`（13.82 GB）占了 41.47 GB（78.2%）。

在模组 0 的双芯上用 2 GiB 缓冲区实测连续拷贝读写带宽，两芯合计 2.506 TB/s（1,253.81 + 1,252.05 GB/s），除以 53.02 GB 投影权重对应的参考上限约 47.27 tok/s。按各层真实 TP2 尺寸跑孤立 ND 矩阵乘相加为 24.17 ms，对应 41.37 tok/s。

再抓实际 TP2 AIV 解码（34.36 tok/s，原版默认通信 33.12 tok/s）的 NPU profiling，单步 29.49 ms 里：

| 算子类别（TP2 AIV 单步解码） | 耗时（ms） | 占比 |
| --- | ---: | ---: |
| `MatMulV2`（其中 FFN 两次投影占约 60%） | 24.51 | 83.1% |
| 两类 RMSNorm | 1.42 | 4.8% |
| `AllReduce`（开 AIV 前为 1.74 ms） | 1.32 | 4.5% |
| `FusedInferAttentionScore` | 1.17 | 4.0% |

开 AIV 把通信从 1.74 ms 压到 1.32 ms，22 条回归逐 token 一致，解码从 33.12 涨到 34.25–34.36 tok/s。后面就算把 AllReduce 耗时清零也就到 35.5 tok/s，大头全卡在 BF16 GEMV 和 FFN 上。

### 普通 NZ 在单层微测和整机里跑出了相反结果

一开始先试了现成的 `weight_nz_mode=2`。拿第 0 层真实权重反复重放做微测，数字看着挺不错：`gate_up` 从 227.72 降到 182.18 μs，`down` 从 115.78 降到 98.39 μs。可一放到整机里，TP2 反而从 33.12 掉到了 32.70 tok/s；只挑微测变快的几块投影做选择性 NZ，跨模组复测一块 34.45、另一块 32.49，完全稳不住。

我们把真实 52 层 FFN 权重串起来（保留 SwiGLU、AllReduce 和层间依赖）对比了一下，马上看清原因：

| 52 层 FFN 串联测试方式 | 原始 ND | 全局普通 NZ |
| --- | ---: | ---: |
| 重复使用同一层权重 52 次 | 19.114 ms | 15.745 ms |
| 使用真实 52 层独立权重 | 19.230 ms | 20.583 ms |

哪怕去掉通信、解除层间数据依赖，这个反转照样出现。单层反复测全吃在片上缓存里了，真实解码每步扫 41 GB 冷权重完全是另一回事。后来改成先转置 BF16 权重再转 `FRACTAL_NZ`（`npu_format_cast(W.T.contiguous(), 29).T`，只留单份权重，显存不变），52 层真实串联确实从 19.25 ms 降到了 17.42 ms，整机从 34.36 提到 36.89 tok/s（+7.4%），代价是浮点累加顺序变了，22 条序列里有 4 条出现 token 分叉（18 道题最终答案不变）。

### 手写 Ascend C GEMV 与分块搬运

既然原厂矩阵乘在冷权重单行解码上吃不满带宽，我让 Codex 用 Ascend C 给 910C 的 20 个 Cube 核手写了一套专用 BF16 GEMV：权重按 `[N/128, K/16, 128, 16]` 预排，L0A/L0B 双缓冲，FP32 累加。

接着从双份权重压成单份权重，再补上分块权重直接跑 Prefill、试融合 SwiGLU、调 `down` 投影分块和 K 块连续搬运，最后扩到注意力和词表投影，几轮四模组消融的实测数据如下：

| 优化阶段（单模组 TP2，BF16，168 token 代码题单并发） | 解码速率（tok/s） | 首 token 延迟（ms） | 加载显存（GiB/芯） | 逐 token 一致 |
| --- | ---: | ---: | ---: | ---: |
| 原版 vLLM-Ascend（默认通信） | 33.12 | — | 26.69 | 22/22（初始基线） |
| 原版 + AIV 通信 | 34.36 | 99.2 | 26.69 | 22/22 |
| 单份预转置 NZ（无自定义算子） | 36.89 | — | 26.69 | 18/22（对 AIV） |
| 单份 Cube GEMV（Prefill 临时还原 ND） | 37.51 | 131.6–148.0 | 26.69 | 18/22（对 AIV） |
| + 分块权重直接 Prefill | 37.57 | 106.2 | 26.69 | 21/22（对单份 Cube） |
| + 仅融合 GEMV 与 SwiGLU | 37.51 | 133.3 | 26.69 | 22/22（对单份 Cube） |
| + 112 列均衡 down + 连续多 K 块搬运（仅 FFN） | 38.95 | 105.4 | 26.76 | 21/22（对单份 Cube） |
| + 扩展至 QKVG、注意力输出与词表头（全套原型） | 41.94 | 130.7 | 26.78 | 17/22（对单份 Cube） |

第一版双份 Cube 权重能跑到 37.61 tok/s，但每芯加载显存从 26.69 涨到了 46.00 GiB，直接吃掉快 20 GiB 显存，完全不划算。压回单份分块权重后显存回到 26.69 GiB，速度也有 37.51 tok/s，可 Prefill 阶段每次都得临时把权重还原回 ND，168 token 的首字延迟从 99.2 拖到了 136–148 ms。后来写了个直接消费分块权重的 Prefill 内核，168 行 FFN 从 1,668.75 μs 掉到 617.75 μs，首字才拉回 105–106 ms，显存也基本没涨。

单独把 GEMV 和 SwiGLU 融进混合核基本没赚到时间。Cube 算完的中间结果依然要经过 39,936 B 的全局内存暂存区同步给 Vector 核，只省了一次 launch，整机解码只从 37.485 动到 37.513 tok/s（+0.07%）。真正顶上去的是调大分块搬运粒度：保持 FP32 累加顺序不变，128 列分块的 `gate_up` 改成每次连续搬 4 个 K 块，`down` 改成 112 列均衡分给 20 个 Cube 核且每次搬 2 个 K 块，52 层 FFN 串联直接从 16.509 降到 15.845 ms（还原回去又回到 16.513 ms），光改 FFN 整机就到了 38.95 tok/s，而且跟改搬运前 22 条序列逐字一致。

最后把这套分块投影扩到 QKVG、注意力输出和 LM Head，两张物理模组独立复测分别跑出 41.894 和 41.943 tok/s（比最初原版 33.12 快了 26.7%），每芯加载显存 26.78 GiB。按每步读 53.02 GB 投影权重折算，有效带宽到了 2.224 TB/s，达到前面双芯拷贝参考值（2.506 TB/s）的 88.7%。

这套 41.94 tok/s 目前只能算本地实验原型。18 道中英文题最终答案都没变（13/18 对），但相对单份 Cube 仍有 5 条过程分叉；FP64 精度测试 322 组过 321 组（唯一超限的近零 SwiGLU 点在未融合路径上也一模一样超限）。代码同时改了 vLLM 模型层和 vLLM-Ascend，写死了静态无偏置 BF16 权重和这组尺寸，不适合直接塞进日常服务镜像。

## 怎么选配置

在 910C 上跑 Muse Glimmer 1.5 30B，日常求稳直接拉官方 `v0.34.0rc1-a3` 镜像，单模组双芯 TP2 开 `FULL_DECODE_ONLY` 和 `HCCL_OP_EXPANSION_MODE=AIV`，关掉 `enable_static_kernel`，同机起多个实例记得给 Docker 配互斥的 `--cpuset-cpus`。单路能稳在 34 tok/s 左右，128K 长文和看图都够用。

如果手头有两张空闲模组、想把交互速度拉高，可以上 TP4 配 DFlash-2，记得把 `fuse_qknorm_rope` 关掉。单人交互选 `k=15` 能跑到 200 tok/s 出头，多并发改 `k=7`（四路总吞吐 316 tok/s），上线前拿自己的业务题补测一遍输出差异就行。至于手写 Ascend C 跑到 38.95 和 41.94 tok/s 那套，用来摸单模组带宽的底挺有意思，平时跑服务没必要为了多这七八个 tok/s 去维护魔改镜像和自定义 `.so`。
