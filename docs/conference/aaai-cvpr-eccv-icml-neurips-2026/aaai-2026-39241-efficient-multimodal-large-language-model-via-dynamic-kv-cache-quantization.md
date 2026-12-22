---
title: Efficient Multimodal Large Language Model via Dynamic KV Cache Quantization
title_zh: 基于动态KV缓存量化的高效多模态大语言模型
authors: "Jiahao Fan, Chien-Ming Chen"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39241/43202"
tags: ["query:token-accel"]
score: 8.0
evidence: 通过KV缓存量化降低多模态大模型推理的显存与计算开销
tldr: 多模态大语言模型在推理时KV缓存占用大量显存与算力，难以在资源受限设备上实时部署。本文提出动态KV缓存量化策略，对键采用逐通道量化、对值采用逐令牌量化以匹配各自统计分布，并引入自适应令牌机制进一步压缩开销。实验表明该方法在显著降低KV缓存显存与计算量的同时保持多模态任务精度，为高效多模态推理提供了实用压缩方案。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态大模型推理时KV缓存显存与计算开销大，难以在受限设备实时部署。
method: 提出动态KV缓存量化，对键逐通道量化、对值逐令牌量化，并配合自适应令牌策略。
result: 在显著降低KV缓存显存与计算量的同时保持多模态任务精度。
conclusion: 为资源受限场景下的多模态大模型高效推理提供压缩方案。
---

## Abstract
Multimodal large language models (LMMs) have demonstrated remarkable capabilities across diverse vision-language tasks, including image captioning, visual question answering, and text-image retrieval. However, their computational complexity and memory footprint, particularly in the key-value (KV) cache during inference, pose significant challenges for real-time deployment, especially on resource-constrained devices. In this paper, we propose Dynamic KV Cache Quantization, a novel quantization strategy tailored for multimodal LMMs. Our approach applies per-channel quantization to (K) and per-token quantization to (V), leveraging their respective statistical distributions to optimize precision allocation. Additionally, we introduce an adaptive token and channel recording mechanism that dynamically adjusts quantization parameters based on real-time distribution tracking, effectively mitigating the impact of outliers. To further enhance compression efficiency, we implement fine-grained grouping, which partitions KV tensors into localized subgroups, enabling more adaptive quantization. Experimental results on LLaVA-1.5 (7B/13B) and Qwen-VL across multiple multimodal benchmarks demonstrate that our method significantly outperforms existing KV-cache quantization approaches, achieving a superior trade-off between memory efficiency and model accuracy.

---

## 论文详细总结（自动生成）

### 1. 核心问题与整体含义

- 论文研究**多模态大语言模型（LMM/LVLM）推理阶段的 KV Cache 显存与计算瓶颈**。多模态输入同时包含视觉 token 与文本 token，序列更长，KV Cache 随序列长度和 batch 线性增长，成为实时部署、边缘设备和显存受限 GPU 上的关键瓶颈。
- 与纯文本 LLM 不同，多模态模型的 KV 表示来自高度异质的视觉与文本特征，**方差更大、离群值更明显**；现有 KV Cache 量化方法多假设分布较平滑，采用固定精度、混合精度或离群重分配等策略，在视觉语言任务中容易产生较大量化误差，影响空间与语义推理。
- 论文目标是提出一种**面向多模态模型的动态 KV Cache 量化框架**，在激进压缩（尤其是 4-bit）下尽量保持多模态推理精度，并改善显存效率与吞吐。

### 2. 方法论：核心思想与关键技术

- **核心思想**：根据 K、V 张量的不同统计分布采用非对称量化策略，并通过在线统计跟踪和细粒度分组自适应处理离群值。
- **组件一：Dynamic KV Cache Quantization**
  - 对 **K 采用 per-channel 量化**：每个通道独立计算缩放因子和零点，保留通道间差异与结构信息。
  - 对 **V 采用 per-token 量化**：每个 token 独立计算缩放因子和零点，适应上下文嵌入的局部变化。
  - 基本非对称均匀量化形式为：  
    `Q(X)=floor((X-z)/s)`，反量化 `X'=Q(X)·s+z`，其中 `s=(max-min)/(2^B-1)`，`z=min`。K 按通道计算 `s_Kc,z_Kc`，V 按 token 计算 `s_Vt,z_Vt`。
