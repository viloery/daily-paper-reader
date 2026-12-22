---
title: "LIPAR: Latent Inter-Frame Pruning with Attention Recovery"
title_zh: LIPAR：带注意力恢复的潜在帧间剪枝
authors: "Dennis Y Menn, Yuedong Yang, Bokun Wang, Xiwen Wei, Mustafa Munir, Feng Liang, Radu Marculescu, Chenfeng Xu, Diana Marculescu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=rREHWFZNpH"
tags: ["query:token-accel"]
score: 9.0
evidence: 在视频生成中剪枝重复潜在patch并用注意力恢复保持视觉质量
tldr: 视频生成模型计算延迟高，难以实现实时生成，其潜在patch间存在大量时间冗余。论文提出LIPAR框架，检测并跳过重复潜在patch的重计算，并设计注意力恢复机制近似被剪枝token的注意力值以消除伪影。实验表明该方法在显著提升生成吞吐的同时抑制了朴素剪枝带来的视觉瑕疵，为视频生成加速提供了质量保持方案。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 视频生成模型推理延迟高，但潜在patch间存在大量帧间时间冗余未被利用。
method: 提出LIPAR，检测并跳过重复潜在patch计算，并用注意力恢复机制近似被剪枝token的注意力值。
result: 在提升生成吞吐的同时消除朴素剪枝导致的视觉伪影，保持生成质量。
conclusion: 剪枝与注意力恢复结合可在降低视频生成token计算的同时维持输出质量。
---

## Abstract
Video generation enables text-to-video synthesis, video editing, and motion-controlled content creation. However, current video generation models suffer from high computational latency, rendering true real-time capabilities infeasible for down stream tasks. We address this limitation by exploiting the temporal redundancy inherent in video latent patches. To this end, we propose the Latent Inter-frame Pruning with Attention Recovery (LIPAR) framework, which detects and skips recomputing duplicated latent patches. Additionally, we introduce a novel Attention Recovery mechanism that approximates the attention values of pruned tokens, thereby removing visual artifacts arising from naively applying the pruning method. Empirically, our method increases generation throughput by $1.45\times$, on average achieving 12.2 FPS on an NVIDIA A6000 compared to the baseline 8.4 FPS. The proposed method does not compromise generation quality and can be seamlessly integrated with Diffusion Transformer without additional training. Our approach effectively bridges the gap between traditional compression algorithms and modern generative pipelines.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
在视频生成中剪枝重复潜在patch并用注意力恢复保持视觉质量。

### 2. 核心内容
视频生成模型计算延迟高，难以实现实时生成，其潜在patch间存在大量时间冗余。论文提出LIPAR框架，检测并跳过重复潜在patch的重计算，并设计注意力恢复机制近似被剪枝token的注意力值以消除伪影。实验表明该方法在显著提升生成吞吐的同时抑制了朴素剪枝带来的视觉瑕疵，为视频生成加速提供了质量保持方案。

### 3. 对应检索需求
Approaches to reduce token computation in video generation without degrading output quality.

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=rREHWFZNpH](https://openreview.net/forum?id=rREHWFZNpH)
