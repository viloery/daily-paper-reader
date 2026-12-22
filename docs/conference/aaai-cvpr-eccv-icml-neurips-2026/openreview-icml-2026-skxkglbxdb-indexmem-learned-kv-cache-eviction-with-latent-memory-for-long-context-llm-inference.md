---
title: "IndexMem: Learned KV-Cache Eviction with Latent Memory for Long-Context LLM Inference"
title_zh: IndexMem：基于潜在记忆的可学习KV缓存驱逐用于长上下文LLM推理
authors: "Xintong Yang, Hao Gu, Binxing Xu, Lujun Li, Bei Liu, Jiacheng Liu, Qiyuan Zhu, Yike Guo, Sirui Han"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/d12db92dff4bc05064cd6781971426f4618bfeb8.pdf"
tags: ["query:token-accel"]
score: 8.0
evidence: 可学习KV缓存驱逐与潜在记忆，降低长上下文推理开销
tldr: 长上下文LLM推理中KV缓存随序列长度线性增长成为瓶颈，而现有驱逐策略多为启发式，难以刻画输入相关的token重要性。论文提出IndexMem，用可学习索引器预测KV重要性，并引入潜在记忆保存被驱逐信息以避免不可逆遗忘。实验显示该方法在长上下文检索任务中优于启发式驱逐策略，兼顾了缓存效率与信息保留。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有KV驱逐策略多为启发式，难以捕捉输入相关的token重要性，且永久丢弃会造成不可逆信息损失。
method: 设计可学习索引器预测KV重要性，并引入潜在记忆模块保留被驱逐token的信息。
result: 在长上下文检索任务中取得优于启发式驱逐方法的表现，缓解长距离信息遗忘问题。
conclusion: 学习式重要性估计与记忆保留相结合可提升KV缓存压缩下的长上下文推理质量。
---

## Abstract
Large Language Models (LLMs) are increasingly expected to operate over long contexts, yet standard softmax attention incurs a KV cache that grows linearly with sequence length, quickly becoming the bottleneck for long context inference. A practical remedy is to evict less important KV entries; however, existing eviction policies are largely heuristic and struggle to capture the rich, input-dependent distribution of token importance. In this work, we introduce a **learnable indexer** that predicts KV importance, enabling more accurate retention of critical tokens. Meanwhile, naively evicting tokens permanently discards their information, leading to irreversible forgetting and degraded retrieval over long ranges. To address this, we propose a lightweight **latent memory module** that compresses evicted tokens into a compact, online-updated state and provides residual readouts to compensate for the attention contributions lost through KV eviction. 
Collectively, our method enables accurate long-context inference under a bounded KV budget, delivering consistent improvements on RULER (4K/16K) across Qwen, Mistral, and Llama models (up to 25 points under aggressive eviction), markedly more stable Needle-in-a-Haystack retrieval, and superior LongBench scores and compression curves compared to existing eviction policies.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
可学习KV缓存驱逐与潜在记忆，降低长上下文推理开销。

### 2. 核心内容
长上下文LLM推理中KV缓存随序列长度线性增长成为瓶颈，而现有驱逐策略多为启发式，难以刻画输入相关的token重要性。论文提出IndexMem，用可学习索引器预测KV重要性，并引入潜在记忆保存被驱逐信息以避免不可逆遗忘。实验显示该方法在长上下文检索任务中优于启发式驱逐策略，兼顾了缓存效率与信息保留。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=SKXkGLbXdB](https://openreview.net/forum?id=SKXkGLbXdB)
