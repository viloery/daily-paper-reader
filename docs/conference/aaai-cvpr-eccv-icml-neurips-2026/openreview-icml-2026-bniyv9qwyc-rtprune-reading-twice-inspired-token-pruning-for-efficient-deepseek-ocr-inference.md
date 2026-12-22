---
title: "RTPrune: Reading-Twice Inspired Token Pruning for Efficient DeepSeek-OCR Inference"
title_zh: RTPrune：受二次阅读启发的DeepSeek-OCR高效推理Token剪枝
authors: "Ben Wan, Yan Feng, Zihan Tang, Weizhe Huang, Yuting Zeng, Jia Wang, Tongxuan Liu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/ce134606d073c2b859a1d52b9e4c166dac46c4f3.pdf"
tags: ["query:token-accel"]
score: 8.0
evidence: 两阶段token剪枝在加速DeepSeek-OCR推理的同时保持文本保真度
tldr: DeepSeek-OCR借助视觉文本压缩降低长文本处理成本，但视觉token仍含冗余，而传统VLM剪枝方法难以保持文本保真。作者分析解码过程发现模型呈现先关注高范数token再转移注意力的两阶段阅读轨迹，据此提出RTPrune两阶段token剪枝方法，分别针对两个阶段优先保留关键视觉token。实验表明该方法在加速OCR推理的同时更好地保留了文本与结构信息。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: DeepSeek-OCR的视觉token存在冗余，而现有VLM剪枝方法会损害文本保真度。
method: 依据解码中的两阶段阅读轨迹，提出RTPrune两阶段token剪枝，分阶段保留关键高范数视觉token。
result: 在加速OCR推理的同时更好地保留了文本与结构保真度。
conclusion: 说明结合模型解码行为设计的剪枝策略能兼顾压缩效率与输出保真。
---

## Abstract
DeepSeek-OCR leverages visual–text compression to reduce long-text processing costs and accelerate inference, yet visual tokens remain prone to redundant textual and structural information. Moreover, current token pruning methods for conventional vision–language models (VLMs) fail to preserve textual fidelity due to improper compression mechanisms. By analyzing the decoding process of DeepSeek-OCR, we find that a distinct two-stage reading trajectory: the model initially prioritizes the majority of high-norm tokens, then subsequently redistributes its attention to the remaining ones. Motivated by this insight, we propose *RTPrune*, a two-stage token pruning method tailored for DeepSeek-OCR. In the first stage, we prioritize high-norm visual tokens that capture salient textual and structural information. In the second stage, the remaining tokens are paired and merged based on optimal transport theory to achieve efficient feature aggregation. We further introduce a dynamic pruning ratio that adapts to token similarity and textual density for OCR tasks, enabling a better efficiency–accuracy trade-off. Extensive experiments demonstrate state-of-the-art performance, as evidenced by 99.47\% accuracy and 1.23× faster prefill on OmniDocBench, achieved with 84.25\% token retention when applied to DeepSeek-OCR-Large. Code is released.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
两阶段token剪枝在加速DeepSeek-OCR推理的同时保持文本保真度。

### 2. 核心内容
DeepSeek-OCR借助视觉文本压缩降低长文本处理成本，但视觉token仍含冗余，而传统VLM剪枝方法难以保持文本保真。作者分析解码过程发现模型呈现先关注高范数token再转移注意力的两阶段阅读轨迹，据此提出RTPrune两阶段token剪枝方法，分别针对两个阶段优先保留关键视觉token。实验表明该方法在加速OCR推理的同时更好地保留了文本与结构信息。

### 3. 对应检索需求
How can token compression accelerate large language model inference while preserving accuracy?

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=bniyv9QWYc](https://openreview.net/forum?id=bniyv9QWYc)
