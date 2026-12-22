---
title: Contribution-aware Token Compression for Efficient Video Understanding via Reinforcement Learning
title_zh: 面向高效视频理解的贡献感知强化学习Token压缩
authors: "Yinchao Ma, Qiang Zhou, Zhibin Wang, Xianing Chen, Hanqing Yang, Jun Song, Bo Zheng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39612/43573"
tags: ["query:token-accel"]
score: 8.0
evidence: 基于强化学习的贡献感知视频token压缩以加速推理
tldr: 视频大模型推理中视频token冗余带来显著计算开销，而现有压缩方法多以注意力分数排序保留特征，但注意力分数与对正确答案的真实贡献关系并不明确。本文提出贡献感知的token压缩算法CaCoVID，用强化学习显式优化token选择策略，使其依据token对正确回答的实际贡献进行取舍。实验表明该策略在压缩视频token的同时更好地保持了视频理解性能，为高效部署提供了新思路。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 视频token冗余导致推理开销大，且注意力分数与实际答案贡献之间的相关性并不明确。
method: 提出CaCoVID，用强化学习显式优化以token实际贡献为依据的选择策略。
result: 在压缩视频token的同时更好地保持了视频理解任务的准确性。
conclusion: 表明以贡献而非注意力分数指导压缩可提升视频大模型推理的效率与效果平衡。
---

## Abstract
Video large language models have demonstrated remarkable capabilities in video understanding tasks. However, the redundancy of video tokens introduces significant computational overhead during inference, limiting their practical deployment. Many compression algorithms are proposed to prioritize retaining features with the highest attention scores to minimize perturbations in attention computations. However, the correlation between attention scores and their actual contribution to correct answers remains ambiguous. To address the above limitation, we propose a novel contribution-aware token compression algorithm for video understanding (CaCoVID) that explicitly optimizes the token selection policy based on the contribution of tokens to correct predictions. First, we introduce a reinforcement learning-based framework that optimizes a policy network to select video token combinations with the greatest contribution to correct predictions. This paradigm shifts the focus from passive token preservation to active discovery of optimal compressed token combinations. Secondly, we propose a combinatorial policy optimization algorithm with online combination space sampling, which dramatically reduces the exploration space for video token combinations and accelerates the convergence speed of policy optimization. Extensive experiments on diverse video understanding benchmarks demonstrate the effectiveness of CaCoVID. Codes will be released.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：视频大语言模型（Video LLM）在视频理解任务上表现突出，但视频被密集编码为大量 token，且 LLM 自注意力复杂度随序列长度二次增长，导致推理计算开销巨大。论文指出，在典型视频 LLM 中视频 token 数远多于问题 token 数，超过 90% 的 FLOPs 来自与视频 token 的注意力交互。
- **核心问题**：现有 token 压缩方法大多依据注意力分数、特征多样性或时空结构被动保留 token，但**注意力分数与 token 对正确答案的真实贡献之间关系并不明确**；论文用可视化说明高注意力 token 未必是回答问题的关键区域，并提到“视觉注意力汇（visual attention sink）”现象。
- **整体含义**：论文将视频 token 压缩从“被动保留高注意力/高多样性 token”转向“主动发现对正确预测贡献最大的 token 组合”，提出 **CaCoVID**（Contribution-aware token Compression for VIDeo understanding）。其核心是用强化学习优化一个小型压缩策略网络，在不重训 LLM 的前提下，按 token/帧对正确回答的贡献进行排序和剪枝。

## 2. 方法论

