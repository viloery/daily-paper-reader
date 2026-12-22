---
title: Efficient Training-Free Multi-Token Prediction via Embedding-Space Probing
title_zh: 基于嵌入空间探测的高效免训练多token预测
authors: "Raghavv Goel, Mukul Gagrani, Mingu Lee, Christopher Lott"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/4584fcbb57b178071a56f8b3f8a7adbb24350808.pdf"
tags: ["query:token-accel"]
score: 6.0
evidence: 免训练多token预测减少模型调用并提升token吞吐
tldr: 大语言模型虽只经下一token训练，却隐含多token预测能力，现有推测解码方法往往需要额外草稿模型或权重修改。本文提出ESP，一种免训练的嵌入空间探测方法，通过即时构造掩码token并采样Top-K候选组成推测token树，再用轻量剪枝保留高概率续写，并在生成时并行验证。实验显示该方法在保持无损解码的前提下显著减少模型调用次数并提升token吞吐，为无需额外模型的推理加速提供了简单方案。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 推测解码加速常依赖草稿模型或权重修改，部署成本较高。
method: 用嵌入空间掩码token探测模型，构建Top-K推测token树并剪枝后并行验证。
result: 在无损解码条件下显著减少模型调用次数并提升token吞吐。
conclusion: 提供了一种无需训练与草稿模型的通用多token预测加速范式。
---

## Abstract
Large Language Models (LLMs) possess latent multi-token prediction (MTP) abilities despite being trained only for next-token generation. We introduce ESP (Embedding-Space Probing), a simple and training-free MTP method that probes an LLM using on-the-fly mask tokens drawn from its embedding space, enabling parallel future-token prediction without modifying weights or relying on draft models.
ESP constructs a speculative token tree by sampling Top-K candidates from mask-token logits and applies a lightweight pruning rule to retain high-probability continuations. During generation, predictions are verified in parallel, yielding lossless decoding while significantly reducing model calls and increasing token throughput.
ESP consistently outperforms existing training-free baselines, improving acceptance length by $7$–$11$% over Lookahead Decoding on LLaMA3 and $7$–$8$% on Qwen3, and increasing throughput by up to $15$–$19$% over the strongest baseline.
Finally, we provide theoretical insight and empirical evidence showing that decoder layers naturally align mask-token representations with next-token states, enabling accurate multi-step prediction without retraining or auxiliary models.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
免训练多token预测减少模型调用并提升token吞吐。

### 2. 核心内容
大语言模型虽只经下一token训练，却隐含多token预测能力，现有推测解码方法往往需要额外草稿模型或权重修改。本文提出ESP，一种免训练的嵌入空间探测方法，通过即时构造掩码token并采样Top-K候选组成推测token树，再用轻量剪枝保留高概率续写，并在生成时并行验证。实验显示该方法在保持无损解码的前提下显著减少模型调用次数并提升token吞吐，为无需额外模型的推理加速提供了简单方案。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=mKj4fO0BU4](https://openreview.net/forum?id=mKj4fO0BU4)
