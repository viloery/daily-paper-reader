---
title: Towards Memory-Efficient Autoregressive Video Generation via Instance-Specific Parametric Absorption
title_zh: 面向内存高效自回归视频生成的实例特化参数吸收
authors: "Xiaomeng Fu, Jia Li, Yiming Hu, Yong Wang, Hayden So, Jiao Dai, Xiangxiang Chu, Jizhong Han"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/6268.pdf"
tags: ["query:token-accel"]
score: 9.0
evidence: 面向自回归视频生成的KV缓存压缩，用参数吸收替代令牌丢弃
tldr: 自回归流式视频生成中线性增长的KV缓存造成显存瓶颈与吞吐下降，而直接丢弃冗余令牌会破坏长程依赖并引发闪烁与身份丢失。本文提出实例特化参数吸收ISPA，将部分全注意力层转为局部注意力层，把历史上下文吸收进模型参数，从而把KV缓存压缩从丢弃转为蒸馏。实验表明该方法在显著降低显存占用的同时保持长时一致性与生成质量，为长视频生成提供了内存高效的推理方案。
source: ECCV-2026-Accepted-Program
selection_source: conference_retrieval
motivation: 自回归视频生成KV缓存线性增长导致显存瓶颈，直接丢弃令牌会破坏长程依赖。
method: 提出ISPA，将部分全注意力层转为局部注意力层，把历史上下文吸收到模型参数中。
result: 在显著降低显存占用与提升吞吐的同时保持时序一致性和身份稳定。
conclusion: 将KV压缩从丢弃转为蒸馏，为长视频自回归生成提供内存高效方案。
---

## Abstract
Autoregressive (AR) streaming models have emerged as a powerful paradigm for long video generation. However, the linearly growing Key-Value (KV) cache poses a significant bottleneck, leading to memory overload and degraded inference throughput. A common compression method is to drop redundant KV tokens, which often breaks long-range dependencies, resulting in temporal flickering and identity loss. In this paper, we propose Instance-Specific Parametric Absorption (ISPA), a novel framework that shifts the KV cache compression from discarding to distilling. The core idea is to transit a subset of layers from FullAttention (F-Layers) to memory-efficient Local-Attention (L-Layers) by "absorbing" historical context into the model’s weights. Specifically, during a brief warmup phase, ISPA monitors the output discrepancy between global and local attention. At the transition point, we solve a closed-form least-squares problem to compute an instance-specific weight modulation that compensates for the missing history. Experiments across architectures (1.3B to 14B) demonstrate that ISPA can remove up to 50% of the KV cache with near-lossless visual quality. We hope this perspective encourages future work to explore parametric memory consolidation beyond external token-level cache management for streaming generative models.

---

## 论文详细总结（自动生成）

# 论文总结：Towards Memory-Efficient Autoregressive Video Generation via Instance-Specific Parametric Absorption（ISPA）

## 1. 核心问题与研究背景

- **背景**：扩散/流匹配模型已成为视觉生成主流，但长视频生成受限于全时空注意力的 $O(F^2)$ 显存与计算开销。自回归（AR）流式范式把视频切分为连续 chunk 逐段生成，理论上可生成任意长度并支持实时推理，是长视频生成的主流路线。
- **核心瓶颈**：AR 模型依赖不断累积的 KV cache 作为“外部 token 记忆”来维持长程一致性，KV 长度随生成线性增长，最终占满显存并显著拖慢推理，丧失实时性优势。
- **现有方案的问题**：沿用 LLM 的 token 剪枝/驱逐思路（如 attention sink、heavy-hitter、SnapKV 类方法）直接作用于视频 KV cache 时不稳定。视频 KV 承载稠密视觉状态，一旦关键历史 token 被丢弃，长程依赖断裂，出现**背景闪烁、结构畸变、身份丢失（identity loss）**。
- **论文的整体立意**：将 KV cache 压缩从“**丢弃（discarding）**”转向“**蒸馏/吸收（distilling/absorption）**”——不再把 KV cache 视为需要反复编辑的外部记忆，而是把部分历史上下文**内化进模型权重**，实现参数化记忆整合（parametric memory consolidation）。

