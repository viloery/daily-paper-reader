---
title: "EvoComp: Learning Visual Token Compression for Multimodal Large Language Models via Semantic-Guided Evolutionary Labeling"
title_zh: EvoComp：基于语义引导进化标注的多模态大模型视觉token压缩学习
authors: "Song, Jiafei, Zhou, Fengwei, Qu, Jin, Li, Wenjin Jason, Wu, Tong, Xue, Gengjian, Zhao, Zhikang, Wei, Daomin, Lu, Yichao, Na, Bailin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Song_EvoComp_Learning_Visual_Token_Compression_for_Multimodal_Large_Language_Models_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 8.0
evidence: 面向多模态大模型的可学习视觉token压缩，保持任务精度
tldr: 多模态大模型在高分辨率或多图场景下视觉token数量庞大，推理效率受限。本文提出EvoComp视觉token压缩框架，采用轻量级纯编码器Transformer压缩器，结合视觉与文本上下文挑选最具信息量且非冗余的token，并用语义引导的进化标注方法解决压缩器监督信号难题。实验表明该方法在大幅减少token数量的同时保持任务精度，为多模态大模型的高效推理提供了可学习的压缩方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-evocomp-learning-visual-token-compression-for-multimodal-large-language-models-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 4, \"index\": 1, \"width\": 2390, \"height\": 1980}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-evocomp-learning-visual-token-compression-for-multimodal-large-language-models-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 7, \"index\": 2, \"width\": 1000, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-evocomp-learning-visual-token-compression-for-multimodal-large-language-models-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 1000, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-evocomp-learning-visual-token-compression-for-multimodal-large-language-models-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 1000, \"height\": 800}]"
motivation: 多模态大模型视觉token数量过多，高分辨率与多图场景推理效率低。
method: 用轻量编码器压缩器结合视觉文本上下文选token，并以语义引导进化标注提供监督。
result: 显著减少视觉token数量同时保持与基线相当的任务精度。
conclusion: 给出了一种可监督学习的视觉token压缩框架以提升多模态推理效率。
---

## Abstract
Recent Multimodal Large Language Models (MLLMs) have demonstrated strong performance on vision-language understanding tasks, yet their inference efficiency is often hampered by the large number of visual tokens, particularly in high-resolution or multi-image scenarios. To address this issue, we propose EvoComp, a visual token compression framework that significantly reduces token count while preserving task accuracy. EvoComp introduces a lightweight encoder-only transformer-based compressor that selects the most informative and non-redundant visual tokens by jointly considering visual and textual contexts. A core challenge lies in providing effective supervision for training the compressor. To this end, we design an evolutionary labeling strategy that searches for token subsets minimizing the MLLM's output loss, while enforcing semantic diversity through vocabulary-based token grouping. We further train the compressor using a tailored loss function combining the GHM loss to mitigate class and difficulty imbalance, and a cosine similarity regularization to encourage semantic separation between retained and discarded tokens. Extensive experiments across multiple vision-language benchmarks show that EvoComp outperforms existing methods based on attention or similarity heuristics. Notably, it retains 99.3% of the original accuracy under 3x token compression and delivers up to 1.6x speedup on mobile devices.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：多模态大模型（MLLM）在视觉语言理解上表现强，但高分辨率、多图或视频场景会引入大量视觉 token，导致显存和推理延迟显著增加，尤其在移动端/边缘设备上成为部署瓶颈。
- **核心问题**：视觉表示通常存在冗余，如何在不显著损失任务精度的前提下压缩视觉 token，并让 token 选择同时考虑**任务相关性、文本上下文和非冗余性**。
- **现有方法不足**：
  - 基于注意力分数的方法存在位置偏差，且可能与 FlashAttention 等高效算子不兼容；
  - 基于相似度的方法偏向去冗余，但可能保留“多样但不重要”的 token；
  - 文本条件方法仍多依赖注意力启发式，未直接以 MLLM 输出正确性为目标。
- **整体含义**：论文提出 EvoComp，用“可学习的轻量压缩器 + 输出损失驱动的进化标注”替代手工启发式，实现即插即用的视觉 token 压缩，兼顾精度、速度和跨模型部署灵活性。

## 2. 方法论：核心思想、关键技术与流程

### 2.1 整体架构

- 在 MLLM 的**视觉对齐模块与 LLM 之间**插入一个轻量级 compressor。
- 压缩器为**单层 encoder-only Transformer + 线性分类器**，采用双向注意力，并带 skip connection。
- 输入为对齐后的视觉 token 和文本 token 表示，输出每个视觉 token 的保留概率。
- 推理时按目标压缩率选择概率最高的 top-r 个视觉 token；剪枝可在 LLM 第 0 层前或中间层进行，论文重点评估 `l=0` 和 `l=2`。
- 该设计不修改视觉编码器、对齐模块和 LLM，支持 plug-and-play。