- **组件二：Token/Channel Recorders 与 Scaling**
  - 使用 EMA 在线跟踪 K、V 的均值和方差：`μ(t)=λμ(t-1)+(1-λ)E[X(t)]`，`σ(t)=λσ(t-1)+(1-λ)sqrt(E[(X(t)-μ(t))^2])`。
  - 计算缩放向量 `S=1/(σ+ε)`，对 K、V 做中心化和缩放：`X'=(X-μ)⊙S`，以降低离群值对量化范围的影响。
  - 引入 auto-relaxation：`K''=K'×α+β`，其中 `α,β` 被称为可学习缩放参数，用于平衡压缩效率与信息保留；V 也有类似缩放处理。
- **组件三：Fine-Grained Grouping**
  - 将 KV 张量划分为局部子组，分别量化，避免全局离群值主导量化范围。
  - 两种分组：per-channel grouping 沿序列维度聚合连续序列；per-token grouping 沿模型维度聚合每个 token 的特征通道。
  - 通过离群比例 `O_d = 超过 τσ_d 的元素数 / N` 估计各维度离群程度，并按 `G_d=floor(G_total·O_d/ΣO_c)` 分配分组数；离群多的维度获得更细粒度，平滑维度更激进压缩。
  - 每个子组有独立缩放因子和零点。内存复杂度由 `O(L×d×bfp)` 降为 `O(L×d×B+G×bfp)`。
- **算法流程**：在推理时每个 Transformer 层生成 K/V 投影后，应用上述记录、缩放、分组和量化；论文强调不额外微调模型权重。

### 3. 实验设计

- **模型**：LLaVA-1.5-7B、LLaVA-1.5-13B、Qwen-VL；讨论中还提及 LLaVA-NeXT-13B 的补充验证。
- **基准数据集**：VQAv2、ScienceQA、TextVQA、GQA、POPE。主表覆盖这些多模态视觉问答、科学推理、文本图像阅读、组合推理和幻觉鲁棒性任务。
- **对比方法**：Uniform、SKVQ、KIVI、KVQuant、MiKV、ZIPVL，以及 Baseline。主实验主要报告 **4-bit KV 量化**下的准确率。
- **消融实验**：
  - 组件贡献：Full、去除 fine-grained grouping、去除 recorders and scaling。
  - 分组大小：`g=128,64,32,16`。
  - K/V 量化粒度：per-channel 与 per-token 的 K/V 对比。
- **补充讨论性实验**：提及 3-bit、2048-token 序列、V100/T4 吞吐、LLaVA-NeXT-13B、Jetson Nano/Pixel 6 Pro 等，但正文未给出完整表格和测量协议。

### 4. 资源与算力

- 主实验环境：Ubuntu 20.04.3 LTS、64 核 CPU、64GB RAM、**单张 NVIDIA A100 80GB GPU**；软件为 PyTorch 2.0.1、CUDA 12.0。
- 额外验证：**NVIDIA V100 32GB**，用于确认单卡可运行 LLaVA 7B/13B 的优化 KV Cache 量化。
- 讨论中提及 T4、Jetson Nano、Pixel 6 Pro 等部署场景，但未给出详细算力配置与完整实验数据。
- 论文未报告训练时长或总 GPU 小时；其方法为推理时量化，且声称不额外微调，因此主要算力消耗是推理评测。

### 5. 实验数量与充分性

- 正文共有约 **3 组主实验表 + 3 组消融表**：主实验覆盖 3 个模型配置、5/3 个基准、最多 6 个对比方法；消融覆盖组件、组大小和 K/V 粒度。
- **充分性中等偏上**：模型与基准较多样，对比了近期 KV Cache 量化方法，消融覆盖了主要组件和关键超参数，且保持硬件/软件环境一致、不额外微调。
- **严格性不足**：
  - 主表仅系统展示 4-bit，未给出 2/3/8-bit 的完整表格；讨论中的 3-bit 等结果缺少细节。
  - 未报告重复实验、误差棒、置信区间或显著性检验。
  - 效率、吞吐、显存数据多为讨论性叙述，缺少统一测量协议和完整表格。
  - 基线实现细节、调参公平性、量化时是否保留近期 token 等未充分说明。
  - Qwen-VL 仅报告 3 个基准且基线较少；结论提到 MM-Vet，但正文没有对应表格。

### 6. 主要结论与发现

- 在 4-bit KV 量化下，所提方法在 LLaVA-1.5-7B/13B 和 Qwen-VL 上整体接近基线，并在部分指标上略超基线，优于 Uniform、SKVQ、KIVI、KVQuant、MiKV、ZIPVL 等对比方法。
- 7B 上：TextVQA 58.01 vs 基线 58

