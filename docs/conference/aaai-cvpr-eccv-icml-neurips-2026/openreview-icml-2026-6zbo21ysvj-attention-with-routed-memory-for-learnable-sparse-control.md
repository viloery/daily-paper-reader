---
title: Attention with Routed-Memory for Learnable Sparse Control
title_zh: 带路由记忆的注意力：可学习的稀疏控制
authors: "QIUHAO Zeng, Jerry Huang, Peng Lu, Ruiyi Fang, Gezheng Xu, Zihao Jing, Yufei Cui, Charles Ling, Gang Niu, Boyu Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/053e4edad024c40ed9ffb07868ebc3784d86f137.pdf"
tags: ["query:token-accel"]
score: 9.0
evidence: 可微固定容量路由KV记忆以软更新降低缓存开销
tldr: 长上下文推理受限于不断增长的KV缓存，而现有词元淘汰与剪枝方法常因硬性丢弃而损失关键信息。本文提出带路由记忆的注意力机制ARM，用可微的固定容量层级路由记忆，通过Gumbel-Softmax选择记忆槽并以门控软更新融合新旧信息。实验表明该结构在控制缓存规模的同时减少信息损失，并可结合后续训练策略提升长上下文表现。这为高效KV缓存管理提供了可学习的替代方案。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 长上下文推理中KV缓存不断增长，现有词元淘汰与剪枝会硬性丢弃关键信息导致损失。
method: 提出ARM，用可微固定容量层级路由记忆，借Gumbel-Softmax选槽并以门控软更新融合新旧信息。
result: 实验表明该方法在控制缓存规模的同时减少信息损失，并可配合后续训练提升长上下文表现。
conclusion: 说明可学习的软性记忆路由比硬淘汰更适合高效KV缓存管理，兼顾效率与信息保留。
---

## Abstract
Despite advances in long-context inference, large language models (LLMs) remain fundamentally limited by the key-value (KV) caching mechanisms that are necessary for stable computation. Techniques such as selective token eviction and pruning have vastly mitigated these issues, but often discard core information to manage the growing cache.
In this paper, we propose _**A**ttention with **R**outed **M**emory_ (_**ARM**_) a novel KV caching structure that introduces a fully differentiable, fixed-size memory system organized as a hierarchical router. Via a Gumbel-Softmax, _**ARM**_ learns to select memory slots and perform sigmoid-gated updates that softly combine new and stored information, avoiding hard eviction and reducing information loss. By further training a policy to dynamically select varying amounts of memory at inference, _**ARM**_ adapts its accesses for both simple contexts and inputs that require deeper reasoning, enabling more scalable and effective retrieval on both short- and long-contexts. Experimental results on standard commonsense and long-context reasoning benchmarks demonstrate that _**ARM**_ achieves superior performance and efficiency compared to fixed KV-caching approaches, while remaining efficient and scalable in terms of both memory and generation latency.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
可微固定容量路由KV记忆以软更新降低缓存开销。

### 2. 核心内容
长上下文推理受限于不断增长的KV缓存，而现有词元淘汰与剪枝方法常因硬性丢弃而损失关键信息。本文提出带路由记忆的注意力机制ARM，用可微的固定容量层级路由记忆，通过Gumbel-Softmax选择记忆槽并以门控软更新融合新旧信息。实验表明该结构在控制缓存规模的同时减少信息损失，并可结合后续训练策略提升长上下文表现。这为高效KV缓存管理提供了可学习的替代方案。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=6zbO21ySVJ](https://openreview.net/forum?id=6zbO21ySVJ)
