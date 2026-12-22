---
title: "XSpecMesh: Quality-Preserving Auto-Regressive Mesh Generation Acceleration via Multi-Head Speculative Decoding"
title_zh: XSpecMesh：基于多头投机解码的质量保持自回归网格生成加速
authors: "Dian Chen, Yansong Qu, Xinyang Li, Ming Li, Shengchuan Zhang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/78d64e6281ae2ad88f0503d12e26340b27be39d9.pdf"
tags: ["query:token-accel"]
score: 5.0
evidence: 通过投机解码并行预测多个令牌，在保持质量下加速自回归生成
tldr: 自回归网格生成需要数千至上万次下一令牌预测，推理延迟极高。本文提出XSpecMesh，采用轻量多头投机解码在单次前向中并行预测多个令牌，并由主干模型逐令牌验证、对不达标令牌重采样，同时引入蒸馏策略。实验显示该方法在保持生成质量的前提下显著加速推理，为自回归生成模型的保真加速提供了可迁移的范式。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 自回归网格生成需上千次下一令牌预测，推理延迟极高。
method: 采用多头投机解码单次前向并行预测多个令牌，并由主干模型验证重采样，结合蒸馏策略。
result: 在保持网格生成质量的同时显著降低推理延迟。
conclusion: 提供了可迁移到其他自回归生成任务的质量保持加速方案。
---

## Abstract
Current auto-regressive models can generate high-quality, topologically precise meshes; however, they necessitate thousands—or even tens of thousands—of next-token predictions during inference, resulting in substantial latency. We introduce XSpecMesh, a quality-preserving acceleration method for auto-regressive mesh generation models. XSpecMesh employs a lightweight, multi-head speculative decoding scheme to predict multiple tokens in parallel within a single forward pass, thereby accelerating inference. We further propose a verification and resampling strategy: the backbone model verifies each predicted token and resamples any tokens that do not meet the quality criteria. In addition, we propose a distillation strategy that trains the lightweight decoding heads by distilling from the backbone model, encouraging their prediction distributions to align and improving the success rate of speculative predictions. Extensive experiments demonstrate that our method achieves a $1.7\times$ speedup without sacrificing generation quality. Our code will be released.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过投机解码并行预测多个令牌，在保持质量下加速自回归生成。

### 2. 核心内容
自回归网格生成需要数千至上万次下一令牌预测，推理延迟极高。本文提出XSpecMesh，采用轻量多头投机解码在单次前向中并行预测多个令牌，并由主干模型逐令牌验证、对不达标令牌重采样，同时引入蒸馏策略。实验显示该方法在保持生成质量的前提下显著加速推理，为自回归生成模型的保真加速提供了可迁移的范式。

### 3. 对应检索需求
token compression methods for efficient language model inference。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=2eKOeHaNZG](https://openreview.net/forum?id=2eKOeHaNZG)
