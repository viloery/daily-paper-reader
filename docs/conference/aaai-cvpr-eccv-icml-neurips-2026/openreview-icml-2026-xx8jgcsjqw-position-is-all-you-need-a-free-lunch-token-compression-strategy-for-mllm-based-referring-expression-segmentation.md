---
title: "Position Is All You Need: A Free Lunch Token Compression Strategy for MLLM-based Referring Expression Segmentation"
title_zh: 位置即全部：面向MLLM指代分割的免费午餐式词元压缩策略
authors: "Yuhan Liu, Yixiong Zou, Yuhua Li, Ruixuan Li"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/a99b7c42d1e6c3bd4e64a0751c13ed763860e26c.pdf"
tags: ["query:token-accel"]
score: 7.0
evidence: 在保精度前提下压缩多模态大模型视觉词元
tldr: 多模态大模型驱动的指代分割计算开销高昂，但直接套用词元压缩会出现明显性能下降。本文系统评估常见压缩方法并分析原因，发现该任务要求保留原始位置嵌入与局部邻域空间结构。据此提出一种无需额外训练的词元压缩策略，在压缩视觉词元的同时保持分割精度。实验验证了该策略的有效性，为多模态高效推理提供实用方案。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态大模型指代分割计算开销大，而直接应用现有词元压缩会导致明显性能下降。
method: 通过实验定位压缩失效原因，提出保留原始位置嵌入与局部空间结构的免训练词元压缩策略。
result: 实验显示该策略在显著压缩视觉词元的同时维持了指代分割的精度水平。
conclusion: 表明任务相关的空间与位置信息是压缩保真的关键，为多模态压缩提供设计准则。
---

## Abstract
Referring Expression Segmentation (RES) aims to generate pixel-wise segmentation masks from complex and implicit textual queries. While recent advances in Multimodal Large Language Models (MLLMs) have substantially boosted RES performance, their prohibitive computational overhead remains a critical bottleneck, which, however, is rarely explored. To fill this gap, we first evaluate typical token compression methods on this task and observe a surprising performance degradation. In this paper, we aim to understand this phenomenon for a solution. By extensive experiments, we find that token compression for RES requires preserving the original position embeddings and local neighboring spatial structures, indicating that visual token position information is far more critical than in other tasks. Building on this insight, we ask: Can we design the token compression method purely based on the position information? Therefore, we propose PAYN, a plug-and-play, training-free token compression method that relies solely on position information. PAYN retains tokens that are adequately distributed in every local neighboring region while strictly preserving original positional indices, thereby maintaining spatial relational consistency. Experiments on multiple RES benchmarks demonstrate that our method outperforms existing token compression methods, verifying that position is indeed all you need for token compression in the MLLM-based RES task. Codes are avaliable at https://github.com/YuhanLiu231/PAYN.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
在保精度前提下压缩多模态大模型视觉词元。

### 2. 核心内容
多模态大模型驱动的指代分割计算开销高昂，但直接套用词元压缩会出现明显性能下降。本文系统评估常见压缩方法并分析原因，发现该任务要求保留原始位置嵌入与局部邻域空间结构。据此提出一种无需额外训练的词元压缩策略，在压缩视觉词元的同时保持分割精度。实验验证了该策略的有效性，为多模态高效推理提供实用方案。

### 3. 对应检索需求
How can token compression accelerate large language model inference while preserving accuracy?

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=xX8JgcSJqW](https://openreview.net/forum?id=xX8JgcSJqW)