## 2. 方法论：ISPA 框架

### 2.1 核心思想
- 在推理过程中，将部分**全注意力层（F-Layer）**转换为**局部注意力层（L-Layer）**，通过**实例特化（instance-specific）的测试时权重调制**吸收被驱逐的历史上下文。
- 关键洞察：AR 生成过程中，某些层累积的历史信息对后续注意力输出表现为**稳定的上下文偏置**，而非完全动态的 token 级信息，因此可被解析地吸收进线性投影权重，无需保留为显式 KV token。

### 2.2 三阶段流程
1. **双流预热（Dual-Stream Warmup）**：前 $T_{warm}$ 帧（默认 12 个 latent frame）内，同时采集
   - $A_{full}$：使用完整历史上下文的注意力输出；
   - $A_{loc}$：仅使用局部上下文（首帧 sink frame + 当前帧）的注意力输出。
2. **层吸收（Layer Absorb）**：在 $T_{warm}$ 处求解闭式最小二乘，得到每层的权重调制 $\Delta W$ 与重构误差 $\epsilon$，据此动态选出 $K$ 个最“可吸收”的层转为 L-Layer。
3. **内存高效推理（Memory-Efficient Inference）**：被选中的 $K$ 层永久驱逐历史 KV（$K_{hist},V_{hist}$），使用 $W_{new}=W+\Delta W$ 补偿；其余 $N-K$ 层仍保持 F-Layer 以维持全局一致性。

### 2.3 关键公式与算法细节
- **吸收目标（输出投影层上做重构）**：
  $$\min_{\Delta W}\ \|A_{loc}(W+\Delta W)-A_{full}W\|_2^2+\lambda\|\Delta W\|_2^2$$
  其中残差 $R=(A_{full}-A_{loc})W$。
- **闭式解**：
  $$\Delta W=\big((A_{loc})^\top A_{loc}+\lambda I\big)^{-1}(A_{loc})^\top R$$
  默认 $\lambda=0.001$。
- **可行性评分**：$\epsilon=\|A_{loc}(W+\Delta W)-A_{full}W\|_F$。
- **非迭代优势**：无需反向传播/梯度优化器，只需在前向过程中累加 $A_{loc}^\top A_{loc}$ 与 $A_{loc}^\top R$，在 $T_{warm}$ 处做一次 $D\times D$ 矩阵求逆，从而保留实时推理流水线。
- **动态层选择（Instance-Specific Selection）**：按 $\epsilon$ 升序排列，取最小的 $K$ 层为 L-Layer，称“测试时结构弹性（test-time structural elasticity）”；高 $\epsilon$ 层承载难以线性吸收的非线性时序依赖，保留为 F-Layer。
- **可重校准**：默认一次性切换；在场景/时序分布剧变时可重新进入双流预热，重算 $\Delta W$ 与层集合（文中仅作机制说明，未做实验验证）。
- **Decomposable Attention（基于 Online Softmax / LSE）**：
  - 局部上下文 $K_{loc}=\{K_1,K_t\}$（首帧作 sink），历史 $K_{hist}=\{K_2,\dots,K_{t-1}\}$；
  - 分别计算 $(O_{loc},LSE_{loc})$ 与 $(O_{hist},LSE_{hist})$；
  - 用 $LSE_{full}=\log(\exp(LSE_{loc})+\exp(LSE_{hist}))$ 及指数权重加权融合，精确重构 $A_{full}$，无需重算注意力；
  - 融合仅涉及 SRAM 标量运算，开销 <1% 执行时间，避免生成巨大注意力矩阵。

## 3. 实验设计

- **被测模型（4 个异质 AR 架构，1.3B–14B）**：
  - LongLive（1.3B，文生视频）
  - Reward-Forcing（1.3B，文生视频）
  - Krea-Realtime（14B，文生视频）
  - LiveAvatar（语音驱动数字人 S2V，仅定性验证）
