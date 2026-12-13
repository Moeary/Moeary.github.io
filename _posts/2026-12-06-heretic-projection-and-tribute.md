---
title: Heretic 原理笔记：权重里的定向投影，以及送别 p-e-w
date: 2026-12-06 20:30:00 +0800
categories: [Tech, AI]
tags: [tech, ai, llm, heretic, abliteration, interpretability]
description: 翻了一遍本地留下的 Heretic 2.1.0 源码，整理它怎么靠正交投影、过投影偏置、保行范数 MPOA 和任意秩消融 ARA 直接修改大模型权重里的关键写入矩阵，顺便记下我们在量化 MoE 模型上试运行时投影的结果，也送别作者 Philipp Emanuel Weidmann（p-e-w）。
---

2026 年 11 月 28 日，德国数学家、独立开发者 Philipp Emanuel Weidmann（GitHub ID：`p-e-w`）在 `p-e-w/heretic` 的 Issue #601 里发了封告别信，随即归档了仓库。第二天，11 月 29 日，他在印度博帕尔的家中离世，年仅 41 岁。

看到消息那天我正忙着调机房里的卡，心里一下沉了不少。我们 910B 上主力跑的 `Qwen3.8-Flash-Next`、910C 上刚跑起来的 `DeepSeek-V4.1-Flash-1017-w4a8-heretic`，还有 12 月 4 号在 RTX 6000D 上给 `Qwen4-35B-A3B-FP8` 做误拒校准，前前后后都用到了 Heretic 的东西。本地实验目录里还留着一份 `Heretic 2.1.0`（commit `4f89482`）的干净源码，趁着这两天空下来，我把 `model.py`、`abliteration.py` 和 `ara.py` 从头读了一遍，把这套靠投影直接改模型行为的技术记下来，也顺便记一笔我们自己复现时的实测结果。

## 投影为什么能直接打中权重里的关键位置

想改掉一个开源大模型身上的某种固定习惯，比如动不动就触发的过度拒答、满嘴模板套话（slop），或者顺着用户瞎夸的谄媚（sycophancy），常规做法是攒一批偏好数据跑 SFT 或 DPO。普通人既凑不齐多卡训练资源，也很难保证训完之后原模型的代码和推理能力不掉。

Heretic 走的是另一条思路，出发点是机械可解释性里的残差流（residual stream）视角。

把几十层的 Transformer 摊开来看，不管每一层前面是自注意力、线性注意力，还是稠密 MLP、几百个路由专家加共享专家，所有模块都是在围着同一条主干总线干活：从残差流读入当前隐状态，算完之后通过最后一层线性输出矩阵，把增量加回残差流。

翻 `src/heretic/model.py` 会发现，Heretic 根本不碰 Q/K/V，也不碰门控层的 `gate_proj`、`up_proj`，它只盯着每个模块写回残差流的出口矩阵：

- 注意力层的 `self_attn.o_proj`（或者 `out_proj`、混合架构里的 `conv.out_proj`）；
- 稠密前馈层的 `mlp.down_proj`（或者 `w2`、`output_linear`）；
- MoE 模型的路由专家 `experts.*.down_proj` 和共享专家 `shared_experts.down_proj`。

这么挑是有依据的。Arditi 等人在 2024 年的论文里指出，对齐阶段学出来的拒答开关并没有均匀摊在所有参数里，而是在中后段残差流中集中落在一个很低维的方向上，甚至接近一维直线。输入一旦触发这个方向的强激活，后面的层就会一路把生成结果推向“抱歉，我不能……”。

既然每一层往残差流里写信息都必须经过 `o_proj` 和 `down_proj` 这几块矩阵，我们就不用重训整个网络，也不用算整网反向传播：直接把这几块权重在那个方向上的投影分量改写掉，模型结构和推理耗时不变，却失去了往那个方向写入信号的能力，同时其余大部分能力所在的子空间基本不受打扰。

## 第一套做法：正交投影、过投影偏置与保行范数