### 2.2 监督信号构造：语义引导进化标注

- 标准视觉语言数据缺少 token 级重要性标签，因此论文用**进化算法搜索二值 mask**，直接最小化 MLLM 在回答 token 上的任务损失。
- 对每个样本，视觉 token 为 \(V=\{v_i\}_{i=1}^n\)，文本 token 为 \(T=\{t_i\}_{i=1}^m\)，目标是找到 mask \(m\in\{0,1\}^n\)，使保留 token 后 MLLM 的输出损失最小。
- **语义分组策略**：
  - 使用 LLM 词表嵌入作为语义锚点；
  - 计算每个视觉 token 与词表嵌入的余弦相似度，将最近词表 token 相同的视觉 token 分到同一组；
  - 每个组内只允许保留一个 token，即每个子 mask 为 one-hot。
  - 作用：保证多样性、减少搜索空间，并避免对每个 token 独立决策。
- **进化搜索流程**：
  - 初始化种群大小 \(q=48\)，每个候选 mask 在各语义组内 one-hot；
  - 并行评估候选 mask 的 MLLM 损失；
  - 选择损失最低的 top-\(p=12\) 作为父代；
  - 迭代 \(L=10\) 轮，通过 crossover（概率 0.9）和 mutation（每个子 mask 概率 0.2，one-hot 位置左右移动一位）生成新候选；
  - 每轮评估新候选并与父代合并选择 top-p；
  - 最终返回损失最低的 mask 作为监督标签。

### 2.3 压缩器训练损失

- 由于保留 token 是少数且 token 难度差异大，论文使用 **GHM loss** 处理类别与难度不平衡：
  - 梯度范数 \(g_i=|p_i-y_i|\)；
  - 用梯度密度 \(GD(g_i)\) 动态重加权；
  - GHM-C 损失对容易负样本和极难样本降权。
- 引入**余弦相似度正则** \(L_{CS}\)：惩罚被保留 token 与被丢弃 token 表示之间的余弦相似度，促使压缩器区分语义相似但重要性不同的 token。
- 总损失：\(L=L_{GHM-C}+\alpha L_{CS}\)。
- 推理时压缩器单次前向完成选择，额外开销较小。

## 3. 实验设计

### 3.1 数据集与 benchmark

- 训练/标注数据：使用 **LLaVA-1.5 instruction-tuning mixture 的子集**；针对每个目标 MLLM 构造带标签数据训练对应压缩器。
- 评估使用六个视觉语言理解基准：
  - GQA
  - MMBench / MMBench-CN（MMB/MMB-CN）
  - POPE
  - VQAv2
  - VizWiz
- 评价指标：各 benchmark 准确率、平均相对保留率、推理延迟/加速比、TTFT 等。

### 3.2 目标模型与压缩设置

- 目标 MLLM：LLaVA-1.5-7B、LLaVA-1.5-13B、LLaVA-NeXT-7B、Qwen2.5-VL-7B。
- 压缩设置包括：
  - LLaVA-1.5-7B：576 → 192 / 128 / 64 tokens，即约 3×、4.5×、9× 压缩；
  - LLaVA-NeXT-7B：2880 → 160 tokens，约 18× 极端压缩；
  - LLaVA-1.5-7B 到 13B 的 token 选择迁移；
  - 压缩器从 LLaVA-1.5-7B 迁移到 Qwen2.5-VL-7B，使用自适应平均池化处理隐藏维度差异；
  - GPU 推理加速：A100-80G 上 LLaVA-NeXT-7B + POPE；
  - 移动端：智能手机 NPU 上 LLaVA-1.5-7B + GQA。

### 3.3 对比方法

- 注意力类：FastV、HiRED、GlobalCom 2。
- 相似度/冗余过滤类：PruMerge、VisionZip、DART。
- 文本条件类：SparseVLM、PyramidDrop、MustDrop。
- 另对比 DART 的 `l=0` 版本，以及 EvoComp 的 `l=0` 和 `l=2` 版本。

### 3.4 消融实验

- 标签质量：Random Labeling、DPC-KNN 聚类标签 vs. 进化语义分组标签。
- 文本上下文：EvoComp w/o text input。
- 损失函数：CE + CS、GHM only、Focal + CS、CE only vs. GHM + CS。
- 消融主要在 LLaVA-1.5-7B 的 MMB/MMB-CN 上进行，保留 128 和 64 token。

## 4. 资源与算力

- 论文正文**未明确报告训练压缩器所用 GPU 型号、数量、训练时长、总能耗或进化标注的总计算成本**；训练细节称在 Appendix A，但提取文本未包含。
- 明确提到的硬件：
  - NVIDIA **A100-80G** 用于 LLaVA-NeXT-7B 的 GPU 推理延迟基准；
  - 智能手机及专用 **NPU** 用于端侧延迟测试。
