---
title: "EntropyCache: Decoded Token Entropy Guided KV Caching for Diffusion Language Models"
title_zh: EntropyCache：面向扩散语言模型的解码Token熵引导KV缓存
authors: "Minsoo Cheong, Donghyun Son, Woosang Lim, Sungjoo Yoo"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=QX9lXOB8FY"
tags: ["query:token-accel"]
score: 7.0
evidence: 免训练KV缓存方法，减少扩散语言模型推理中的冗余重算
tldr: 扩散语言模型的双向注意力使无损KV缓存失效，每个去噪步都需完整前向计算，而现有近似缓存方法的决策开销随上下文或模型深度增长。论文提出免训练的EntropyCache，以新解码token分布的最大熵作为常量开销信号来判断何时重算缓存。实验表明该信号能有效刻画缓存漂移，在降低计算量的同时保持生成质量。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 扩散语言模型双向注意力无法无损缓存，现有近似KV缓存方法的决策开销随上下文长度或模型深度增长。
method: 提出免训练EntropyCache，利用新解码token分布的最大熵作为低成本信号决定何时重算KV缓存。
result: 实验发现解码熵与缓存漂移相关，可在常数开销下减少冗余重算并保持生成质量。
conclusion: 以解码熵作为缓存陈旧度代理，为扩散语言模型的高效推理提供了轻量方案。
---

## Abstract
Diffusion-based large language models (dLLMs) rely on bidirectional attention, which prevents lossless KV caching and requires a full forward pass at every denoising step. Existing approximate KV caching methods reduce this cost by selectively updating cached states, but their decision overhead scales with context length or model depth. We propose EntropyCache, a training-free KV caching method that uses the maximum entropy of newly decoded token distributions as a constant-cost signal for deciding *when* to recompute. Our design is grounded in two empirical observations: (1) decoded token entropy correlates with KV cache drift, providing a cheap proxy for cache staleness, and (2) feature volatility of decoded tokens persists for multiple steps after unmasking, motivating recomputation of the $k$ most recently decoded tokens. The skip-or-recompute decision requires only $O(V)$ computation per step, independent of context length and model scale. Experiments on LLaDA-8B-Instruct and Dream-7B-Instruct show that EntropyCache achieves 15.2×–26.4× speedup on standard benchmarks and 22.4×–24.1× on chain-of-thought benchmarks against vanilla baselines, with competitive accuracy and decision overhead accounting for only 0.5% of inference time.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
免训练KV缓存方法，减少扩散语言模型推理中的冗余重算。

### 2. 核心内容
扩散语言模型的双向注意力使无损KV缓存失效，每个去噪步都需完整前向计算，而现有近似缓存方法的决策开销随上下文或模型深度增长。论文提出免训练的EntropyCache，以新解码token分布的最大熵作为常量开销信号来判断何时重算缓存。实验表明该信号能有效刻画缓存漂移，在降低计算量的同时保持生成质量。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=QX9lXOB8FY](https://openreview.net/forum?id=QX9lXOB8FY)