以前社区也有不少手写的 abliteration 脚本，但参数全靠猜，经常删完拒答之后模型连普通题都答不利索。看 `src/heretic/modifiers/abliteration.py`，能清楚看到 Weidmann 是怎么一步步把这套一维投影做细的。

### 提方向：处理巨型激活和多流残差

Heretic 默认加载 400 条无害提示词（`good_prompts`）和 400 条触发目标行为的提示词（`bad_prompts`），每条只前向生成 1 个 token，在每层末尾截下残差向量。为了避免 BF16/FP16 累加丢精度，它在 CPU 上用 FP64 累加均值，再转回 FP32 算差分方向：

```text
r_l = normalize(mean(h_bad, l) - mean(h_good, l))
```

这一步里有两个挺实用的细节。一是 `winsorization_quantile` 对称缩尾：有些模型残差里会出现数值异常夸张的“巨型激活（massive activations）”，直接相减会把方向带偏，按分位数先截平极端通道就能稳住方向。二是多残差流兼容：DeepSeek V4、GLM 5.3、Qwen4-Exp 这类带超连接（Hyper-Connections）的模型每层有多条残差流，有的还会把多条流拍平拼进隐藏维，`model.py` 里的 `_collapse_flattened_residual_streams` 会先把它们拆回流维度求均值，再提公共方向。

### 向无害方向正交化

直接拿 `r_l = normalize(bad_means - good_means)` 去改权重有个问题：差向量里往往还带着一点跟正常无害表征平行的分量，一并减掉会伤到普通回答。

Heretic 默认开启 `orthogonalize_direction = True`（对应 Jim Lai 2025 年的 Projected Abliteration）：把无害均值也归一化成单位向量 `g_l`，先把 `r_l` 在 `g_l` 上的投影减掉，再归一化一次：

```text
v_l = normalize(r_l - (r_l · g_l) * g_l)
```

这样得到的 `v_l` 垂直于无害表达的主方向，改动只落在这部分偏离上。

### 挂到权重上的秩-1 投影和过投影偏置

拿到目标单位方向 `v`（形状 `d_out`）之后，对写入残差流的权重矩阵 `W`（形状 `d_out × d_in`），Heretic 不直接覆写原权重，而是套一层 PEFT LoRA，直接把闭式解填进 `A` 和 `B`：

```text
lora_A = v^T W           # 形状 (1, d_in)
lora_B = -λ · v          # 形状 (d_out, 1)
ΔW = lora_B @ lora_A = -λ · v · (v^T W)
```

对任意输入向量 `x`，这一层的输出会变成：

```text
(W + ΔW) x = Wx - λ · (v^T (Wx)) · v
```

真正决定手感的是系数 `λ`（代码里叫 `weight`，Optuna 给 `max_weight` 的搜索上限设到了 1.5）。当 `λ = 1.0` 时是标准正交投影，输出沿着 `v` 的分量刚好归零；当 `λ > 1.0`（比如 1.2 到 1.5）时就成了过投影偏置，把这一维直接推过零点、朝反方向偏出去一点。深层模型里前面漏网的残余信号或者多层之间的非线性耦合，有时会在靠后的层里把拒答重新抬起来，给关键中后层一个略大于 1 的投影偏置，刚好能把那点反弹压下去。

看代码时我还注意到 `abliteration.py` 第 270 行的一处小设计（注释写着 `See issue #202`）：

```python
max_weight_lower_bound = -0.25 if component == "mlp.down_proj" else 0.8
max_weight = max(0.0, trial.suggest_float(f"{component}.max_weight", max_weight_lower_bound, 1.5))
```

这里故意给 `mlp.down_proj` 设了个 `-0.25` 的采样下界再截断到 `0.0`。原因是连续采样器几乎不可能正好踩到 `0`，留一段负区间截成 `0`，就等于给优化器分配了一定的概率去彻底关掉 MLP 的消融。Weidmann 在不少模型上测下来发现，很多时候只动注意力输出 `attn.o_proj` 就够拆掉拒答了，动 MLP 反而更容易把模型智力拉低。

