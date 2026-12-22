---
title: "Beyond Selection: Token Parameterization for Extreme Visual Token Compression"
title_zh: 超越选择：面向极端视觉Token压缩的Token参数化方法
authors: "Rui Zhong, YU LI, Zheyu Yan, Cheng Zhuo"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=YySQ07LVAC"
tags: ["query:token-accel"]
score: 8.0
evidence: 通过token参数化实现视觉token压缩，在极端预算下提升视觉语言模型效率
tldr: 视觉token压缩可提升视觉语言模型效率，但在极端压缩预算下，token剪枝会破坏视觉定位，而学习式重采样器会增加参数量、注意力开销与训练复杂度。本文从token参数化视角重新审视压缩，将基变换与结构化截断同坐标组织分离，并把可压缩性与可学习性形式化为统一目标函数。据此设计的轻量四步编码器Braco在极端压缩下兼顾视觉定位与效率，为视觉token压缩提供了新的分析框架与实现方案。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 极端压缩预算下token剪枝破坏视觉定位，学习式重采样器又增加参数、注意力开销与训练复杂度。
method: 从token参数化视角分离基变换截断与坐标组织，将可压缩性与可学习性形式化为统一目标函数，并设计四步轻量编码器Braco。
result: 在极端视觉token压缩预算下保持视觉定位能力，同时避免重采样器带来的参数与计算开销。
conclusion: 为视觉token压缩提供了可压缩性与可学习性的统一视角，兼顾效率与视觉语义保持。
---

## Abstract
Visual-token compression is effective for improving the efficiency of vision-language models, but under extreme compression budgets, token pruning can break visual grounding while learned resamplers increase parameter count, attention cost, and training complexity. We revisit compression through a token parameterization lens, separating (i) basis transformation and structured truncation (retained subspace/compressibility) from (ii) coordinate organization (optimization and cross-modal alignment). This view yields two coupled objectives, compressibility and learnability, which we formalize as unified functionals. Guided by these objectives, we design Braco, a lightweight four-step coder that combines transform-basis truncation, input-independent basis-coordinate embeddings, budget-dependent orthogonal re-parameterization, and learned spatial residual tokens from lightweight pooling. Experiments show that Braco forms the favorable empirical accuracy-efficiency frontier under compression ratios from $23\times$ to $64\times$ and remains competitive at $144\times$, reaching 95.2\% accuracy while reducing prefill FLOPs by 84.2\%--86.7\% relative to the uncompressed upper bound. Against prior methods, Braco matches or improves accuracy while achieving up to $\sim$36\% end-to-end speedup and using $16.6\times$/$78.8\times$ lower compressor latency/FLOPs.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过token参数化实现视觉token压缩，在极端预算下提升视觉语言模型效率。

### 2. 核心内容
视觉token压缩可提升视觉语言模型效率，但在极端压缩预算下，token剪枝会破坏视觉定位，而学习式重采样器会增加参数量、注意力开销与训练复杂度。本文从token参数化视角重新审视压缩，将基变换与结构化截断同坐标组织分离，并把可压缩性与可学习性形式化为统一目标函数。据此设计的轻量四步编码器Braco在极端压缩下兼顾视觉定位与效率，为视觉token压缩提供了新的分析框架与实现方案。

### 3. 对应检索需求
token compression methods for efficient language model inference。

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=YySQ07LVAC](https://openreview.net/forum?id=YySQ07LVAC)
