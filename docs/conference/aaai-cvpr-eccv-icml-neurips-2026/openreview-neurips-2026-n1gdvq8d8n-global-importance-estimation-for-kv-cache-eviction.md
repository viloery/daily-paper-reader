---
title: Global Importance Estimation for KV Cache Eviction
title_zh: 面向KV缓存驱逐的全局重要性估计
authors: "Seojin Kim, Noseong Park"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=N1gDvQ8d8n"
tags: ["query:token-accel"]
score: 8.0
evidence: 通过多跳全局token重要性估计进行免训练KV缓存驱逐，降低显存开销
tldr: "KV缓存显存占用是长上下文LLM推理的核心瓶颈，而现有驱逐方法多依赖近因性或瞬时注意力。论文提出免训练的PRKV，在注意力诱导的转移图上用个性化PageRank估计多跳全局token重要性。实验在长上下文理解、稀疏检索与思维链推理任务上显示，在高达90%压缩率下仍与强基线竞争并降低峰值显存。"
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: KV缓存占用是长上下文推理瓶颈，现有驱逐方法局限于近因性或瞬时注意力，忽视全局重要性传播。
method: 提出免训练PRKV，在注意力转移图上用个性化PageRank进行多跳全局token重要性估计并驱逐低重要性项。
result: "在最高90%压缩率下仍与主流驱逐基线竞争，并降低峰值显存与端到端开销。"
conclusion: 全局重要性传播为无需修改模型的KV缓存压缩提供了有效且低开销的方案。
---

## Abstract
Memory consumption of the key-value (KV) cache remains a central bottleneck for long-context LLM inference. We introduce PRKV, a training-free KV eviction method that estimates multi-hop global token importance by applying Personalized PageRank over attention-induced transition graphs. This enables importance propagation beyond recency or instantaneous attention, without modifying the model. We benchmark PRKV on long-context understanding, sparse retrieval, and chain-of-thought reasoning tasks using multiple LLM families. Under moderate to aggressive compression ratios, including up to 90\%, PRKV achieves competitive task performance against established eviction baselines while reducing peak memory usage with low end-to-end overhead. These results demonstrate that multi-hop global influence estimation yields a favorable accuracy--memory trade-off for scalable long-context inference.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过多跳全局token重要性估计进行免训练KV缓存驱逐，降低显存开销。

### 2. 核心内容
KV缓存显存占用是长上下文LLM推理的核心瓶颈，而现有驱逐方法多依赖近因性或瞬时注意力。论文提出免训练的PRKV，在注意力诱导的转移图上用个性化PageRank估计多跳全局token重要性。实验在长上下文理解、稀疏检索与思维链推理任务上显示，在高达90%压缩率下仍与强基线竞争并降低峰值显存。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=N1gDvQ8d8n](https://openreview.net/forum?id=N1gDvQ8d8n)
