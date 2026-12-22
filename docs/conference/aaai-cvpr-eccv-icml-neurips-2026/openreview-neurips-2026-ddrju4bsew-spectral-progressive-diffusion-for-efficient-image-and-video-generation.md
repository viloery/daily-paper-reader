---
title: Spectral Progressive Diffusion for Efficient Image and Video Generation
title_zh: 面向高效图像与视频生成的谱渐进扩散
authors: "Howard Xiao, Brian Chao, Lior Yariv, Gordon Wetzstein"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=ddRju4BSEw"
tags: ["query:token-accel"]
score: 7.0
evidence: 通过渐进分辨率增长实现图像与视频扩散生成的免训练加速框架
tldr: 扩散模型在去噪早期主要生成低频成分，对噪声主导的高频做高分辨率计算存在冗余。论文提出谱渐进扩散框架，沿去噪轨迹逐步提升分辨率，并设计谱噪声扩展机制与基于功率谱的最优分辨率调度。实验表明该框架支持免训练加速，在图像与视频生成中减少计算量并保持生成质量。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 扩散去噪早期高分辨率上的高频分量仍由噪声主导，相应计算存在明显冗余。
method: 提出谱渐进扩散，设计谱噪声扩展机制并依据模型功率谱推导最优分辨率增长调度。
result: 支持免训练加速，在图像与视频生成中降低计算量同时保持生成质量。
conclusion: 沿去噪轨迹渐进提升分辨率为扩散模型高效生成提供了通用加速框架。
---

## Abstract
Diffusion models have been shown to implicitly generate visual content autoregressively in the frequency domain, where low-frequency components are generated earlier in the denoising process while high-frequency details emerge only in later timesteps. This structure offers a natural opportunity for efficient generation, as high-resolution computation on noise-dominated frequencies is largely redundant. We propose Spectral Progressive Diffusion, a general framework that progressively grows resolution along the denoising trajectory of pretrained diffusion models. To this end, we develop a spectral noise expansion mechanism and derive an optimal resolution schedule from the model's power spectrum. Our framework supports training-free acceleration and a novel fine-tuning recipe that further improves efficiency and quality. We demonstrate significant speedups on state-of-the-art pretrained image and video generation models while preserving visual quality.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过渐进分辨率增长实现图像与视频扩散生成的免训练加速框架。

### 2. 核心内容
扩散模型在去噪早期主要生成低频成分，对噪声主导的高频做高分辨率计算存在冗余。论文提出谱渐进扩散框架，沿去噪轨迹逐步提升分辨率，并设计谱噪声扩展机制与基于功率谱的最优分辨率调度。实验表明该框架支持免训练加速，在图像与视频生成中减少计算量并保持生成质量。

### 3. 对应检索需求
research papers on video generation models and methods。

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=ddRju4BSEw](https://openreview.net/forum?id=ddRju4BSEw)
