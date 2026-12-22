---
title: "N-vium: Mixture-of-Exits Transformer for Accelerated Exact Generation"
title_zh: N-vium：面向精确加速生成的多出口混合Transformer
authors: "Aleksander Lorenc, Frédéric Berdoz, Joël Mathys, Roger Wattenhofer"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=AbwLJoCyB5"
tags: ["query:token-accel"]
score: 6.0
evidence: 多出口混合Transformer实现精确加速生成并恢复KV缓存
tldr: 自回归Transformer的推理加速通常靠减少每token浮点运算，但近似会损害生成质量。本文提出N-vium，一种多出口混合Transformer，在多个深度挂载预测头，把下一token分布定义为各出口的 learned 混合，并用token自适应路由在标准硬件上跨深度并行计算，从而提升每秒有效计算量而非削减计算。该形式严格推广标准Transformer，采样保持精确且可恢复完整KV缓存，为高效推理提供了不牺牲质量的新路径。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 自回归推理加速常依赖近似削减每token计算，容易造成生成质量下降。
method: 在多个深度设置预测头，用token自适应路由将下一token分布建模为出口混合，跨深度并行计算。
result: 在标准硬件上提升每秒有效计算量，采样精确且可恢复完整KV缓存。
conclusion: 以并行深度计算替代近似削减，实现不损质量的精确加速生成。
---

## Abstract
Improving the inference efficiency of autoregressive transformers typically means reducing FLOPs per token, usually through approximations that degrade model quality. We introduce N-vium, a mixture-of-exits transformer that partially parallelizes computation across depth on standard hardware, increasing effective FLOPs per second rather than minimizing compute per token. N-vium attaches prediction heads at multiple depths and defines the next-token distribution as a learned mixture over these exits, with token-adaptive routing. This formulation strictly generalizes the standard transformer, which is recovered exactly when routing assigns zero mass to all intermediate heads. Sampling from the mixture is exact, and complete KV caches are recovered by deferring the upper-layer computation and batching it with later tokens. We pretrain N-vium at scales up to 1.5B parameters. Our largest model reaches 57.9% wall-clock speedup over a parameter- and data-matched standard transformer at no perplexity cost.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
多出口混合Transformer实现精确加速生成并恢复KV缓存。

### 2. 核心内容
自回归Transformer的推理加速通常靠减少每token浮点运算，但近似会损害生成质量。本文提出N-vium，一种多出口混合Transformer，在多个深度挂载预测头，把下一token分布定义为各出口的 learned 混合，并用token自适应路由在标准硬件上跨深度并行计算，从而提升每秒有效计算量而非削减计算。该形式严格推广标准Transformer，采样保持精确且可恢复完整KV缓存，为高效推理提供了不牺牲质量的新路径。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=AbwLJoCyB5](https://openreview.net/forum?id=AbwLJoCyB5)
