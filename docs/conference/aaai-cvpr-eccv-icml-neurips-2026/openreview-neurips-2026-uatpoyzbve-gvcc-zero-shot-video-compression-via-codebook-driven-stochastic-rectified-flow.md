---
title: "GVCC: Zero-Shot Video Compression via Codebook-Driven Stochastic Rectified Flow"
title_zh: GVCC：基于码本驱动随机整流流的零样本视频压缩
authors: "Ziyue Zeng, Xun Su, Haoyuan Liu, Bingyu Lu, Yui Tatsumi, Hiroshi Watanabe"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=uATPoYzBvE"
tags: ["query:token-accel"]
score: 4.0
evidence: 以预训练生成式视频模型为解码器实现超低码率高保真重建
tldr: 超低码率视频压缩需要从后验采样合理视频而非回归平滑均值，但现有生成式视频模型多用确定性ODE采样，缺少逐步骤的随机信息传输通道。GVCC提出零样本框架，将预训练视频生成模型直接作为解码器，并把确定性流采样器转换为等价的边缘保持随机过程，使比特流可编码每步随机量来指定生成轨迹。实验显示该编解码器在超低码率下获得更高保真重建，拓展了生成模型在压缩领域的应用。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 超低码率下需采样后验而非回归平滑均值，但确定性流采样器缺少信息传输通道。
method: 提出GVCC零样本框架，把预训练视频生成模型作为解码器并将确定性流采样转为边缘保持的随机过程。
result: 实验表明该框架能在超低码率下实现更高保真度的视频重建，优于确定性采样基线。
conclusion: 该工作把生成式视频模型直接用作解码器，为极低码率神经视频压缩提供了新范式。
---

## Abstract
At ultra-low bitrates, high-fidelity reconstruction requires sampling plausible videos from the posterior rather than regressing to oversmoothed conditional means. We propose Generative Video Codebook Codec (GVCC), a zero-shot framework in which a pretrained video generative model serves directly as the decoder, and the transmitted bitstream specifies its generation trajectory. Modern rectified-flow video models are typically sampled with deterministic ODE solvers, which leave no per-step stochastic channel for transmitting compressed information. GVCC addresses this by converting the deterministic flow sampler into an equivalent marginal-preserving stochastic process, so that information can be transmitted by encoding the per-step stochastic innovations. Unlike images, videos introduce longer temporal dependencies and more diverse conditioning modes. We instantiate GVCC in three practical modes: Text-to-Video (T2V) without a reference frame, autoregressive Image-to-Video (I2V) with tail latent correction, and First-Last-Frame-to-Video (FLF2V) with boundary-sharing Group of Pictures (GOP) chaining. On UVG, GVCC achieves the lowest LPIPS among evaluated baselines across three representative bitrate regimes (down to ${\sim}$0.003\,bpp), with 65\% LPIPS reduction over DCVC-RT at matched bitrate.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
以预训练生成式视频模型为解码器实现超低码率高保真重建。

### 2. 核心内容
超低码率视频压缩需要从后验采样合理视频而非回归平滑均值，但现有生成式视频模型多用确定性ODE采样，缺少逐步骤的随机信息传输通道。GVCC提出零样本框架，将预训练视频生成模型直接作为解码器，并把确定性流采样器转换为等价的边缘保持随机过程，使比特流可编码每步随机量来指定生成轨迹。实验显示该编解码器在超低码率下获得更高保真重建，拓展了生成模型在压缩领域的应用。

### 3. 对应检索需求
research papers on video generation models and methods。

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=uATPoYzBvE](https://openreview.net/forum?id=uATPoYzBvE)