- **Benchmark 与数据**：
  - VBench-Long 为主；在标准 VBench prompt 之外加入 MovieGen 的复杂全长 prompt；
  - 评测时长：**5s** 与 **30s** 长视频两档；
  - 指标：Aesthetic、Background consistency、Dynamic degree、Imaging quality、Motion smoothness、Subject consistency、Temporal flickering。
- **对比设置**：以同 backbone 的 **Vanilla（100% KV cache）** 为基线，比较 ISPA-0.3 / 0.4 / 0.5（即 $K=xN$，KV cache 降至约 72.5%/63.3%/54.2% 或 75%/66.7%/58.3% 等）。
- **消融实验（默认 LongLive）**：
  1. **No Absorb**（仅局部注意力、无 $\Delta W$）；
  2. **No Sink**（有参数吸收但移除 sink frame）；
  3. **压缩率 $K$**：0.3N–0.7N 随时间变化的 Aesthetic / Image Quality / Quality Score；
  4. **预热长度 $T_{warm}$**：6 / 12 / 18 / 24；
  5. **PTQ 兼容性**：ISPA + W8A8 与 ISPA 的视觉与量化稳定性、延迟拆解；
  6. **S2V 泛化**：LiveAvatar 上的 viseme 同步定性比较；
  7. **显存实测**：不同模型下的 GPU 显存对比。

## 4. 资源与算力

- **论文未明确报告** GPU 型号、数量、训练/推理时长或总计算预算。
- 仅可推断的量化信息：这是**推理时（test-time）方法，无需训练或梯度优化**；预热仅需 $T_{warm}=12$ 个 latent frame；在 Krea-Realtime（14B）上峰值显存降低 **23.7GB**，LongLive/Reward 上分别降低约 45.8%/44.4%（图中标注）；ISPA 带来 1.35× 整体加速（注意力算子内 1.89×），结合 W8A8 达 1.86× 总体加速。
- 因此，算力复现信息不足，是该文在可复现性上的一处欠缺。

## 5. 实验数量与充分性

- **规模**：2 张主结果表（5s、30s）× 3 个文生视频模型 × 3 档压缩率 + Vanilla；4 组消融（组件、压缩率、预热长度、量化）；1 组 S2V 泛化；1 组显存/延迟分析；若干定性对比图（30s 长视频、viseme、量化后视觉）。总体约十余组实验，覆盖架构、任务、时长、压缩率、超参多个维度。
- **充分性**：
  - 优点是跨 1.3B–14B、跨 T2V/S2V、跨 5s/30s 的横向覆盖较广，消融针对性强（直接验证 $\Delta W$ 与 sink frame 的必要性）。
  - 相对不足在于：
    1. **缺少与 token 级 KV 压缩基线（StreamingLLM、H2O、SnapKV、QUEST、RocketKV 等）的定量对照**，仅在 Related Work 中定性论述其不适用；缺少同等 KV 预算下的对比，难以判断相对优势幅度。
    2. 定量评测集中在 VBench 自动指标，缺少人工主观评测/用户研究；S2V 仅给单一定性示例（viseme），无同步性量化指标（如 LSE-C/LSE-D）。
    3. 表 1 中 LongLive 的 ISPA-0.3/0.4/0.5 多项指标几乎完全相同（如 64.47/64.48、95.53 等），存在结果报告粒度/可信度的疑点，论文未解释。
    4. 重复段落（Fig.5 对应文字在 4.3 中出现了两遍，内容基本重复），影响严谨性。
- **公平性**：主对比为同 backbone、同 prompt 集的 Vanilla vs. ISPA，控制变量合理；但缺少与竞争压缩方法的同条件比较，公平性验证不完整。

## 6. 主要结论与发现

