---
title: "Token Sparse Attention: Efficient Long-Context Inference with Interleaved Token Selection"
title_zh: Token稀疏注意力：基于交错token选择的的高效长上下文推理
authors: "Dongwon Jo, Beomseok Kang, Jiwon Song, Jae-Joon Kim"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/5ef8fb1993faf4ff63c828bbc23c0cd45779b972.pdf"
tags: ["query:token-accel"]
score: 9.0
evidence: 动态token级稀疏化在注意力中压缩QKV以加速长上下文推理
tldr: 注意力二次复杂度是长上下文大模型推理的核心瓶颈，已有方法或采用结构化稀疏，或在特定层永久驱逐token，容易保留无关token或做出不可逆的早期决策。本文提出Token Sparse Attention，一种轻量的动态token级稀疏机制，在注意力计算时将各头的Q、K、V压缩到更小的token集合，再解压回原序列长度，使token信息可在后续层被重新考虑。实验表明该方法在保持精度的同时显著降低长上下文推理开销，兼具效率与可逆性。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 长上下文推理受注意力二次复杂度制约，现有稀疏或驱逐方法不可逆且易保留无关token。
method: 在注意力中按头动态压缩QKV到缩减token集合并解压输出，使信息可跨层重审。
result: 在保持精度的同时显著降低长上下文推理的计算与显存开销。
conclusion: 提出可逆的动态token级稀疏化，为高效长上下文推理提供轻量方案。
---

## Abstract
The quadratic complexity of attention remains the central bottleneck in long-context inference for large language models.
Prior acceleration methods either sparsify the attention map with structured patterns or permanently evict tokens at specific layers, which can retain irrelevant tokens or rely on irreversible early decisions despite the layer-/head-wise dynamics of token importance.
In this paper, we propose Token Sparse Attention, a lightweight and dynamic token-level sparsification mechanism that compresses per-head $Q, K, V$ to a reduced token set during attention and then decompresses the output back to the original sequence, enabling token information to be reconsidered in subsequent layers.
Furthermore, Token Sparse Attention exposes a new design point at the intersection of token selection and sparse attention. Our approach is fully compatible with dense attention implementations, including Flash Attention, and can be seamlessly composed with existing sparse attention kernels.
Experimental results show that Token Sparse Attention consistently improves accuracy–latency trade-off, achieving up to $\times$3.23  attention speedup at 128K context with less than 1\% accuracy degradation. These results demonstrate that dynamic and interleaved token-level sparsification is a complementary and effective strategy for scalable long-context inference.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
动态token级稀疏化在注意力中压缩QKV以加速长上下文推理。

### 2. 核心内容
注意力二次复杂度是长上下文大模型推理的核心瓶颈，已有方法或采用结构化稀疏，或在特定层永久驱逐token，容易保留无关token或做出不可逆的早期决策。本文提出Token Sparse Attention，一种轻量的动态token级稀疏机制，在注意力计算时将各头的Q、K、V压缩到更小的token集合，再解压回原序列长度，使token信息可在后续层被重新考虑。实验表明该方法在保持精度的同时显著降低长上下文推理开销，兼具效率与可逆性。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=BXz2zosn6H](https://openreview.net/forum?id=BXz2zosn6H)
