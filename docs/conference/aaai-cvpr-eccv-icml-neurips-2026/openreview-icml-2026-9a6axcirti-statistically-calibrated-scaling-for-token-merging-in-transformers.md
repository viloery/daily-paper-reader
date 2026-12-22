---
title: Statistically Calibrated Scaling for Token Merging in Transformers
title_zh: 面向Transformer令牌合并的统计校准缩放
authors: "Qing Zhou, Hongyuan Zhang, Tao Yang, Junyu Gao, Qi Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/c60b169c8ca8c00082e41f0094d792d0d19691b1.pdf"
tags: ["query:token-accel"]
score: 9.0
evidence: 统计校准的令牌合并，在激进压缩下保持推理精度
tldr: 令牌合并虽能通过聚类相似令牌缩短序列以加速Transformer推理，但会扭曲注意力输出并在高压缩率下性能崩溃。本文将令牌合并重新表述为高维统计重建问题，提出径向-角度渐近分解以解耦幅度与分布失真，并据此校准缩放。分析表明该方法在激进保留率下仍能缓解协变量偏移与能量漂移，显著优于比例注意力等启发式方案，为大模型推理加速提供了具理论支撑的压缩方法。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 令牌合并压缩序列以加速推理，但高压缩率下注意力失真导致性能崩溃。
method: 将令牌合并重构为高维统计重建，用径向-角度误差分解校准缩放以缓解能量漂移。
result: 在激进压缩比例下仍保持注意力输出准确，优于比例注意力等启发式方法。
conclusion: 为可解释且鲁棒的令牌压缩加速提供了统计理论框架。
---

## Abstract
Token merging accelerates Transformer inference by clustering similar tokens to reduce sequence length (retention ratio $r$),  but distorts attention outputs, inducing covariate shift in residual streams and performance collapse under high compression. Existing heuristics, such as proportional attention, mitigate mild compression effectively but degrade sharply at aggressive ratios due to unaddressed energy drift and biased attention distributions.
  We reframe token merging as a statistical reconstruction problem in high dimensions and introduce an asymptotic radial-angular decomposition of the reconstruction error, an analytical framework decoupling magnitude and distributional distortions. Minimizing this decomposed risk under minimal assumptions of finite second moments and variance stationarity yields closed-form optimal corrections governed by a single scaling factor $\sqrt{r}$: scaling merged values and shrinking merged logits toward the cluster-size prior. This calibrates both energy balance and distributional fidelity. Extensive experiments on vision Transformers demonstrate superior accuracy and robustness across compression levels.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
统计校准的令牌合并，在激进压缩下保持推理精度。

### 2. 核心内容
令牌合并虽能通过聚类相似令牌缩短序列以加速Transformer推理，但会扭曲注意力输出并在高压缩率下性能崩溃。本文将令牌合并重新表述为高维统计重建问题，提出径向-角度渐近分解以解耦幅度与分布失真，并据此校准缩放。分析表明该方法在激进保留率下仍能缓解协变量偏移与能量漂移，显著优于比例注意力等启发式方案，为大模型推理加速提供了具理论支撑的压缩方法。

### 3. 对应检索需求
How can token compression accelerate large language model inference while preserving accuracy?

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=9A6aXciRTI](https://openreview.net/forum?id=9A6aXciRTI)
