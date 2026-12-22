---
title: "RefDecoder: Enhancing Visual Generation with Conditional Video Decoding"
title_zh: RefDecoder：用条件视频解码增强视觉生成
authors: "Xiang Fan, Yuheng Wang, Bohan Fang, Jason Ren, Ranjay Krishna"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=wtsf0kmI37"
tags: ["query:token-accel"]
score: 5.0
evidence: 条件视频解码器提升图像到视频生成保真度
tldr: 潜扩散视频生成中，去噪网络高度依赖条件输入，而解码器往往保持无条件，导致细节丢失与结构不一致。本文指出这种架构不对称是画质退化的原因，并提出参考条件视频VAE解码器RefDecoder，在解码过程中直接注入参考图像以保持结构完整性。实验表明该方法在图像驱动视频生成中更好地保留了源图像的纹理与结构。这为提升视频生成保真度提供了新的解码端思路。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 潜扩散视频模型中解码器通常无条件，导致相对输入图像的细节丢失与结构不一致。
method: 提出参考条件视频VAE解码器RefDecoder，在解码过程中直接注入参考图像以保持结构纹理。
result: 实验显示该解码器在图像驱动视频生成中更好地保持了源图像的结构与纹理保真度。
conclusion: 表明解码端的条件注入是提升视频生成保真度的重要方向，可与现有生成流程结合。
---

## Abstract
Image-to-video generation powers a vast array of downstream applications. However, while the de facto standard, ie, latent diffusion models, typically employ heavily conditioned denoising networks, their decoders often remain unconditional. We observe that this architectural asymmetry leads to significant loss of detail and inconsistency relative to the input image. To address this, we argue that the decoder requires equal conditioning to preserve structural integrity. We focus specifically on image-based generation tasks, where maintaining the structural and textural integrity of the source image is paramount. We introduce RefDecoder, a reference-conditioned video VAE decoder by injecting the reference image directly into the decoding process via reference attention. Specifically, a lightweight image encoder maps the reference frame into the detail-rich high-dimensional tokens, which are co-processed with the denoised video latent tokens at each decoder up-sampling stage. We demonstrate consistent improvements across several distinct decoder backbones (eg, Wan 2.1 and VideoVAE+) achieving consistent improvement on three reconstruction benchmarks. Notably, RefDecoder can be directly swapped into existing video generation systems without additional fine-tuning, and we report across-the-board improvements in subject consistency, background consistency, and overall quality scores on the VBench I2V benchmark. Furthermore, RefDecoder generalizes well to other visual generation tasks such as style transfer.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
条件视频解码器提升图像到视频生成保真度。

### 2. 核心内容
潜扩散视频生成中，去噪网络高度依赖条件输入，而解码器往往保持无条件，导致细节丢失与结构不一致。本文指出这种架构不对称是画质退化的原因，并提出参考条件视频VAE解码器RefDecoder，在解码过程中直接注入参考图像以保持结构完整性。实验表明该方法在图像驱动视频生成中更好地保留了源图像的纹理与结构。这为提升视频生成保真度提供了新的解码端思路。

### 3. 对应检索需求
research papers on video generation models and methods。

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=wtsf0kmI37](https://openreview.net/forum?id=wtsf0kmI37)
