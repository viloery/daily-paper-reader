---
title: "MoEZip: Routing-Aware KV Cache Compression for Sparse Mixture-of-Experts LLMs"
title_zh: MoEZip：面向稀疏混合专家大模型的感知路由KV缓存压缩
authors: "Minsang Kim, Seung Baek"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=R8hTibgKBX"
tags: ["query:token-accel"]
score: 8.0
evidence: 感知路由的KV缓存压缩，降低稀疏MoE大模型推理显存开销
tldr: 稀疏混合专家大模型在长上下文推理中KV缓存随序列线性增长成为显存瓶颈，而现有压缩方法忽视KV驱逐会改变专家路由、损害生成质量。本文提出MoEZip，基于路由分布的Fisher信息矩阵构造敏感度度量，指导KV缓存的保留与驱逐。实验表明该方法在压缩KV缓存的同时减少路由扰动，保持长上下文生成质量，为MoE模型的高效长文本推理提供了针对性压缩方案。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: MoE大模型长上下文推理受KV缓存显存瓶颈限制，且KV驱逐会改变专家路由。
method: 提出MoEZip，用路由分布Fisher信息矩阵度量扰动敏感度以指导KV缓存压缩。
result: 在压缩KV缓存的同时减少路由变化，保持长上下文生成质量。
conclusion: 为稀疏MoE大模型的长上下文高效推理提供路由感知压缩方案。
---

## Abstract
Mixture-of-Experts (MoE) language models scale model capacity efficiently by activating a small subset of parameters per token. However, in long-context inference, memory remains a major bottleneck because the KV cache grows linearly with sequence length. Existing KV cache compression methods reduce this cost for dense transformers, but overlook a problem specific to MoE: KV eviction can change which experts are selected during answer generation, degrading the generation quality. We propose MoEZip, a routing-aware KV cache compression for sparse MoE language models. To estimate the sensitivity of expert routing to perturbation, we propose a novel metric based on the Fisher information matrix of routing distributions. MoEZip combines this metric with attention weights for routing-aware scoring of contexts. Finally, we compose a complementary scoring system that combines eviction methods for dense and sparse-MoE architectures. Experiments show that MoEZip achieves robust performance under aggressive cache compression on various benchmarks. At a KV retention ratio of 10\%, MoEZip improves over the SoTA baseline by +24 and +20 points on average on LongBench and RULER, corresponding to 2.3$\times$ and 4.9$\times$ higher scores, respectively.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
感知路由的KV缓存压缩，降低稀疏MoE大模型推理显存开销。

### 2. 核心内容
稀疏混合专家大模型在长上下文推理中KV缓存随序列线性增长成为显存瓶颈，而现有压缩方法忽视KV驱逐会改变专家路由、损害生成质量。本文提出MoEZip，基于路由分布的Fisher信息矩阵构造敏感度度量，指导KV缓存的保留与驱逐。实验表明该方法在压缩KV缓存的同时减少路由扰动，保持长上下文生成质量，为MoE模型的高效长文本推理提供了针对性压缩方案。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=R8hTibgKBX](https://openreview.net/forum?id=R8hTibgKBX)
