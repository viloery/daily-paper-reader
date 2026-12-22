---
title: "LazyAttention: Efficient Retrieval-Augmented Generation with Deferred Positional Encoding"
title_zh: LazyAttention：基于延迟位置编码的高效检索增强生成
authors: "Haocheng Xia, Mihir Pamnani, Hanxi Fang, Supawit Chockchowwat, Yongjoo Park"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/c4d825d653070733092c564642dc66ac6db18eb5.pdf"
tags: ["query:token-accel"]
score: 8.0
evidence: 位置无关的零拷贝KV缓存复用，降低长上下文LLM推理的KV缓存开销
tldr: 长上下文检索增强生成与上下文学习高度依赖KV缓存复用，但传统缓存把位置信息直接写入其中，限制了可重用性，已有方案或只能复用前缀，或需昂贵的内存重写。LazyAttention提出延迟位置编码的注意力机制，在注意力核内即时调整位置编码，实现零拷贝、与位置无关的KV复用。该设计避免了位置重编码的内存物化开销，提升了长上下文推理效率，为RAG等场景的KV缓存复用提供了通用且可插拔的注意力层方案。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 传统KV缓存把位置信息直接嵌入缓存，限制了复用，已有方案或仅支持前缀复用或需昂贵内存重写。
method: 提出LazyAttention注意力机制，将延迟位置编码核化，在注意力核内即时调整位置编码以实现零拷贝、位置无关的KV复用。
result: 避免位置重编码的内存物化开销，在长上下文检索增强生成与上下文学习场景中实现高效KV缓存复用。
conclusion: 为长上下文LLM推理提供了一种可插拔的注意力层方案，显著提升KV缓存复用效率。
---

## Abstract
Key-value (KV) caching accelerates inference of large language models (LLMs) by reusing past computations for generated tokens. Its importance becomes even greater in long-context applications such as retrieval-augmented generation (RAG) and in-context learning (ICL). However, conventional KV caching embeds positional information directly into the cache, limiting its reusability. Existing solutions either restrict reuse to prefixes or require expensive memory materialization for positional re-encoding. We introduce LazyAttention, a novel attention mechanism that kernelizes deferred positional encoding to enable zero-copy, position-agnostic KV reuse. By adjusting positional encoding within attention kernels on-the-fly, LazyAttention resolves the materialization bottleneck, allowing a single physical KV copy to serve multiple logical requests at arbitrary positions. Leveraging attention kernels tailored for prefilling and decoding, our system achieves significant efficiency improvements: under skewed document distributions, it reduces time-to-first-token (TTFT) by 1.37× and increases inference throughput by 1.40× compared to the state-of-the-art Block-Attention, while maintaining comparable output quality.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
位置无关的零拷贝KV缓存复用，降低长上下文LLM推理的KV缓存开销。

### 2. 核心内容
长上下文检索增强生成与上下文学习高度依赖KV缓存复用，但传统缓存把位置信息直接写入其中，限制了可重用性，已有方案或只能复用前缀，或需昂贵的内存重写。LazyAttention提出延迟位置编码的注意力机制，在注意力核内即时调整位置编码，实现零拷贝、与位置无关的KV复用。该设计避免了位置重编码的内存物化开销，提升了长上下文推理效率，为RAG等场景的KV缓存复用提供了通用且可插拔的注意力层方案。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=M9kHwqreN9](https://openreview.net/forum?id=M9kHwqreN9)
