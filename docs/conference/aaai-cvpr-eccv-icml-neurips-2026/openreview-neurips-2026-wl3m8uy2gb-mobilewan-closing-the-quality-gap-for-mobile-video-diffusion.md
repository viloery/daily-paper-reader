---
title: "MobileWan: Closing the Quality Gap for Mobile Video Diffusion"
title_zh: MobileWan：弥合移动端视频扩散的质量差距
authors: "Mohsen Ghafoorian, Denis Korzhenkov, Adil Karjauv, Ioannis Lelekas, Noor Fathima, Spyridon Stasis, Animesh Karnewar, Amirhossein Habibian"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=WL3m8Uy2Gb"
tags: ["query:token-accel"]
score: 9.0
evidence: 面向移动端视频扩散的循环蒸馏与结构化压缩，兼顾生成质量
tldr: 现有移动端视频扩散模型受限于0.4至1.8B的小参数规模，生成质量难以接近服务器级模型。本文从Wan2.2-5B出发，提出循环蒸馏框架将视频生成改写为分块自回归过程，并结合结构化压缩把5B视频扩散Transformer部署到内存受限的移动硬件上。实验表明该方案在显著降低部署开销的同时缩小了移动端与服务器端视频生成的质量差距，说明高质量移动视频生成不必依赖小模型。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 现有移动端视频扩散模型参数规模受限，生成质量明显落后于服务器级大模型。
method: 以5B视频扩散Transformer为起点，采用循环蒸馏框架将生成改写为分块自回归，并配合结构化压缩降低内存占用。
result: 在内存受限的移动设备上高效部署5B模型，显著缩小了移动端与服务器端的视频生成质量差距。
conclusion: 高质量移动视频生成不必依赖小模型，蒸馏与压缩结合可让大模型落地移动端。
---

## Abstract
Recent advances in video diffusion have been driven by scaling transformer-based architectures to billions of parameters, substantially improving visual fidelity and motion coherence. In contrast, existing mobile video diffusion models remain limited to relatively small parameter budgets, typically 0.4–1.8B, restricting generation quality. In this work, we show that high-quality mobile video generation does not require small models. Instead, we demonstrate that a server-scale 5B-parameter video diffusion transformer can be deployed efficiently on memory-constrained mobile hardware through recurrent reformulation and structured compression.  Starting from Wan2.2-5B, we rely on a recurrent distillation framework that converts video generation into a chunk-wise autoregressive process with constant-memory attention computation. Combined with causal linear attention, the model operates as an RNN at inference time while preserving temporal coherence across chunks. We further propose a learnable attention head pruning method based on binary per-head gates optimized end-to-end using a noise-biased sparsity objective and distillation-based finetuning. Together with sampling-step distillation and memory-optimized VAE decoding, MobileWan becomes the first 5B-scale video diffusion model deployable on a commercial mobile device. Our system generates 5-second 480x832 videos at 16 FPS in 20 seconds end-to-end latency, achieving a VBench score of 83.79 and establishing a new state of the art in mobile video generation. The model checkpoint will be released.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向移动端视频扩散的循环蒸馏与结构化压缩，兼顾生成质量。

### 2. 核心内容
现有移动端视频扩散模型受限于0.4至1.8B的小参数规模，生成质量难以接近服务器级模型。本文从Wan2.2-5B出发，提出循环蒸馏框架将视频生成改写为分块自回归过程，并结合结构化压缩把5B视频扩散Transformer部署到内存受限的移动硬件上。实验表明该方案在显著降低部署开销的同时缩小了移动端与服务器端视频生成的质量差距，说明高质量移动视频生成不必依赖小模型。

### 3. 对应检索需求
quality preservation strategies in accelerated video generation distillation。

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=WL3m8Uy2Gb](https://openreview.net/forum?id=WL3m8Uy2Gb)