- **核心思想**：训练一个轻量压缩策略网络，输入视频 token 与问题 token，估计每个视频 token 和每帧对正确回答的贡献；再通过 LLM 预测反馈作为奖励，用强化学习优化该策略网络。推理时保留高贡献 token，并兼顾视频时空结构。
- **压缩策略网络结构**：
  - 输入编码后的视频 token \(X_{vid}\) 与问题 token \(X_{qst}\)，先通过自注意力建立跨模态交互，得到问题感知的视频 token \(X'_{vid}\)。
  - 帧级分支：对 \(X'_{vid}\) 做空间池化后输入 MLP\(_f\)，输出每帧二维 logits \(S_f\in\mathbb{R}^{t\times 2}\)。
  - token 级分支：将 \(X'_{vid}\) 输入 MLP\(_t\)，输出每个视频 token 的二维 logits \(S_t\in\mathbb{R}^{n_{vid}\times 2}\)。
  - 两个通道分别表示“是否应被选中”，用通道差 \(\hat S_t=S_t[:,1]-S_t[:,0]\)、\(\hat S_f=S_f[:,1]-S_f[:,0]\) 作为 token/帧对正确回答的潜在贡献分数。
- **组合策略优化（CPO）与在线组合空间采样（OCSS）**：
  - 直接对 \(n\) 个视频 token 做组合探索的空间为 \(O(2^n)\)，不可行。OCSS 先按贡献分数排序，将 token 划分为 \(l=1/(\lambda r)\) 个组合子空间，每个子空间含 \(m=\lambda r n_{vid}\) 个 token，默认 \(\lambda=2\)。
  - 对子空间总贡献做 softmax 得到概率 \(p_i\)，用 Categorical 分布采样子空间 \(C^*\)；再在 \(C^*\) 内用基于贡献分数的 Multinomial 分布采样 \(r\cdot n_{vid}\) 个 token。这样使贡献相近的 token 更可能被一起探索，缩小无效探索空间。
  - 每轮训练采样 \(g_t\) 组视频 token 组合，与问题一起送入 LLM，按答案正确性计算奖励（奖励函数与 Video-R1 一致）；对组内奖励标准化得到 group advantage，再用带 clipping 的 PPO 式目标优化策略网络。帧级分支同样采样 \(g_f\) 组并优化。
- **数据探索效率策略**：
  - **无效样本过滤（ISF）**：用盲测（不看视频）过滤可被猜对的简单问题。
  - **经验回放（ER）**：每个训练样本多次迭代，增加探索经验。
  - **动态采样率（DSR）**：若上一轮平均奖励高于 \(\alpha_{high}\)，下一轮采样率减半；低于 \(\alpha_{low}\)，采样率加倍。
- **推理策略**：
  - 按帧贡献的 softmax 分配每帧 token 预算 \(n_j=\mathrm{Softmax}(\hat S_f)[j]\cdot r\cdot n_{vid}\)。
  - 每帧保留贡献最高的 token，并用约 50% 的保留预算均匀采样时空补充 token，以维持视频时空结构。
- **训练设置要点**：冻结视觉编码器、投影器和 LLM，只训练策略网络；策略网络注意力用 LLM 第一层预训练参数初始化，MLP 用 Xavier 初始化；注意力学习率 \(1\times10^{-7}\)，MLP 学习率 \(1\times10^{-6}\)；训练采样率 \(r=0.02\)，\(g_t=24\)、\(g_f=8\)，每个样本迭代优化 5 步。

## 3. 实验设计

- **模型**：在 **LLaVA-OneVision-7B** 和 **Qwen2.5-VL-3B** 上实现并评估 CaCoVID。
- **训练数据**：来自 Video-R1 的 116,000 余条视频数据，选取其中 104,000 条多选题 QA；再用 LLaVA-OneVision-7B 和 Qwen2.5-VL-3B 做盲测过滤，最终保留 31,000 条与视频内容相关的高质量问题用于策略网络训练。
- **评测 benchmark**：**LongVideoBench**、**MLVU**、**VideoMME**，覆盖不同视频时长、任务复杂度和领域。
- **保留率设置**：\(r\in\{10\%,15\%,20\%,25\%\}\)，并与 100% 未压缩基线比较。
- **对比方法**：FastV、VisionZip、DivPrune、PruneVID、FrameFusion；其中 FastV、FrameFusion 等使用“等效保留率”进行公平比较。
- **评估细节**：LLaVA-OneVision-7B 均匀采样 32 帧、每帧 196 token；Qwen2.5-VL-3B 均匀采样 64 帧、每帧不超过 256 token。
- **效率实验**：在 LLaVA-OneVision-7B、25% 保留率下比较压缩时间、LLM prefilling 时间和平均准确率。
- **消融实验**：
  - OCSS 采样范围与采样策略：Video 级 vs Frame 级、OCSS vs Random vs Multinomial、不同训练采样率 \(r=1\%,2\%,5\%\)。
  - 数据探索效率：ISF、ER、DSR 的逐步组合。
  - 推理 token 保留策略：FrameAvg、FrameAda、FrameAda+ST。

## 4. 资源与算力

- 论文明确说明：训练在 **8×H100 GPU** 上进行，**每个 GPU 一个 batch**，完整训练约 **10 小时**，训练 **1 个 epoch**，随机种子为 42。
- 未明确报告：GPU 显存占用、CPU/内存配置、推理硬件细节、端到端吞吐或能耗；效率实验只报告压缩时间和 LLM prefilling 时间。

## 5. 实验数量与充分性

- **实验数量**：
  - 主对比表覆盖 2 个模型 × 4 个保留率 × 6 种方法，加 2 个 100% 基线，约 50 个结果条目。
  - 另有 1 组压缩效率对比（4 个方法）、3 组消融实验（OCSS 采样策略 7 个设置、数据探索 4 个设置、token 保留策略 3 个设置），补充材料还包含训练算法、对比方法实现细节和可视化分析。
- **充分性评价**：整体较充分，覆盖两个不同模型、三个视频 benchmark、多个保留率、关键组件消融和效率对比，能够支撑主要结论。
- **客观性与公平性**：
  - 论文声称在相同硬件和软件环境下比较，并对 FastV/FrameFusion 使用等效保留率，比较口径较合理。
  - 但未报告多次运行的均值/方差或置信区间，缺少统计显著性检验；未与更多 RL 式压缩方法或同类学习型压缩方法比较。
  - CaCoVID 需要额外训练策略网络，而部分基线无需训练或训练成本不同；训练数据来自 Video-R1 且经过盲测过滤，可能引入数据分布偏差。
  - 评测以多选题 QA 为主，尚未充分覆盖开放式生成、时序定位、密集描述等任务。

## 6. 主要结论与发现

- CaCoVID 在多种保留率下总体优于现有 SOTA 压缩方法，尤其在较低保留率下保持更稳的性能。
- 在 LLaVA-OneVision-7B、25% 保留率下，CaCoVID 平均准确率 55.8，达到未压缩基线 56.4 的 **98.9%**；在 Qwen2.5-VL-3B、25% 下为 54.2，达到基线 55.6 的 **97.5%**。
- 在 10% 保留率下，CaCoVID 在 LLaVA-OneVision-7B 上仍达到 54.2（基线 56.4 的 96.1%），在 Qwen2.5-VL-3B 上达到 52.0（基线 55.6 的 93.4%）。
- 压缩效率方面，25% 保留率下 CaCoVID 压缩时间 11.2 ms，明显低于 DivPrune 的 134.3 ms 和 PruneVID 的 34.1 ms；LLM prefilling 时间由未压缩的 200.4 ms 降至 53.2 ms。
- 消融表明：帧内采样后拼接优于全视频直接采样；OCSS 优于随机采样和普通 Multinomial 采样；ISF、ER、DSR 均带来提升；自适应帧预算加时空补充 token 的 FrameAda+ST 策略效果最好。
- 作者结论：以“对正确预测的贡献”而非注意力分数指导压缩，可以更好平衡视频 LLM 推理效率与理解性能。

## 7. 优点

- **问题切入有新意**：明确指出注意力分数与真实答案贡献不一致，并用强化学习直接优化“贡献”而非被动保留高注意力 token。
- **方法设计针对性强**：OCSS 针对 \(2^n\) 组合爆炸问题，通过贡献排序划分子空间，降低无效探索并加速策略优化。
- **不重训 LLM、框架无关**：只训练小型策略网络，冻结视觉编码器、投影器和 LLM，便于与现有 Video LLM 结合。
- **推理效率好**：策略网络可并行估计 token 贡献，压缩延迟显著低于部分对比方法。
- **工程细节较完整**：包含盲测过滤、经验回放、动态采样率、自适应帧预算和时空结构补充等训练/推理策略。
- **实验覆盖较广**：两个模型、三个 benchmark、四个保留率、多个基线和多组消融，结论一致性较好。

## 8. 不足与局限

- **训练成本与依赖**：需要 8×H100 约 10 小时训练策略网络，且依赖带答案的训练数据和奖励设计；相比免训练压缩方法，部署门槛更高。
- **奖励信号较单一**：训练以多选题答案正确性为主要奖励，可能难以泛化到开放式问答、复杂推理、时序定位等非多选题场景。
- **泛化性验证有限**：只在两个模型和三个 benchmark 上验证；策略网络是否可跨模型、跨领域迁移未充分说明，实际可能需针对模型/数据重新训练。
- **统计严谨性不足**：未报告多次运行方差、置信区间或显著性检验；消融实验多为单点结果。
- **效率评估不够全面**：只报告压缩时间和 prefilling 时间，缺少端到端延迟、吞吐、显存占用和策略网络额外开销的系统分析；效率对比仅在一个模型、一个保留率下进行。
- **启发式成分**：推理时 50% 预算用于均匀时空补充、\(\lambda=2\)、动态采样率阈值等均为固定超参数，缺少敏感性分析。
- **数据偏差风险**：训练数据来自 Video-R1 并经盲测过滤，可能偏向某些题型或模型可答样本；过滤过程本身依赖特定模型，可能引入偏差。
- **代码尚未发布**：论文仅表示“Codes will be released”，当前可复现性受限。

（完）
