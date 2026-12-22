---
title: Task-Aware Structured Memory for Dynamic Multi-modal In-Context Learning
title_zh: 面向动态多模态上下文学习的任务感知结构化记忆
authors: "Zhirui Chen, Ziwei Chen, Ling Shao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/96382e95c2832b0d208490515796b8831d5f3dde.pdf"
tags: ["query:token-accel"]
score: 7.0
evidence: 通过任务感知动态记忆构建实现结构保持的多模态KV缓存压缩
tldr: 多模态大模型依赖上下文学习，但受限于上下文窗口与长序列KV缓存开销，现有记忆压缩方法多为刚性token移除，易破坏视觉语义结构且无法适配新查询。论文提出免训练框架TASM，以任务向量引导压缩并构建结构化、可动态访问的记忆。实验表明该方法在压缩多模态记忆的同时保持任务适应性，提升了长序列上下文学习的可扩展性。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有多模态记忆压缩依赖刚性token移除或样本相关的重要性估计，破坏语义结构且无法适应新查询。
method: 提出免训练TASM框架，以任务向量引导压缩，构建任务感知、结构保持且可动态访问的记忆。
result: 在压缩长多模态序列KV缓存的同时保持任务适应能力与语义结构完整性。
conclusion: 结构化、任务感知的记忆构建为多模态上下文学习的高效扩展提供了新思路。
---

## Abstract
Multi-modal large language models (MLLMs) depend on in-context learning (ICL) for rapid task adaptation, but their scalability is severely limited by finite context windows and the growing cost of key–value (KV) caches in long multi-modal sequences. Existing memory compression approaches typically rely on rigid token removal or sample-dependent importance estimation, which introduces bias, disrupts semantic structure—particularly for visual representations—and yields static memories that cannot adapt to new queries. We introduce TASM (Task-Aware Structured Memory), a training-free framework that addresses these limitations through task-aware, structure-preserving, and dynamically accessible memory construction. TASM employs Task-Vector Guided Compression to replace sample-specific signals with a task-level direction that captures shared relevance across demonstrations. To preserve the underlying information manifold, it further applies Semantics-Aware Token Merging, formulating compression as a Bipartite Graph Matching problem that merges tokens without destructive pruning. Finally, TASM organizes compressed representations into a multi-resolution hierarchy consisting of a compact Core Memory and a Latent Bank, enabling Query-Adaptive Dynamic Activation and Dynamic Retrieval at inference time. Empirical evaluations show that TASM sustains strong multi-modal ICL performance under high compression ratios, demonstrating an effective balance between efficiency, adaptability, and semantic fidelity.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过任务感知动态记忆构建实现结构保持的多模态KV缓存压缩。

### 2. 核心内容
多模态大模型依赖上下文学习，但受限于上下文窗口与长序列KV缓存开销，现有记忆压缩方法多为刚性token移除，易破坏视觉语义结构且无法适配新查询。论文提出免训练框架TASM，以任务向量引导压缩并构建结构化、可动态访问的记忆。实验表明该方法在压缩多模态记忆的同时保持任务适应性，提升了长序列上下文学习的可扩展性。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=1yTbhxUGef](https://openreview.net/forum?id=1yTbhxUGef)
