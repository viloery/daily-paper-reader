---
title: "Token Filtering: Online Attention Pruning via KV Similarity for Efficient LLM Inference"
title_zh: 令牌过滤：基于KV相似性的在线注意力剪枝实现高效大模型推理
authors: "JUNGMIN LEE, Gwangeun Byeon, Yulhwa Kim, Seokin Hong"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=RzG4Ya6AGY"
tags: ["query:token-accel"]
score: 9.0
evidence: 在线剪枝跳过冗余令牌注意力计算并缩减KV缓存以加速大模型推理
tldr: 现有大模型推理剪枝方法多依赖离线校准数据，面对分布偏移时性能不稳定。本文提出Token Filtering，一种无需校准与微调的轻量在线剪枝方法，依据键值联合相似性识别冗余令牌并跳过其注意力计算，从而同时降低计算量与KV缓存占用。实验表明该方法在满足加速需求的同时较好保持上下文信息与生成精度，为部署阶段的动态高效推理提供了即插即用的方案。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 现有剪枝依赖离线校准数据，对推理输入的分布偏移敏感。
method: 提出无校准的在线令牌过滤，依据KV联合相似性跳过冗余令牌的注意力计算。
result: 同时降低注意力计算量与KV缓存规模，并在加速下保持精度。
conclusion: 提供无需微调、可直接部署的动态推理加速方案。
---

## Abstract
Pruning has emerged as a promising direction for accelerating large language model (LLM) inference. However, many existing methods rely on offline calibration data, making them sensitive to distribution shifts between calibration data and inference inputs. In this paper, we introduce Token Filtering, a lightweight online pruning method that selectively skips attention computation for redundant tokens during inference, without requiring any calibration data or fine-tuning. Token Filtering identifies redundant tokens based on joint key–value (KV) similarity and bypasses their attention computation. This approach reduces both compute and KV cache size while preserving essential contextual information. To preserve accuracy while meeting the target pruning ratio, we restrict pruning to later layers, which are typically less sensitive to pruning, with a layer-wise threshold that adaptively tracks the target pruning ratio. Extensive experiments on LLaMA3.1-8B, LLaMA3.1-8B-Instruct, and Qwen3-8B demonstrate that Token Filtering consistently achieves better accuracy–efficiency trade-offs than prior methods. In long-context generation, Token Filtering achieves up to 1.5X higher accuracy than the best-performing pruning baseline while reducing latency by up to 44% compared to the dense baseline.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
在线剪枝跳过冗余令牌注意力计算并缩减KV缓存以加速大模型推理。

### 2. 核心内容
现有大模型推理剪枝方法多依赖离线校准数据，面对分布偏移时性能不稳定。本文提出Token Filtering，一种无需校准与微调的轻量在线剪枝方法，依据键值联合相似性识别冗余令牌并跳过其注意力计算，从而同时降低计算量与KV缓存占用。实验表明该方法在满足加速需求的同时较好保持上下文信息与生成精度，为部署阶段的动态高效推理提供了即插即用的方案。

### 3. 对应检索需求
token compression methods for efficient language model inference。

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=RzG4Ya6AGY](https://openreview.net/forum?id=RzG4Ya6AGY)
