---
title: "TeMPO: Frame-Causal Token Compression for Efficient Video Large Language Model"
title_zh: TeMPO：面向高效视频大语言模型的帧因果词元压缩
authors: "Yingxin Lai, Bo Xu, Yun-ze Pan, Zhiliang Zhu, Baigui Sun, Yang Liu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=6zXzWufbUb"
tags: ["query:token-accel"]
score: 8.0
evidence: 免训练词元压缩降低视频大模型推理成本
tldr: 视频大模型因视觉词元跨帧累积而推理成本高昂，免训练压缩虽能省算力却常在需要后续帧提供新证据时损害推理性能。作者指出其共同失效模式为选择器坍缩，即不同帧的选择器反复保留重叠的词元支撑。为此提出TeMPO，一种帧因果的词元压缩框架，显式跟踪已提交的词元支撑以避免重复选择。实验表明该方法在压缩视觉词元的同时保持视频推理表现。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 视频大模型视觉词元跨帧累积导致推理开销大，而免训练压缩在需要后续帧补充证据时会损害推理。
method: 提出帧因果的词元压缩框架TeMPO，显式跟踪已提交的词元支撑以避免相邻帧重复选择。
result: 实验显示TeMPO在显著压缩视觉词元的同时保持了视频推理与理解性能。
conclusion: 说明跟踪跨帧已保留信息是视频词元压缩保真的关键，为高效视频大模型提供思路。
---

## Abstract
Video large multimodal models incur substantial inference cost because visual tokens accumulate across sampled frames. Training-free token compression can reduce this cost, but it often degrades video reasoning performance when later frames must contribute new evidence over time. We identify a common failure mode behind this degradation: existing compressors do not track the committed support, namely the token support already retained and delivered to the language model by earlier frames. As a result, selectors with different scoring rules repeatedly retain overlapping supports across neighboring frames, a phenomenon we call Selector Collapse. To address this issue, we propose \tempo{}, a frame-causal token compression framework that combines committed-support memory, residual-energy greedy selection, and parameter-free neighborhood fusion. Across four video understanding benchmarks and multiple backbones, \tempo{} consistently improves the accuracy-efficiency trade-off of training-free compression; at 10\% retention, it preserves 99.8\% of vanilla performance on LLaVA-OneVision and improves fixed-budget frame scaling on Qwen2.5-VL to 109.3\% relative accuracy, without retraining, backbone modification, or additional token budget.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
免训练词元压缩降低视频大模型推理成本。

### 2. 核心内容
视频大模型因视觉词元跨帧累积而推理成本高昂，免训练压缩虽能省算力却常在需要后续帧提供新证据时损害推理性能。作者指出其共同失效模式为选择器坍缩，即不同帧的选择器反复保留重叠的词元支撑。为此提出TeMPO，一种帧因果的词元压缩框架，显式跟踪已提交的词元支撑以避免重复选择。实验表明该方法在压缩视觉词元的同时保持视频推理表现。

### 3. 对应检索需求
token compression methods for efficient language model inference。

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=6zXzWufbUb](https://openreview.net/forum?id=6zXzWufbUb)