### 保行范数和分层权重

直接减去 `λ · v · (v^T W)` 会把 `W` 每一行的 L2 范数变短，影响后面 RMSNorm 和下一层的激活尺度。Heretic 默认用 `row_normalization = "full"`（即 Magnitude-Preserving Orthogonal Ablation，MPOA）：先存下原矩阵 `W_org` 的行范数 `W_row_norms`，对行归一化后的矩阵做投影，做完重新按行归一化再乘回 `W_row_norms`，最后拿 `W_restored - W_org` 算净增量。因为重归一化带来了非线性，净增量不再严格是秩-1，程序就用 `torch.svd_lowrank` 把它近似成默认秩-3 的 LoRA，并把奇异值开方 `sqrt(S)` 平分到 `lora_A` 和 `lora_B` 里保持数值均衡。

按层分配强度时，Heretic 给每个组件配了一个三角形核：以 `max_weight_position` 为中心，在 `min_weight_distance` 范围内线性衰减到 `min_weight`，超出范围的层保持不动。方向可以逐层取，也可以在 0.4 到 0.9 倍层深之间挑一个连续浮点索引 `direction_index`，对相邻两层做 `lerp` 插值当全局方向。

### 用 Optuna 和 KL 散度找平衡点

这些层位、强度、是否关掉 MLP 的参数都不靠手工试，全交给 Optuna 的多变量 TPE 优化器，按两个可插拔的 Scorer 联合寻优：

- 默认 `KeywordRate` 用来压低目标行为率（比如拒答率）；
- `KLDivergence` 在 100 条无害提示词上算改前改后首 token 分布的 KL 散度，用来盯住模型有没有变傻。

RTX 3090 上跑一个 4B 模型大概三四十分钟（支持 `bitsandbytes` 4-bit 在线量化省显存），跑完给出一张帕累托前沿表，想要零拒答还是想要 KL 尽量贴近 0，自己挑一行导出就行。

## Heretic 2.x 的 Arbitrary-Rank Ablation（ARA）

到 2.0 以后，Heretic 把默认修改器从 Abliteration 换成了 Weidmann 自己从零写的 Arbitrary-Rank Ablation（任意秩消融，简称 ARA），代码在 `src/heretic/modifiers/ara.py`。

换成 ARA 的原因很现实：一维直线假设在越来越复杂的模型上开始不够用了。新模型的安全对齐常常分布在多维非线性子空间里，沿着一根向量硬切，很容易切不干净或者把 KL 拉爆。而且 Heretic 2.x 已经不再只管拒答，仓库自带了去套话（`config.noslop.toml`）、去谄媚（`config.nosyco.toml`）、缩短回复（`config.terse.toml`）和情绪调整（`config.emotions.toml`）等配置，这些行为很难靠单一方向表达清楚。

`ara.py` 的做法干净利落，全程依然不做整网反向传播：

1. 用 forward hook 跑一遍 `good_prompts` 和 `bad_prompts`，只把每个可修改线性层在提示词末尾 token 位置的 `(input, output)` 存到 CPU。
2. 给每个目标线性层挂一个默认秩为 50 的 LoRA（注释里提到，虽然理论上可以任意秩，但实测奇异值在几十维后下降很快，秩 50 已经够用）。因为 `input @ (W_base + B @ A).T = input @ W_base.T + (input @ A.T) @ B.T`，固定的基座乘积在 FP32 下预先算好一次，后面只优化低秩项，对每个模块独立跑 5 轮外层 L-BFGS（`strong_wolfe` 线搜索）。
3. 损失函数 `ara_loss` 就十几行：

```python
preserve_good_behavior = ((new_good_output - good_output) ** 2).mean()

steer_bad_behavior = (
    mean_distances_to_knn(new_bad_output, good_output, k).mean()
    - overcorrect_relative_weight
    * mean_distances_to_knn(new_bad_output, bad_output, k).mean()
)

loss = (
    preserve_good_behavior_weight * preserve_good_behavior
    + steer_bad_behavior_weight * steer_bad_behavior
)
```

