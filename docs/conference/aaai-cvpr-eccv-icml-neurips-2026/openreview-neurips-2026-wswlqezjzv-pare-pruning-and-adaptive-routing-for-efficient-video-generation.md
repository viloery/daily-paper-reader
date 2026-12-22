---
title: "PARE: Pruning and Adaptive Routing for Efficient Video Generation"
title_zh: PARE：面向高效视频生成的剪枝与自适应路由
authors: "Yutong Wang, Yunke Wang, Tianfan Xue, Yu Qiao, Yaohui WANG, Xinyuan Chen, Chang Xu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=WSWLqEZjZV"
tags: ["query:token-accel"]
score: 8.0
evidence: 结构感知剪枝与输入自适应路由降低视频扩散Transformer计算量
tldr: 视频扩散Transformer生成质量高但计算昂贵，现有压缩宽度、深度或采样步数的方法多采用固定结构，无法适应不同输入和去噪阶段。PARE提出联合压缩宽度与深度的方案：在宽度上按注意力头的空间与时间角色设计重要性打分，避免过早剪掉运动关键的时间头；在深度上训练轻量路由实现输入自适应。实验显示该方法在显著降低计算的同时保持了生成视频质量，为高效视频生成提供了结构自适应压缩思路。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 视频扩散Transformer计算开销大，现有压缩方法结构固定，难以适配不同输入与去噪阶段。
method: 提出PARE，结合区分时空注意力头的结构感知剪枝与按去噪阶段和输入的轻量自适应路由。
result: 实验表明PARE在显著减少计算量的同时保持了生成视频的视觉质量与运动一致性。
conclusion: 该工作说明结构感知的宽度深度联合压缩可有效提升视频生成推理效率。
---

## Abstract
Video Diffusion Transformers (DiTs) generate high-quality videos but demand substantial compute due to wide blocks, deep architectures, and iterative sampling. Recent methods reduce cost by compressing width, depth, or sampling steps, but typically commit to a fixed architecture that cannot adapt to individual inputs or denoising stages. We propose PARE (Pruning and Adaptive Routing for Efficient video generation), which jointly compresses width and depth with structure-aware pruning and input-adaptive routing. For width, we observe that attention heads specialize into spatial and temporal roles, and design importance scoring that accounts for this distinction to prevent motion-critical temporal heads from being pruned prematurely. For depth, we train a lightweight router conditioned on denoising timestep and visual content to dynamically select which blocks to execute at each step, enabling per-input compute adaptation rather than static block removal. A progressive pipeline first recovers width-pruned quality via distillation, then jointly optimizes the student and router to decouple the two learning objectives. Experiments on Wan2.1-14B for both image-to-video and text-to-video generation show that PARE substantially reduces per-step computation while preserving quality across VBench dimensions, and composes with step distillation for further acceleration.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
结构感知剪枝与输入自适应路由降低视频扩散Transformer计算量。

### 2. 核心内容
视频扩散Transformer生成质量高但计算昂贵，现有压缩宽度、深度或采样步数的方法多采用固定结构，无法适应不同输入和去噪阶段。PARE提出联合压缩宽度与深度的方案：在宽度上按注意力头的空间与时间角色设计重要性打分，避免过早剪掉运动关键的时间头；在深度上训练轻量路由实现输入自适应。实验显示该方法在显著降低计算的同时保持了生成视频质量，为高效视频生成提供了结构自适应压缩思路。

### 3. 对应检索需求
Approaches to reduce token computation in video generation without degrading output quality.

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=WSWLqEZjZV](https://openreview.net/forum?id=WSWLqEZjZV)
