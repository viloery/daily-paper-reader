---
title: "Progressive Cramming: Reliable Token Compression and What It Reveals"
title_zh: 渐进式压缩：可靠的词元压缩及其启示
authors: "Dmitrii Tarasov, Timofei Lashukov, Elizaveta Goncharova, Andrey Kuznetsov"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/af96bc9f3dd7f7d07b126a0c46b82812c7156fad.pdf"
tags: ["query:token-accel"]
score: 7.0
evidence: 分析词元压缩的可靠性及其引起的大模型精度损失
tldr: 词元压缩方法通常采用固定预算和近乎完美的重建阈值，难以判断残余误差来自优化不足还是本质极限。本文提出渐进式压缩，逐词元增长目标前缀，直到在给定优化预算内无法重建为止。分析显示压缩轨迹位于嵌入空间的低维结构，而将压缩嵌入前置会造成多项选择准确率稳定下降并在生成式评测中近乎崩溃。该工作揭示了词元压缩可靠性的边界。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 固定词元预算与高重建阈值使残余压缩误差的成因难以区分是优化失败还是本质极限。
method: 提出渐进式压缩，逐词元增长目标前缀并在固定优化预算下停止，结合注意力敲除干预分析。
result: 压缩轨迹呈现低维结构，前置压缩嵌入会稳定降低多项选择准确率并在生成式评测中几乎崩溃。
conclusion: 揭示了词元压缩的能力边界与可靠性限制，为高效压缩方法的评估提供更严格视角。
---

## Abstract
Token cramming compresses sequences into learned embeddings with near-perfect reconstruction, but fixed token budgets and 99\% accuracy thresholds leave it unclear whether residual errors reflect optimization failures or fundamental limits. We introduce progressive cramming, which grows the target prefix token-by-token, stopping only when reconstruction is no longer achievable within a fixed optimization budget. Progressive trajectories occupy low-dimensional structure in embedding space. Prepending a crammed embedding causes a moderate but consistent accuracy drop on multiple-choice benchmarks even with the original prefix in context, and collapses capability almost entirely under generative evaluation. Causal attention-knockout interventions trace this degradation to the embedding's interactions in the model's early layers. These results position progressive cramming as a tool for studying compression limits and show that perfect reconstruction - achievable through brittle steering rather than transferable semantics - is insufficient for meaningful compression.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
分析词元压缩的可靠性及其引起的大模型精度损失。

### 2. 核心内容
词元压缩方法通常采用固定预算和近乎完美的重建阈值，难以判断残余误差来自优化不足还是本质极限。本文提出渐进式压缩，逐词元增长目标前缀，直到在给定优化预算内无法重建为止。分析显示压缩轨迹位于嵌入空间的低维结构，而将压缩嵌入前置会造成多项选择准确率稳定下降并在生成式评测中近乎崩溃。该工作揭示了词元压缩可靠性的边界。

### 3. 对应检索需求
How can token compression accelerate large language model inference while preserving accuracy?

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=55jIiEADcf](https://openreview.net/forum?id=55jIiEADcf)