- 进化标注本身需要大量 MLLM 前向评估：种群 48、父代 12、迭代 10，且论文称可并行化，但未给出整体离线标注成本。

## 5. 实验数量与充分性

- 从正文看，实验大致包括：
  - 主精度实验 2 组：LLaVA-1.5-7B 多压缩率、LLaVA-NeXT-7B 极端压缩；
  - 迁移实验 2 组：7B→13B token 选择迁移、7B→Qwen2.5-VL 压缩器迁移；
  - 效率实验 2 组：A100 GPU 速度-性能曲线、手机 NPU 延迟表；
  - 消融实验 1 组，包含约 8 种配置 × 2 数据集 × 2 压缩率。
- **充分性**：整体较充分，覆盖多个 MLLM、六个基准、多个压缩率、GPU 与移动端硬件，并包含标签、文本输入和损失函数消融。
- **公平性**：对比基线较多，且区分了不同压缩位置；但仍有改进空间：
  - 部分基线结果可能来自原论文或不同实现，正文未完全说明统一复现细节；
  - EvoComp `l=0` 与其他方法中间层剪枝的设置并非完全同层比较，论文另列 DART `l=0` 作为对照；
  - 消融主要集中在 MMB/MMB-CN，未覆盖全部基准；
  - 未报告多次运行的方差、置信区间或统计显著性；
  - 未覆盖多图、视频、OCR 等论文动机中提及的更多场景。

## 6. 主要结论与发现

- EvoComp 在多个压缩率下平均性能优于注意力、相似度和文本条件启发式方法。
- LLaVA-1.5-7B 在 576→192 token（约 3× 压缩）下保留 **99.3%** 原始平均准确率；在 576→64 token（约 9× 压缩）下保留 **94.9%**。
- LLaVA-NeXT-7B 在 2880→160 token（约 18× 压缩）下仍保留 **92.1%** 基线准确率。
- `l=0` 的即插即用压缩可取得与 `l=2` 可比甚至部分设置更好的结果，说明压缩可完全在 LLM 外部完成。
- token 选择具有跨模型规模迁移性：LLaVA-1.5-7B 选出的 token 索引用于 13B 仍有效；压缩器迁移到 Qwen2.5-VL-7B 也保持竞争力。
- 效率方面：
  - A100 上 LLaVA-NeXT-7B + POPE：prefill 延迟由 175 ms 降至 43 ms，约 **4.1×** prefill 加速；总运行时间由 246 ms 降至 93 ms，约 **2.6×** 加速；
  - 手机端 LLaVA-1.5-7B + GQA：总延迟最高约 **2.0×** 加速，TTFT 明显降低。
- 消融表明：文本上下文、GHM 损失和余弦相似度正则均重要；进化语义分组标签优于随机标签和 DPC-KNN 标签。

## 7. 优点

- **监督信号直接面向输出损失**：用进化搜索构造 token 保留标签，避免仅依赖注意力或相似度代理指标。
- **语义分组兼顾多样性与搜索效率**：利用词表嵌入作为锚点，每组只选一个 token，既去冗余又缩小搜索空间。
- **压缩器轻量且即插即用**：不改动原 MLLM，可在 LLM 前或中间层剪枝，部署灵活。
- **损失设计有针对性**：GHM 处理正负样本和难度不平衡，余弦正则增强保留/丢弃 token 的表示分离。
- **跨模型迁移能力**：token 选择和压缩器均展示一定跨规模、跨模型泛化性。
- **实验覆盖较广**：多模型、多基准、多压缩率、GPU 与手机端均有评估，工程部署价值较强。

## 8. 不足与局限

- **离线标注成本高**：进化算法需对每个样本多次评估 MLLM 损失，虽然可并行，但大规模数据上的标注开销和耗时未量化。
- **依赖词表锚点分组假设**：视觉 token 与 LLM 词表嵌入的语义对齐程度会影响分组质量；不同模型词表差异可能影响迁移。
- **需针对目标 MLLM 构造标注数据**：虽然展示了迁移性，但默认仍需为每个目标模型训练压缩器，增加系统复杂度。
- **压缩器自身有额外延迟**：手机端压缩耗时约 121 ms，在总延迟中不可忽略；极端压缩下准确率仍有下降。
- **实验场景有限**：主要覆盖静态图像理解基准，未充分验证多图、视频、长上下文、OCR 等更复杂场景。
- **公平性与稳健性证据不足**：缺少训练算力、数据规模、重复实验方差和显著性检验；部分基线复现细节不明确。
- **应用限制**：高压缩率下的性能依赖任务和模型；端侧部署还受 NPU 编译、内存和算子兼容性影响。

（完）
