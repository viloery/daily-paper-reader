---
title: Reformulating KV Cache Eviction Problem for Long-Context LLM Inference
title_zh: 为长上下文LLM推理重构KV缓存驱逐问题
authors: "Tho Mai, Joo-Young Kim"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=IomgdYliGM"
tags: ["query:token-accel"]
score: 9.0
evidence: 将KV缓存驱逐重构为输出感知矩阵近似，降低显存与运行时开销
tldr: 长上下文LLM推理因KV缓存增长而面临显存与运行时瓶颈，但现有驱逐方法只看局部注意力权重，忽略了值表示、输出投影和头间交互。本文把KV缓存驱逐重构为输出感知的逐层矩阵乘法近似问题，提出LaProx显式建模注意力图与投影值状态的乘性交互，从而更准确衡量token贡献并考虑头间依赖。实验表明该方法在相同缓存预算下优于既有驱逐策略，为高效长上下文推理提供了更精细的缓存压缩框架。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 长上下文推理中KV缓存增长造成显存与运行时开销，现有驱逐仅依赖局部注意力权重而失真。
method: 将缓存驱逐重构为输出感知的逐层矩阵乘法近似，提出LaProx显式建模注意力与值状态的乘性交互。
result: 实验显示LaProx在相同缓存预算下较现有驱逐方法更准确衡量token贡献并提升推理效率。
conclusion: 该重构为KV缓存压缩提供了更严谨的优化视角，有助于长上下文LLM的高效部署。
---

## Abstract
Large language models (LLMs) support long-context inference but suffer from substantial memory and runtime overhead due to Key-Value (KV) Cache growth.    Existing KV Cache eviction methods primarily rely on local attention weights, neglecting the influence of value representations, output projection, and inter-head interactions.    In this work, we reformulate KV Cache eviction from a conventional head-wise, weight-averaging approach into an output-aware, layer-wise matrix multiplication approximation problem. We introduce LaProx, a novel eviction strategy that explicitly models the multiplicative interaction between attention maps and projected value states to accurately quantify token contributions while accounting for inter-head dependencies.   Building on this metric, we propose the first unified eviction strategy that assigns globally comparable importance scores to tokens, enabling model-wide selection instead of local, head-wise decisions.   Experimental results across 19 datasets on long-context benchmarks LongBench and Needle-In-A-Haystack demonstrate that our approach maintains model performance with only 5\% of the KV cache and consistently outperforms prior works across all configurations. Notably, our method achieves up to 2$\times$ accuracy loss reduction under extreme compression scenarios compared to existing state-of-the-art baselines with minimal overhead.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
将KV缓存驱逐重构为输出感知矩阵近似，降低显存与运行时开销。

### 2. 核心内容
长上下文LLM推理因KV缓存增长而面临显存与运行时瓶颈，但现有驱逐方法只看局部注意力权重，忽略了值表示、输出投影和头间交互。本文把KV缓存驱逐重构为输出感知的逐层矩阵乘法近似问题，提出LaProx显式建模注意力图与投影值状态的乘性交互，从而更准确衡量token贡献并考虑头间依赖。实验表明该方法在相同缓存预算下优于既有驱逐策略，为高效长上下文推理提供了更精细的缓存压缩框架。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=IomgdYliGM](https://openreview.net/forum?id=IomgdYliGM)