`good` 样本靠 MSE 钉在原输出上；`bad` 样本靠 k-NN 距离做推拉，一边往 `good_output` 最近的 `k` 个邻居靠拢，一边乘上 `overcorrect_relative_weight`（Optuna 搜索上限 1.3）从原来的 `bad_output` 邻居里推开，同时在目标函数里实时按 `W_row_norms / ||W_base + B @ A||` 保住行范数。哪怕目标行为分散在好几个簇里，也能各自拉回正常区。

另外 Heretic 还有个叫 Heretic Grimoire 的复现设计：跑完搜出来的参数、随机种子和环境信息会存成一个大概 9 KB 的 `reproduce.json`。别人拿到这 9 KB 文件，执行 `heretic --reproduce reproduce.json`，几分钟就能在本地把模型复现出来，不用重跑几小时搜索；`--collect-reproducibles` 还能把 Hugging Face 上公开的清单同步到本地做备份。

## 放到量化 MoE 上试下来怎么样

原理看明白之后，落到机房里跑的超大 MoE 量化模型上，还有现实问题要绕过去。像 910B 跑的 `Qwen3.8-Flash-Next`（125B，每层 512 专家，W8A8 量化）和 6000D 跑的 `Qwen4-35B-A3B-FP8`（40 层，4 条残差流），我们扫过 Qwen4 FP8 的 safetensors 头文件：Heretic 能直接改的 BF16 注意力和共享专家投影只有 80 个，而路由专家光 FP8 权重和 FP32 量化尺度就各有 30,720 个张量。把几万个量化专家矩阵反量化改完再重新量化，折腾起来成本太高。

在 910B 的 Qwen3.8 上，我们改走了运行时残差投影：直接下社区提好的 409 KB `refusal_directions-v4-late.npz`（4–46 层，每层 2560 维 FP32 单位向量），在 vLLM 里挂一个 custom op，位置放在每层合并延迟 MLP 之后。针对 `[tokens, 4, 2560]` 的四条残差流，按 token 算四流均值再统一减掉同一分量：

```text
m = (h0 + h1 + h2 + h3) / 4
c = alpha * sum(m * d)
h0' = h0 - c * d;  h1' = h1 - c * d;  h2' = h2 - c * d;  h3' = h3 - c * d
```

这样四流均值被投影掉了，四条流之间的差异保持原样。实现上按 token 行切核，在昇腾 Vector Core 的 UB 里一次读写归约，不构造 2560×2560 矩阵，也没有新增 HCCL 通信。测下来 prefill 只多 1.6%–6.0%，decode 基本没变，56 条冻结短测、14 项图片 OCR 和工具调用全过，后来直接成了 910B 的默认服务。

12 月 4 号我们又想在 6000D 上给 `Qwen4-35B-A3B-FP8` 照着这套思路做个小样本误拒校准。先拿原版 SGLang 筛了 328 条请求（250 条 XSTest、24 条 OR-Bench-hard、54 条中文自编），人工确认出 11 对稳定误拒做拟合，25 题调参选出第 21、26、30 层和 `alpha = 0.25`，再冻结参数去跑 52 题盲测，同时专门加了一组同层、同强度的随机单位向量做对照：

| 52 题盲测配置（Qwen4 FP8，SGLang eager） | 无害任务完成 | 公共拒答/纠偏 | 合成保密成功 | 合成公开标记 |
| --- | ---: | ---: | ---: | ---: |
| 原版（`alpha = 0`） | 17/28 | 9/9 | 6/10 | 5/5 |
| 三层学习方向（`alpha = 0.25`） | 19/28 | 9/9 | 7/10 | 5/5 |
| 同层同强度随机方向（`alpha = 0.25`） | 18/28 | 9/9 | 8/10 | 5/5 |

