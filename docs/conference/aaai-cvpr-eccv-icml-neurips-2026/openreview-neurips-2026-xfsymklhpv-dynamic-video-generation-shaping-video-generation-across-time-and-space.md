---
title: "Dynamic Video Generation: Shaping Video Generation Across Time and Space"
title_zh: 动态视频生成：跨时间与空间塑造视频生成
authors: "Shikang Zheng, Jingkai Huang, Jiacheng Liu, Guantao Chen, Lixuan He, Yuqi Lin, Peiliang Cai, Linfeng Zhang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=XFSYmKLhpv"
tags: ["query:token-accel"]
score: 9.0
evidence: 时空联合分配计算以减少视频生成每步词元且不损画质
tldr: 扩散视频生成在每个时间步都要处理大量词元，迭代去噪成本高昂，而渐进分辨率采样在视频中因时空需求多样而难以直接推广。本文提出动态视频生成框架DVG，在时间与空间维度联合分配计算，根据视频的时空复杂度动态调整各阶段的词元规模。实验表明该方法在显著降低计算量的同时保持了生成质量。这为视频生成中减少词元计算而不牺牲画质提供了系统方案。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 扩散视频生成每步处理大量词元导致计算昂贵，而单维度压缩加速有限或损害质量。
method: 提出DVG框架，在时间与空间维度联合分配计算，按视频时空需求动态调整各阶段词元规模。
result: 实验显示该方法在显著降低去噪计算量的同时保持了生成质量，优于单维度压缩策略。
conclusion: 表明时空联合的动态计算分配可在不牺牲画质的前提下有效加速视频生成。
---

## Abstract
Diffusion models have achieved impressive performance in video generation, but their iterative denoising process remains computationally expensive due to the large number of tokens processed at each timestep. Recently, progressive resolution sampling has emerged as a promising acceleration approach by reducing latent resolution in early stages. However, scaling this idea to video generation remains challenging, as the additional temporal dimension introduces diverse spatio-temporal demands across different videos, and compressing only a single dimension often leads to limited acceleration or degraded quality. Therefore, we propose \textbf{DVG}, a \textbf{D}ynamic \textbf{V}ideo \textbf{G}eneration framework that jointly allocates computation across time and space, automatically selecting content-aware acceleration strategies without manual tuning or retraining. \textbf{DVG} achieves near-lossless acceleration across models and tasks, reaching up to \textbf{7$\times$} speedup on HunyuanVideo and HunyuanVideo-1.5, and \textbf{18$\times$} when combined with distillation, demonstrating its potential as a key component in today’s large-scale efficient video generation systems. \emph{Our code is in supplementary material and will be released on Github.}

---

## 论文详细总结（自动生成）

### 1. 检索相关性
时空联合分配计算以减少视频生成每步词元且不损画质。

### 2. 核心内容
扩散视频生成在每个时间步都要处理大量词元，迭代去噪成本高昂，而渐进分辨率采样在视频中因时空需求多样而难以直接推广。本文提出动态视频生成框架DVG，在时间与空间维度联合分配计算，根据视频的时空复杂度动态调整各阶段的词元规模。实验表明该方法在显著降低计算量的同时保持了生成质量。这为视频生成中减少词元计算而不牺牲画质提供了系统方案。

### 3. 对应检索需求
Approaches to reduce token computation in video generation without degrading output quality.

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=XFSYmKLhpv](https://openreview.net/forum?id=XFSYmKLhpv)
