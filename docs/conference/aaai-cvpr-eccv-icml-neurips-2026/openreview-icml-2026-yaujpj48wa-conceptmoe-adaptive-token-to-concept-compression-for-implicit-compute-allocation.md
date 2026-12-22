---
title: "ConceptMoE: Adaptive Token-to-Concept Compression for Implicit Compute Allocation"
title_zh: ConceptMoE：面向隐式计算分配的自适应词元到概念压缩
authors: "Zihao Huang, Jundong Zhou, Xingwei Qu, Qiyang Min, Ge Zhang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/1c350d87d460911430f55c974838111ee5a541fc.pdf"
tags: ["query:token-accel"]
score: 9.0
evidence: 面向大模型推理的自适应词元到概念压缩以降低注意力计算
tldr: 大语言模型对所有词元分配相同计算，忽略简单序列与复杂推理的差异。本文提出ConceptMoE，通过可学习分块按目标压缩率将语义相近词元合并为概念，并用MoE结构重新分配节省的算力以隔离架构收益。实验显示其在语言预训练、长上下文和多模态任务上均优于标准MoE，压缩率为2时可显著降低注意力开销，为高效推理提供新思路。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有大模型对所有词元均匀分配算力，简单序列与复杂推理需求被同等对待，造成计算浪费。
method: 提出ConceptMoE，按目标压缩率用可学习分块把语义相近词元合并为概念，并结合MoE重新分配节省的算力。
result: 在语言预训练提升0.9分、长上下文提升2.3分、多模态提升0.6分，压缩率为2时注意力开销明显下降。
conclusion: 表明面向概念的词元压缩能在保持甚至提升性能的同时降低推理计算，为高效大模型架构提供可行路径。
---

## Abstract
Large language models allocate uniform computation across all tokens, ignoring that some sequences are trivially predictable while others require deep reasoning. We introduce ConceptMoE, which dynamically merges semantically similar tokens into concepts through learnable chunking at target compression ratio $R$. The MoE architecture enables controlled evaluation: reallocating saved computation to match baseline FLOPs and parameters isolates genuine architectural benefits. ConceptMoE consistently outperforms standard MoE, achieving +0.9 points on language pretraining, +2.3 on long context, and +0.6 on multimodal tasks. Continual training conversion with layer looping gains +5.5 points. Beyond performance, at $R=2$, ConceptMoE reduces attention computation by $R^2\times$ and KV cache by $R\times$, delivering prefill speedups up to 175\% and decoding speedups up to 117\%. The minimal architectural changes enable straightforward integration, demonstrating that adaptive concept-level processing fundamentally improves LLM effectiveness and efficiency.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向大模型推理的自适应词元到概念压缩以降低注意力计算。

### 2. 核心内容
大语言模型对所有词元分配相同计算，忽略简单序列与复杂推理的差异。本文提出ConceptMoE，通过可学习分块按目标压缩率将语义相近词元合并为概念，并用MoE结构重新分配节省的算力以隔离架构收益。实验显示其在语言预训练、长上下文和多模态任务上均优于标准MoE，压缩率为2时可显著降低注意力开销，为高效推理提供新思路。

### 3. 对应检索需求
token compression methods for efficient language model inference。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=yaUJPj48wa](https://openreview.net/forum?id=yaUJPj48wa)