（基线值约 58 分），差距在零点几个百分点内，说明该方法在文本密集视觉问答任务上基本保持了原始模型精度。
- 13B 模型与 Qwen-VL 上呈现类似趋势：4-bit KV Cache 下，所提方法在多数基准上接近 FP16/Baseline，并在部分指标上略优于或持平于 SKVQ、KIVI、KVQuant、MiKV、ZIPVL 等方法；不同模型和任务间的优势幅度并不完全一致，说明收益受模型结构、视觉 token 数量和任务类型影响。
- 消融结果支持核心设计：完整方法通常优于去除 fine-grained grouping 或去除 recorders/scaling 的版本，表明**在线统计归一化与细粒度分组**对处理多模态 KV 离群值均有贡献；K 采用 per-channel、V 采用 per-token 的组合总体更符合异质分布假设。
- 分组大小存在明显的**精度—开销折中**：更细的分组通常有利于保留离群信息、提升精度，但会增加缩放因子/零点等元数据与计算开销；较大的分组更节省开销但可能损失精度。论文据此说明自适应分组是在压缩率与推理质量之间取平衡。
- 讨论性结果表明，在更低比特（如 3-bit）或更长序列设置下，所提方法相对统一量化基线的优势可能更明显，但正文未提供完整系统表格，因此这些结论应视为趋势性证据而非严格定论。
- 效率层面，论文主张 4-bit KV Cache 可显著降低显存占用，使 LLaVA 7B/13B 等模型更易在单卡或资源受限设备上运行；但吞吐、延迟和显存节省的具体幅度缺少统一测量协议与完整表格，需谨慎解读。

### 7. 局限与可改进方向

- **比特宽度覆盖不完整**：主实验系统报告 4-bit，2/3/8-bit 的完整精度—效率曲线不足；讨论中提及的 3-bit 结果缺少详细表格与消融，难以判断方法在不同压缩率下的稳健性。
- **统计显著性不足**：未报告重复实验、误差棒、置信区间或显著性检验；多数任务上的提升幅度较小，若没有方差信息，难以区分真实改进与评测波动。
- **效率评估不够系统**：显存、吞吐、延迟和元数据开销缺少统一硬件、batch size、序列长度和测量协议；对边缘设备（Jetson Nano、Pixel 6 Pro 等）的讨论偏叙述性，缺少完整端到端数据。
- **基线公平性细节不足**：对比方法的实现版本、调参策略、是否保留近期 token、是否使用校准数据等未充分说明；不同方法在量化粒度、分组和元数据上的开销差异也可能影响实际部署比较。
- **模型与任务覆盖仍有限**：主要覆盖 LLaVA-1.5-7B/13B 与 Qwen-VL，基准集中在图像问答、科学推理、OCR 和幻觉鲁棒性；对视频、多图、长上下文、文档理解、多轮对话等更复杂多模态场景的验证不足。
- **在线统计与分组开销**：EMA 记录器、缩放计算和分组元数据会引入额外推理开销；论文虽给出复杂度分析，但缺少与实际 GPU 内核、PagedAttention/FlashAttention 等推理框架集成后的端到端性能评估。
- **自适应策略可进一步细化**：当前分组分配主要依据离群比例，未来可结合层间/头间敏感性、任务类型、token 重要性或注意力分布，实现更细粒度的比特分配与动态预算控制。

### 8. 总体评价与启示

- 论文的核心贡献在于将**多模态 KV 的异质统计特性**显式纳入量化设计：K 的 per-channel 与 V 的 per-token 非对称量化、在线记录器归一化、细粒度分组三者形成较完整的工程方案，且不额外微调模型权重，具有较强的部署友好性。
- 实验覆盖多个模型和五类多模态基准，对比了近期 KV Cache 量化方法，消融覆盖主要组件和关键超参数，整体证据链较完整；但在比特宽度、统计显著性和效率测量方面严格性有限，部分结论仍属趋势性验证。
- 对实际应用的启示是：多模态 KV Cache 量化不能简单沿用文本 LLM 的平滑分布假设，需要针对视觉 token 的离群值和通道/ token 维度差异做自适应处理；同时，量化精度收益必须与分组元数据、在线统计和内核实现开销共同评估。
- 总体而言，这是一项**问题定位清晰、方法工程性强、实验中等偏上但严格性有待加强**的研究；若补充多比特完整曲线、误差棒、统一效率基准和更复杂多模态场景验证，其结论说服力会进一步提升。

（完）
