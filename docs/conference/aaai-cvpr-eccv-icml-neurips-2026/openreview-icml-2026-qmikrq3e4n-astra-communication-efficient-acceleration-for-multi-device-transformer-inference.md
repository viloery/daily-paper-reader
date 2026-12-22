---
title: "ASTRA: Communication-Efficient Acceleration for Multi-Device Transformer Inference"
title_zh: ASTRA：面向多设备Transformer推理的通信高效加速框架
authors: "Xiao Liu, Lijun Zhang, Deepak Ganesan, Hui Guan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/b7359baeb983211c9ec6a80833dc5be13ffa3509.pdf"
tags: ["query:token-accel"]
score: 7.0
evidence: 以低比特量化压缩传输的token嵌入，加速Transformer推理并保持精度
tldr: 多设备并行推理可降低Transformer延迟，但现有方法对设备间带宽要求过高，难以在带宽受限环境中部署。ASTRA将序列并行与混合精度注意力结合，把非本地token嵌入以低比特向量量化码传输，并引入噪声增强量化与分布式类令牌来缓解激进压缩带来的精度损失。在ViT与GPT2等视觉和语言模型上，该方法相对单设备推理取得最高2.64倍加速，相对已有方法最高15.25倍。其贡献在于为带宽受限场景提供了兼顾通信效率与精度的通用推理加速方案。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 多设备并行推理虽能降低延迟，但现有方法依赖高设备间带宽，在带宽受限环境中难以实用。
method: 提出ASTRA框架，将序列并行与混合精度注意力结合，非本地token嵌入以低比特向量量化码传输，并用噪声增强量化与分布式类令牌保持精度。
result: 在ViT与GPT2等模型上实现相对单设备最高2.64倍、相对已有方法最高15.25倍加速。
conclusion: 为带宽受限场景下的多设备Transformer推理提供了通信高效且保精度的加速方案。
---

## Abstract
Multi-device inference can reduce Transformer latency by parallelizing computation. However, existing methods require high inter-device bandwidth, making them impractical for bandwidth-constrained environments. We present ASTRA, a communication-efficient framework that integrates sequence parallelism with mixed-precision attention, where non-local token embeddings are transmitted as low-bit vector-quantized codes while local attention remains full precision. To preserve accuracy under aggressive compression, ASTRA introduces Noise-Augmented Quantization and Distributed Class Tokens. Across vision and language models (e.g., ViT and GPT2), ASTRA achieves up to 2.64$\times$ speedup over single-device inference and up to 15.25$\times$ over prior multi-device baselines while operating at bandwidths as low as 10 Mbps. ASTRA remains robust on large models (e.g., Llama-3-8B) even under non-ideal network conditions such as packet loss and dynamic networks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
以低比特量化压缩传输的token嵌入，加速Transformer推理并保持精度。

### 2. 核心内容
多设备并行推理可降低Transformer延迟，但现有方法对设备间带宽要求过高，难以在带宽受限环境中部署。ASTRA将序列并行与混合精度注意力结合，把非本地token嵌入以低比特向量量化码传输，并引入噪声增强量化与分布式类令牌来缓解激进压缩带来的精度损失。在ViT与GPT2等视觉和语言模型上，该方法相对单设备推理取得最高2.64倍加速，相对已有方法最高15.25倍。其贡献在于为带宽受限场景提供了兼顾通信效率与精度的通用推理加速方案。

### 3. 对应检索需求
token compression methods for efficient language model inference。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=QmiKRq3e4N](https://openreview.net/forum?id=QmiKRq3e4N)
