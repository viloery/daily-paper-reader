---
title: Dynamic Thinking-Token Selection for Efficient Reasoning in Large Reasoning Models
title_zh: 动态思考Token选择：面向大型推理模型的高效推理
authors: "Zhenyuan Guo, Tong Chen, Wenlong Meng, Chen GONG, Xin Yu, Chengkun Wei, Wenzhi CHEN"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/78ae44e3ffb47d8c060d478ec82ad66c050d0c18.pdf"
tags: ["query:token-accel"]
score: 8.0
evidence: 仅保留决策关键推理token的KV缓存状态，降低推理开销
tldr: 大型推理模型生成冗长推理链会带来显著显存与计算开销，成为效率瓶颈。本文利用注意力图分析推理轨迹的影响，发现只有少数决策关键token真正引导最终答案，其余贡献甚微。基于此提出DynTS，识别这些关键token并仅保留其对应的KV缓存状态。实验显示该方法在大幅削减推理开销的同时基本保持答案质量，为高效推理与KV缓存压缩提供了新思路。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 大型推理模型的长推理链带来沉重显存与计算负担，亟需在推理阶段削减冗余计算。
method: 借助注意力图定位决策关键token，提出DynTS仅保留这些token对应的KV缓存状态进行高效推理。
result: 实验表明该方法能显著降低推理内存与计算开销，同时基本维持原有推理准确率。
conclusion: 结果说明推理轨迹中大部分token可被安全丢弃，为推理模型的高效化提供了可推广的缓存压缩策略。
---

## Abstract
Large Reasoning Models (LRMs) excel at solving complex problems by explicitly generating a reasoning trace before deriving the final answer. 
However, these extended generations incur substantial memory footprint and computational overhead, bottlenecking LRMs' efficiency. 
This work uses attention maps to analyze the influence of reasoning traces and uncover an interesting phenomenon: *only some decision-critical tokens in a reasoning trace steer the model toward the final answer, while the remaining tokens contribute negligibly.* 
Building on this observation, we propose **Dyn**amic **T**hinking-Token **S**election (**DynTS**). 
This method identifies decision-critical tokens and retains only their associated Key-Value (KV) cache states during inference, evicting the remaining redundant entries to optimize efficiency. 
Across six benchmarks, **DynTS** surpasses the state-of-the-art KV cache compression methods, improving Pass@1 by $2.6\\%$ under the same budget.
Compared to vanilla Transformers, it reduces inference latency by $1.84–2.62\times$ and peak KV-cache memory footprint by $3.32–5.73\times$ without compromising LRMs' reasoning performance.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
仅保留决策关键推理token的KV缓存状态，降低推理开销。

### 2. 核心内容
大型推理模型生成冗长推理链会带来显著显存与计算开销，成为效率瓶颈。本文利用注意力图分析推理轨迹的影响，发现只有少数决策关键token真正引导最终答案，其余贡献甚微。基于此提出DynTS，识别这些关键token并仅保留其对应的KV缓存状态。实验显示该方法在大幅削减推理开销的同时基本保持答案质量，为高效推理与KV缓存压缩提供了新思路。

### 3. 对应检索需求
Efficient inference methods that reduce token or key value cache overhead in transformer models.

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=sjK6Ii8TWs](https://openreview.net/forum?id=sjK6Ii8TWs)
