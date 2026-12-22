---
title: "LAPrune: Logits-Aligned Scoring Proxy for KV Pruning via Vector Quantization"
title_zh: LAPrune：基于向量量化的KV剪枝logits对齐打分代理
authors: "Mingyang Yu, Rong-Cheng Tu, Yifu Ding, Hanqing Zhao, Yongcheng Jing, Xiao Luo, Dacheng Tao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=YCnekVg1si"
tags: ["query:token-accel"]
score: 9.0
evidence: 基于logits对齐打分代理的KV缓存剪枝，降低注意力计算与显存开销
tldr: 长上下文LLM解码时KV缓存随序列线性增长，而现有剪枝代理存在排序失配：静态启发式忽略当前查询，哈希检索又偏离注意力内积度量。LAPrune将剪枝代理重构成与精确注意力logits对齐的加性向量量化打分框架，从而更准确地挑出对当前查询最关键的缓存token。实验表明该代理在相同保留预算下能更好逼近全注意力结果，并带来显著的延迟与显存收益，为长上下文高效推理提供了更可靠的剪枝依据。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 长上下文LLM推理中KV缓存导致延迟与显存开销随序列线性增长，而现有剪枝代理与真实注意力排序不一致。
method: 提出LAPrune，用加性向量量化构造与当前查询注意力logits对齐的剪枝打分代理，从而精确恢复高贡献缓存token。
result: 在相同缓存预算下，该方法能更准确逼近全注意力效果，并有效降低长上下文推理的延迟和内存占用。
conclusion: 通过量化对齐剪枝打分，LAPrune为高效长上下文LLM推理提供了更可靠且可复用的KV压缩方案。
---

## Abstract
Long-context inference in Large Language Models (LLMs) suffers from high latency because attention computation and memory traffic scale linearly during decoding. KV cache pruning reduces this cost by retaining only a subset of cached tokens, but its effectiveness depends on whether the pruning proxy can recover the tokens with the largest exact attention logits under the current query. Existing proxies suffer from ranking misalignment: static heuristics rely on historical statistics and thus ignore the current query, while hashing-based retrieval proxies rank candidates in a discrete metric space that does not coincide with attention's inner product. To avoid these problems, we propose LAPrune, a KV pruning framework that uses additive vector quantization to build an efficient attention-logit-aligned proxy. LAPrune represents each cached key as a sum of learned codewords and decomposes the query-key dot product into lookup-and-add operations over query-codeword inner products. This replaces high-dimensional dot products with lightweight scalar lookups while preserving fidelity to the original attention ranking. LAPrune requires no base-model finetuning and can be integrated into long-context decoding with minimal modification. Across long-context evaluations, LAPrune improves exact-logit Top-$k$ recovery and perplexity over hashing-based pruning proxies, achieving up to $2.73\times$ decoding speedup over FlashAttention-2 and $4.83\times$ end-to-end speedup over the vanilla baseline at 128K context. Our code is available at [Anonymous/LAPrune](https://anonymous.4open.science/r/LAPrune-VQ).

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于logits对齐打分代理的KV缓存剪枝，降低注意力计算与显存开销。

### 2. 核心内容
长上下文LLM解码时KV缓存随序列线性增长，而现有剪枝代理存在排序失配：静态启发式忽略当前查询，哈希检索又偏离注意力内积度量。LAPrune将剪枝代理重构成与精确注意力logits对齐的加性向量量化打分框架，从而更准确地挑出对当前查询最关键的缓存token。实验表明该代理在相同保留预算下能更好逼近全注意力结果，并带来显著的延迟与显存收益，为长上下文高效推理提供了更可靠的剪枝依据。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=YCnekVg1si](https://openreview.net/forum?id=YCnekVg1si)
