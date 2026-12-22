---
title: "PatchKV: Weight Space Compensation of KV Cache"
title_zh: PatchKV：KV缓存的权重空间补偿
authors: "Chanryeol Lee, Chanhyuk Lee, Yeonwoo Choi, Donggyun Kim, Seunghoon Hong"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=fTgwQmKmJx"
tags: ["query:token-accel"]
score: 8.0
evidence: 用权重补丁补偿KV缓存压缩以降低缓存开销
tldr: 长上下文推理中KV缓存随序列线性增长成为显存瓶颈，而现有token驱逐或近似方法在激进压缩下精度骤降。本文提出免训练的PatchKV框架，在上下文加载时通过岭回归闭式求解一个上下文专用的权重补丁，把部分上下文信息转移到模型权重中，与现成的压缩KV缓存配对使用。实验表明该补偿机制能在高压缩率下显著缓解质量退化，为长上下文推理提供了一种可插拔的精度恢复手段。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 长上下文LLM推理受KV缓存线性增长所限，现有压缩方法在激进预算下精度严重下降。
method: 免训练框架，在加载上下文时用岭回归闭式求解上下文专用权重补丁，与压缩KV缓存配对。
result: 在多种压缩预算下缓解了KV缓存压缩导致的精度退化，且计算一次即可服务后续查询。
conclusion: 将部分上下文迁入权重空间，为高压缩率下的KV缓存精度保持提供了新思路。
---

## Abstract
Long-context inference with Large Language Models (LLMs) is bottlenecked by the linearly growing memory of the key-value (KV) cache. Existing compression methods reduce the cache through token eviction or approximation, but degrade sharply at aggressive compression budgets. We propose PatchKV, a training-free framework that compensates KV cache compression methods by carrying part of the context in the model's weights. PatchKV pairs an off-the-shelf compressed KV cache with a context-specific weight patch, which is computed once at context-loading time and served for downstream queries for the context. The weight patch is derived in closed form via ridge regression, by aligning the block-wise activations of context-derived reference query tokens under the full cache and the compressed cache. Once merged into the model, the patch leaves the forward graph and per-query inference cost unchanged in the single-context, multi-query setting. Across long-context QA (SCBench with up to 170k tokens, SQuAD, NIAH) and math (GSM8K) benchmarks on three model architectures, PatchKV consistently improves cache compression methods, suggesting an alternative direction to compensate them at aggressive budgets.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
用权重补丁补偿KV缓存压缩以降低缓存开销。

### 2. 核心内容
长上下文推理中KV缓存随序列线性增长成为显存瓶颈，而现有token驱逐或近似方法在激进压缩下精度骤降。本文提出免训练的PatchKV框架，在上下文加载时通过岭回归闭式求解一个上下文专用的权重补丁，把部分上下文信息转移到模型权重中，与现成的压缩KV缓存配对使用。实验表明该补偿机制能在高压缩率下显著缓解质量退化，为长上下文推理提供了一种可插拔的精度恢复手段。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=fTgwQmKmJx](https://openreview.net/forum?id=fTgwQmKmJx)
