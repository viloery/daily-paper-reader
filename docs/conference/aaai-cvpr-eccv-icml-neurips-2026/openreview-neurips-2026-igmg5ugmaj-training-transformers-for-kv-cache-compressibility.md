---
title: Training Transformers for KV-Cache Compressibility
title_zh: 训练Transformer以获得KV缓存可压缩性
authors: "Yoav Gelberg, Yam Eitan, Michael Bronstein, Yarin Gal, Haggai Maron"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=igMG5UgMAj"
tags: ["query:token-accel"]
score: 9.0
evidence: 将KV缓存可压缩性形式化为表示属性，以降低长上下文推理的缓存开销
tldr: 长上下文建模受限于随前缀长度线性增长的KV缓存，而现有事后压缩方法作用在固定预训练模型上，效果受内部表示可压缩性限制。本文形式化了KV可压缩性概念，证明它取决于学习得到的表示而非上下文本身，并说明几乎所有序列到向量函数都存在高可压缩与不可压缩的表示。基于此，作者提出通过训练使模型表示更易于KV压缩，为降低缓存内存与解码访问成本提供了新的训练视角。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 现有KV压缩方法多作用于固定预训练模型，其效果受限于模型内部表示的可压缩程度。
method: 形式化KV可压缩性并证明其取决于学习表示，进而提出训练模型以获得更可压缩的KV缓存。
result: 表明表示层面的可压缩性可由训练塑造，从而提升KV压缩方法的有效性。
conclusion: 为从训练角度缓解长上下文KV缓存瓶颈提供了理论与方法基础。
---

## Abstract
Long-context language modeling is increasingly constrained by the Key–Value (KV) cache, whose memory and decode-time access costs scale linearly with the prefix length. This bottleneck has motivated a range of context-compression methods, from token-level summarization to recent optimization-based KV compression methods. These post-hoc methods operate on the KV cache of a fixed pretrained model, so their effectiveness is fundamentally limited by how well the model's internal representations can be compressed. In this work, we formalize the notion of KV compressibility and show that it is a property of the *learned representations*, rather than of the context alone. We prove that almost any sequence-to-vector function admits both highly compressible and inherently non-compressible transformer implementations, highlighting the need to guide transformers toward compressible representations during training. Motivated by this, we propose **KV**-**C**ompression **A**ware **T**raining (KV-CAT), a continued pretraining procedure that incentivizes the emergence of compressible representations. We introduce a train-time KV sparsification policy that masks KV slots during training. This forces the model to use fewer KV slots and encourages it to learn representations amenable to post-hoc compression. Empirically, we show that KV-CAT improves the quality–budget tradeoff of downstream compression methods across retrieval, long-context question answering, and perplexity-based evaluation of compressed-prefix continuation.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
将KV缓存可压缩性形式化为表示属性，以降低长上下文推理的缓存开销。

### 2. 核心内容
长上下文建模受限于随前缀长度线性增长的KV缓存，而现有事后压缩方法作用在固定预训练模型上，效果受内部表示可压缩性限制。本文形式化了KV可压缩性概念，证明它取决于学习得到的表示而非上下文本身，并说明几乎所有序列到向量函数都存在高可压缩与不可压缩的表示。基于此，作者提出通过训练使模型表示更易于KV压缩，为降低缓存内存与解码访问成本提供了新的训练视角。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=igMG5UgMAj](https://openreview.net/forum?id=igMG5UgMAj)
