---
title: "PermaVid: Consistent Video Generation Across Edits via Disentangled Context Memory"
title_zh: PermaVid：基于解耦上下文记忆的跨编辑一致视频生成
authors: "Shuai Yang, Bingjie Gao, Ziwei Liu, Jiaqi Wang, Dahua Lin, Tong Wu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=Ex3Eiix1Bn"
tags: ["query:token-accel"]
score: 5.0
evidence: 通过解耦上下文记忆实现编辑下一致的视频生成
tldr: 在视频生成中引入编辑操作后，如何保持跨时间与视角的长期一致性是难点，因为已有记忆容易过期或失效。PermaVid构建多模态上下文记忆，将空间上下文解耦为语义外观与几何结构两个记忆库，并设计编辑感知的记忆更新与检索策略，使记忆演化与后续观测保持对齐。该框架在编辑场景下能维持生成视频的连贯性与持久性，为可控视频生成提供了新的记忆机制设计思路。
source: NeurIPS-2026-Accepted
selection_source: conference_retrieval
motivation: 视频编辑后已有记忆易过期失效，难以在时间与视角上保持长期一致性。
method: 提出PermaVid，用解耦外观与几何的多模态上下文记忆配合编辑感知的更新与检索策略。
result: 在编辑场景下生成视频能够保持跨时间与视角的连贯一致，缓解记忆失效问题。
conclusion: 该工作表明解耦且编辑感知的记忆机制可有效提升可控视频生成的持久一致性。
---

## Abstract
Consistent video generation under editing operations requires persistence: when edits modify scene appearance or layout, subsequent generations should remain coherent across time and viewpoints. However, existing memory designs struggle to maintain long-term consistency after such modifications, as stored contexts may become outdated or invalid. To address this, we propose PermaVid, a novel framework built upon a multi-modal context memory that disentangles spatial context into semantic appearance and geometric structure, together with an edit-aware memory update and retrieval strategy that keeps memory evolution aligned with subsequent observations. Specifically, we develop two complementary memory banks: an RGB context memory that captures appearance-aware observations while implicitly encoding geometry, and a depth context memory that preserves geometry-only structure disentangled from semantics. Building on this design, we introduce a memory-guided video generation model that performs multi-modal feature fusion under reference conditions drawn from mixed-modality memory contexts. Experiments demonstrate that our method maintains strong long-term semantic and structural consistency after edits, significantly outperforming state-of-the-art methods.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过解耦上下文记忆实现编辑下一致的视频生成。

### 2. 核心内容
在视频生成中引入编辑操作后，如何保持跨时间与视角的长期一致性是难点，因为已有记忆容易过期或失效。PermaVid构建多模态上下文记忆，将空间上下文解耦为语义外观与几何结构两个记忆库，并设计编辑感知的记忆更新与检索策略，使记忆演化与后续观测保持对齐。该框架在编辑场景下能维持生成视频的连贯性与持久性，为可控视频生成提供了新的记忆机制设计思路。

### 3. 对应检索需求
research papers on video generation models and methods。

### 4. 来源与原文
- Source：NeurIPS-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=Ex3Eiix1Bn](https://openreview.net/forum?id=Ex3Eiix1Bn)
