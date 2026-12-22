---
title: "AsdaKV: Attention-Overlap Driven Semantic KV Retrieval for Long-Context LLMs"
title_zh: AsdaKV：注意力重叠驱动的长上下文LLM语义KV检索
authors: "Tianming Yan, Kun Yang, Tingwang You, Kui Ren"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=njapeOwRUM"
tags: ["query:token-accel"]
score: 9.0
evidence: 面向长上下文推理的自适应语义KV缓存检索以降低缓存开销
tldr: 长上下文推理受限于线性增长的KV缓存，而基于驱逐的方法会不可逆地丢弃历史信息，基于检索的方法又依赖外部定义的检索单元。本文提出AsdaKV，一种语义漂移感知的KV缓存检索框架，通过度量高注意力区域的重叠来检测语义漂移，直接由模型自身的注意力行为界定语义连续性。该设计在保留完整上下文的同时显著降低缓存开销，缓解了外部单元与模型真实依赖不匹配的问题。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 长上下文推理中KV缓存线性增长，现有驱逐或外部定义检索单元的方法会造成信息丢失或语义错配。
method: 提出AsdaKV，通过度量注意力重叠检测语义漂移，直接依据模型自身注意力行为构建语义检索单元。
result: 在保留完整上下文的同时降低了KV缓存开销，并改善了检索单元与模型依赖的一致性。
conclusion: 表明以注意力行为定义的语义连续性可作为高效KV缓存压缩的可靠依据。
---

## Abstract
Long-context inference with large language models is bottlenecked by the linear growth of the KV cache. Existing eviction-based methods reduce memory overhead by irreversibly discarding historical states, while retrieval-based methods preserve the full context but rely on retrieval units defined by tokens, fixed pages, or proxy signals including query-key similarity, clustering, and linguistic rules. Such externally defined units often misalign with the model's actual contextual dependencies during generation.   We propose AsdaKV, an adaptive semantic drift-aware KV cache retrieval framework that defines semantic continuity directly from the model's inherent attention behavior. AsdaKV detects semantic drift by measuring the overlap between high-attention historical regions across decoding steps: stable overlap indicates that the active cache still covers the relevant contextual evidence, whereas a sharp overlap drop triggers cache refresh. Guided by this drift signal, AsdaKV organizes historical KV states into variable-length semantic windows, offloads full window KV states to CPU memory, and maintains only lightweight window anchors plus a fixed-budget active KV cache on GPU. During decoding, the current query retrieves relevant windows via anchor matching, while adaptive-stride drift detection and deferred page recall reduce redundant detection, retrieval, and KV reloading overhead.   Extensive experiments across diverse tasks and model families demonstrate that under the same KV budget, AsdaKV achieves higher accuracy than state-of-the-art KV retrieval methods, maintains comparable decoding efficiency in long-input settings, and further outperforms existing retrieval systems for long-output generation.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向长上下文推理的自适应语义KV缓存检索以降低缓存开销。

### 2. 核心内容
长上下文推理受限于线性增长的KV缓存，而基于驱逐的方法会不可逆地丢弃历史信息，基于检索的方法又依赖外部定义的检索单元。本文提出AsdaKV，一种语义漂移感知的KV缓存检索框架，通过度量高注意力区域的重叠来检测语义漂移，直接由模型自身的注意力行为界定语义连续性。该设计在保留完整上下文的同时显著降低缓存开销，缓解了外部单元与模型真实依赖不匹配的问题。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=njapeOwRUM](https://openreview.net/forum?id=njapeOwRUM)
