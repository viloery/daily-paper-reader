---
title: Harnessing Image Diffusion Prior for Photo-Realistic Video Restoration
title_zh: 利用图像扩散先验实现照片级真实视频复原
authors: "Fanghua Yu, Hongyu An, Jinfan Hu, Xinqi Lin, Zhiyuan You, Jian Wang, Hongyang Li, Chao Dong, Jinjin Gu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=conEYoQsmd"
tags: ["query:token-accel"]
score: 4.0
evidence: 利用图像扩散先验实现时序一致的视频复原
tldr: 图像扩散模型能生成丰富细节，但其随机性细节合成会带来时序不一致，难以直接迁移到视频复原；现有视频复原方法提升时序连贯却牺牲视觉保真。本文提出生成式视频复原方法，结合噪声能量重平衡抑制破坏结构的低频随机性、运动对齐噪声扭曲沿物体运动传播细节，并引入自监督去噪编码器。实验在保真度与时序稳定性之间取得更好平衡，缩小了图像级质量与视频级稳定性的差距。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 图像扩散先验细节丰富，但随机细节合成导致时序不一致，视频复原难以兼顾保真与稳定。
method: 提出噪声能量重平衡、运动对齐噪声扭曲与自监督去噪编码器，实现时序一致的细节合成。
result: 在保持时序稳定性的同时提升了视频复原的视觉保真度，缩小了图像级与视频级质量差距。
conclusion: 为迁移图像扩散先验到视频复原提供了兼顾保真度与时序一致性的生成式方案。
---

## Abstract
Recent image generation models produce photo-realistic results with rich details, but transferring their powerful priors to video restoration remains difficult due to temporal inconsistency from stochastic detail synthesis. Existing video restoration methods improve temporal coherence but often sacrifice visual fidelity, leaving a gap between image-level quality and video-level stability. We propose a generative video restoration method that bridges this gap by enabling temporally consistent detail synthesis from image generation priors. Our method combines noise energy rebalancing to suppress structure-disturbing low-frequency stochasticity, motion-aligned noise warping to propagate details along object motion, a self-supervised denoising encoder to mitigate encoder-induced temporal uncertainty, and decoupled temporal attention to model cross-frame dependencies. Together, these components preserve fidelity, enhance fine-grained realism, and maintain temporal consistency. Extensive experiments show that our method substantially outperforms existing video restoration approaches in visual quality, detail richness, and temporal stability.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
利用图像扩散先验实现时序一致的视频复原。

### 2. 核心内容
图像扩散模型能生成丰富细节，但其随机性细节合成会带来时序不一致，难以直接迁移到视频复原；现有视频复原方法提升时序连贯却牺牲视觉保真。本文提出生成式视频复原方法，结合噪声能量重平衡抑制破坏结构的低频随机性、运动对齐噪声扭曲沿物体运动传播细节，并引入自监督去噪编码器。实验在保真度与时序稳定性之间取得更好平衡，缩小了图像级质量与视频级稳定性的差距。

### 3. 对应检索需求
research papers on video generation models and methods。

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=conEYoQsmd](https://openreview.net/forum?id=conEYoQsmd)
