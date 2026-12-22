---
title: Distilling Sequential Computation in Transformer Language Models
title_zh: 蒸馏Transformer语言模型中的序列计算
authors: "Zixuan Lan, Jessica Yang, Yanhong Li, Karen Livescu, Jiawei Zhou"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=iqGrRkvjJU"
tags: ["query:token-accel"]
score: 9.0
evidence: 将token片段折叠为紧凑表示以压缩推理输入
tldr: 自回归Transformer逐token处理序列，上下文增长带来高昂推理开销，而相邻token片段往往高度可预测。本文提出蒸馏序列计算的方法，用轻量合并模块即时将一段输入token的静态嵌入折叠为单个替代嵌入，捕捉这些token的功能角色，使预训练模型无需改结构或重训练即可在压缩输入上运行。该工作为推理阶段的token压缩提供了即插即用的路径，在保持模型功能的同时降低序列计算成本。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 自回归语言模型逐token计算导致长上下文推理昂贵，但相邻token片段常可压缩。
method: 引入轻量合并模块，将一段token折叠为单个替代嵌入，无需改架构或重训练即可压缩输入。
result: 预训练模型可直接在压缩输入上推理，降低了序列计算成本并保持功能表现。
conclusion: 为推理期token压缩提供了无需重训练即可落地的通用方法。
---

## Abstract
Transformer language models process sequences token by token in an autoregressive manner, making growing contexts increasingly expensive. Yet many adjacent token spans are highly predictable or frequently occur as stable units, suggesting that their representations may be compressible. We introduce a method for distilling sequential computation by replacing spans of input tokens with collapsed representations, computed on the fly by a lightweight merge module. This module generates a single surrogate embedding from a sequence of static token embeddings that captures the functional role of the multiple tokens, allowing pretrained models to operate on compressed inputs without architectural changes or re-training. We apply this approach during inference to compress both prompts and intermediate decoding steps, using a rollback mechanism to substitute stored multi-token KV cache entries with their single-step surrogates. Experiments across diverse models show that the merge module can be used to reduce effective sequence length by up to 40\% with minimal accuracy degradation across language-modeling evaluations and downstream tasks, including question answering, summarization, commonsense reasoning, and long-form mathematical reasoning. Additional lightweight adaptation of the merge module further improves the accuracy-compression trade-off in selected settings. These results demonstrate that sequential token computation in Transformers can be effectively approximated through condensed surrogate representations that preserve the original behavior without model updating.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
将token片段折叠为紧凑表示以压缩推理输入。

### 2. 核心内容
自回归Transformer逐token处理序列，上下文增长带来高昂推理开销，而相邻token片段往往高度可预测。本文提出蒸馏序列计算的方法，用轻量合并模块即时将一段输入token的静态嵌入折叠为单个替代嵌入，捕捉这些token的功能角色，使预训练模型无需改结构或重训练即可在压缩输入上运行。该工作为推理阶段的token压缩提供了即插即用的路径，在保持模型功能的同时降低序列计算成本。

### 3. 对应检索需求
How can token compression accelerate large language model inference while preserving accuracy?

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=iqGrRkvjJU](https://openreview.net/forum?id=iqGrRkvjJU)
