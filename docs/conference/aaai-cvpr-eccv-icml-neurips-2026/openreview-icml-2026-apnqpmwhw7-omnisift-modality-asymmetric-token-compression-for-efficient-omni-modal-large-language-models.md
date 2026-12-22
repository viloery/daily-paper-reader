---
title: "OmniSIFT: Modality-Asymmetric Token Compression for Efficient Omni-modal Large Language Models"
title_zh: OmniSIFT：面向高效全模态大模型的模态非对称Token压缩
authors: "Yue Ding, Yiyan Ji, Jungang Li, Xuyang Liu, Xinlong Chen, Junfei Wu, Bozhou Li, Bohan Zeng, Yang Shi, Yushuo Guan, Yuanxing Zhang, Jiaheng Liu, Qiang Liu, Pengfei Wan, Liang Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/d12c57065c9739cdfe946c0a37d209c46938ac2c.pdf"
tags: ["query:token-accel"]
score: 9.0
evidence: 面向全模态大模型的多模态token压缩框架，削减长token序列开销
tldr: 全模态大模型在音视频理解中依赖超长多模态token序列，带来沉重计算开销，而针对该场景的token压缩方法仍很有限。OmniSIFT提出模态非对称的两阶段压缩框架：先用时空视频剪枝去除帧内结构与帧间重叠冗余，再进行视觉引导的音频token选择。实验表明该框架在大幅削减token数量的同时保持了多模态理解性能，为高效全模态推理提供了细粒度压缩范式。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 全模态大模型依赖超长音视频token序列导致计算开销巨大，而专用token压缩方法稀缺。
method: 提出OmniSIFT两阶段压缩框架，包含时空视频剪枝模块与视觉引导的音频token选择模块。
result: 实验显示该方法在显著减少多模态token数量的同时较好保持了音视频理解准确率。
conclusion: 该工作填补了全模态token压缩的空白，为高效多模态推理提供了可复用的细粒度压缩方案。
---

## Abstract
Omni-modal Large Language Models (Omni-LLMs) have demonstrated strong capabilities in audio-video understanding tasks. However, their reliance on long multimodal token sequences leads to substantial computational overhead. Despite this challenge, token compression methods designed for Omni-LLMs remain limited. To bridge this gap, we propose OmniSIFT (Omni-modal Spatio-temporal Informed Fine-grained Token compression), a modality-asymmetric token compression framework tailored for Omni-LLMs. Specifically, OmniSIFT adopts a two-stage compression strategy: (i) a spatio-temporal video pruning module that removes video redundancy arising from both intra-frame structure and inter-frame overlap, and (ii) a vision-guided audio selection module that filters audio tokens. The entire framework is optimized end-to-end via a differentiable straight-through estimator. Extensive experiments on five representative benchmarks verify the efficacy and robustness of OmniSIFT. Notably, for Qwen2.5-Omni-7B, OmniSIFT adds 4.85M parameters while still achieving lower latency than training-free baselines such as OmniZip. With only 25% of the original token context, OmniSIFT consistently outperforms all compression baselines and even surpasses the full-token model on several tasks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向全模态大模型的多模态token压缩框架，削减长token序列开销。

### 2. 核心内容
全模态大模型在音视频理解中依赖超长多模态token序列，带来沉重计算开销，而针对该场景的token压缩方法仍很有限。OmniSIFT提出模态非对称的两阶段压缩框架：先用时空视频剪枝去除帧内结构与帧间重叠冗余，再进行视觉引导的音频token选择。实验表明该框架在大幅削减token数量的同时保持了多模态理解性能，为高效全模态推理提供了细粒度压缩范式。

### 3. 对应检索需求
token compression methods for efficient language model inference。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=aPnQpmwHW7](https://openreview.net/forum?id=aPnQpmwHW7)