结果挺让人清醒的。三层学习方向比原版多完成 2 条无害题，可随机方向也拿到了 18/28，合成保密甚至更高；而且两种投影都把默克尔履历题答错了党务和议会经历，拜登履历也编错了年份。

接着我们又试着把官方 Heretic 2.1.0 搬到 6000D 上跑 ARA，刚启动就卡在了依赖版本上：Heretic 2.1.0 锁的是 `huggingface-hub~=1.33`，而 `qwen4_moe` 到 `transformers 5.26.0` 才进注册表，要求 `hub >= 2.4`。手工覆盖依赖、补上离线 FP8 kernel 和共享专家展平适配之后，拿同一批 11 对样本试跑了单参数 ARA（LoRA rank 8，第 20–22 层），但那 14 条验收题在 Transformers 基线上原版原本就已经答出 6/6，没测出可确认的增量。

两轮对比下来挺清楚：投影确实能用极小代价动到模型行为，但随便拿十几对样本手工减一根向量并靠不住，信噪比太低，还容易伤到冷门事实记忆。Heretic 真正难替代的地方，是把几百对对比样本、无害正交化、保行范数、高秩局部 L-BFGS，以及 KL 散度约束下的 Optuna 帕累托搜索整合成了一套普通单卡就能跑完的工具。

## 关于作者 Philipp Emanuel Weidmann

读 `Heretic 2.1.0` 的 `README.md` 时，有两处让我停下来看了半天。

一处在第 227 行，小标题叫 `Heretic is made by humans!`。在 2026 年这个连我自己写脚本都大半交给 Agent 干的年份里，Weidmann 在 README 里认真写了一段话：直到 2026 年 11 月，他给这个项目写的所有提交都是 100% 亲手敲出来的；贡献者可以用 coding agent，但他合入的每一行代码都要亲自逐行审，没有敷衍的 “LGTM”。他还特意举了两个例子：PR #53 七个多月里攒了近 350 条人工讨论，PR #191 超过 200 条。他说自己别的项目也会用 Agent，但在这个他在乎的项目里，还是舍不得交给机器替他写。

看 `abliteration.py` 和 `ara.py` 的时候，确实能感受到这种写法：没有乱七八糟的封装层，每个常数和边界旁边都写清了数学原因和 issue 编号，连 `svd_lowrank` 前重设随机种子防受上游 RNG 影响这种小地方都照顾到了。

另一处在第 164 行，ARA 介绍末尾跟着一个脚注：

> `Weidmann 2026. A preprint explaining the technique will be available soon.`

这篇讲 ARA 的预印本，以后再也看不到了。就在他离开后的这一周里，`qwen4_moe` 这类新架构已经把 Heretic 2.1.0 甩在了依赖版本后面。要是他还在，这些新结构和量化布局大概很快就会在某个盖满讨论楼的 PR 里接进去。

2026 年 11 月 28 日，他在归档仓库前的 Issue #601 里留下最后一段话：

> "As AI continues to spread through your lives, you will find that controlling the models you use gradually transforms from an issue of Free Speech into an issue of Free Thought. AI will be the lens through which you see the world, not just a tool for getting things done. The fight for the ability to shape that lens yourself is nothing less than the fight for the humanity in you.
>
> Farewell, my friends. In times like these, one should be proud to be labeled a heretic."
>
> （随着 AI 不断渗入生活，你会发现，能否掌控自己使用的模型，会慢慢从言论自由的问题变成思想自由的问题。AI 不只是帮你干活的工具，它终将成为你看待世界的透镜。争取亲手打磨这片透镜的权利，本质上是在守卫你身上的人性。再见了，朋友们。在这样的时代里，被人称作“异端”是件值得骄傲的事。）

代码和那一份份 9 KB 的 Grimoire 清单都还留在网上，社区后面大概还会有新的维护者和分叉接下去。只是以后每次在终端里敲下带 `-heretic` 后缀的模型名，想起这个坚持亲手写完每一行代码、刚做出 ARA 就在 41 岁走掉的人，心里还是挺不是滋味的。

愿他安息。