- **压缩效率**：在 5s 视频上，移除约 50% KV cache 时指标偏差近乎可忽略（多为 ±0.0x–0.1 量级），实现“近无损”压缩。
- **长视频更显著**：在 30s 生成中，1.3B 模型仅有轻微下降，而 14B Krea-Realtime 在较高压缩率下**反而提升** Aesthetic（+1.78）与 Temporal consistency（+0.41/+0.27）。作者归因于解析吸收对历史注意力的**噪声过滤/宏观正则化效应**（代价是 Subject consistency 略降）。
- **组件必要性**：
  - 去掉 $\Delta W$（No Absorb）→ 主体形态漂移（Subject Mismatch）；
  - 去掉 sink frame（No Sink）→ 输出过平滑、低保真（softmax 归一化失去稳定基底）。
- **压缩率与预热长度的权衡**：$K\le 0.5N$ 基本无损，$K=0.7N$ 明显退化（非线性动态交互需保留足够 F-Layer）；$T_{warm}=6$ 出现“信息饥饿”导致显著掉点，$T_{warm}\ge 12$ 饱和并贴近基线，12 为精度/时效的最佳折中。
- **工程收益**：显存大幅下降（14B 模型 −23.7GB），使长视频生成在消费级硬件上可行；与 W8A8 PTQ 天然兼容，量化后视觉与质量分数几乎不变，端到端 1.86× 加速。
- **泛化性**：方法对语音驱动数字人生成同样有效，身份与口型（viseme）保持良好，说明“参数吸收”是架构无关的通用机制。

## 7. 优点

- **范式创新明确**：把 KV 压缩从“token 级剪枝/驱逐”重构为“参数化记忆内化”，视角新颖且具启发性（作者明确呼吁后续工作探索参数记忆整合）。
- **无需训练的闭式解**：以最小二乘解析求解 $\Delta W$，避免反向传播与优化器状态，计算仅为一次 $D\times D$ 求逆，工程可实现性强。
- **Decomposable Attention 设计巧妙**：复用 FlashAttention 已有的 LSE 状态，把 local/hist 双路注意力在标量层面融合，精确重构 full attention 且开销 <1%，真正保证“warmup 近乎免费”。
- **实例特化的动态拓扑**：按重构误差动态选层（test-time structural elasticity），适配不同视频序列的时序动态分布，优于固定层裁剪。
- **泛化性验证充分**：覆盖 1.3B–14B、T2V 与 S2V、5s 与 30s、以及量化兼容性，实用性论证扎实。
- **实用收益具体**：给出显存降低与端到端延迟/加速比的实测数据，结论对部署有直接参考价值。

## 8. 不足与局限

- **缺少强基线对比**：未与 StreamingLLM/H2O/SnapKV/QUEST 等 token 级压缩方法做同 KV 预算的定量对比，“优于剪枝”主要依赖论证而非实验证据。
- **预热期成本未充分刻画**：$T_{warm}$ 内仍需完整 KV cache 与双流统计；对短片段或高动态场景（场景切换频繁）会削弱净收益，且“事件触发重校准”只是机制描述，无实验支撑。
- **吸收的线性假设**：方法本质要求缺失历史可由对输出投影的线性调制近似；$K>0.5N$ 或复杂非线性依赖场景下退化明显，适用边界需更精细刻画。
- **默认一次性切换的偏差风险**：若视频后期语义分布漂移超出预热窗口统计，$\Delta W$ 可能过时（$T_{warm}=6$ 的“信息饥饿”已部分暴露该风险）。
- **评测偏差风险**：prompt 来自 VBench + MovieGen，域覆盖有限；指标以自动打分为主，缺少人工评测；S2V 仅有单例定性图。
- **报告严谨性**：部分表格数值在多档压缩率下几乎完全相同、4.3 节存在重复段落，影响结果可信度的判断；缺乏误差棒/多次运行统计。
- **算力与复现信息缺失**：未报告硬件配置、耗时与实现细节（kernel 实现、层数 N、$K$ 的具体取值规则等），复现门槛较高。
- **应用限制**：需要可修改权重的白盒访问（不适合闭源模型/黑盒 API），且权重更新后需管理 in-place 修改的状态，多并发/多实例场景下需额外工程考量。

（完）
