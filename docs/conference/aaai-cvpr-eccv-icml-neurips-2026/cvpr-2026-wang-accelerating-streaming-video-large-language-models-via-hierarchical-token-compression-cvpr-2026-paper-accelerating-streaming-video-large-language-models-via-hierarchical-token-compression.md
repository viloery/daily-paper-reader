---
title: Accelerating Streaming Video Large Language Models via Hierarchical Token Compression
title_zh: 通过分层token压缩加速流式视频大语言模型
authors: "Wang, Yiyu, Liu, Xuyang, Gui, Xiyan, Lin, Xinying, Yang, Boxue, Liao, Chenfei, Chen, Tailai, Zhang, Linfeng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Accelerating_Streaming_Video_Large_Language_Models_via_Hierarchical_Token_Compression_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 8.0
evidence: 分层token压缩加速流式视频大模型推理
tldr: 流式视频大模型处理连续视频流时需编码大量视觉token，时序相似帧的重复处理与预填充阶段膨胀的token序列成为实时部署的主要瓶颈。本文提出流式token压缩STC，一种可插拔的分层框架，在视觉编码与语言模型预填充两个阶段逐级压缩冗余token，可直接嵌入现有流式视频大模型。实验表明该框架显著降低延迟与显存开销，同时在多项视频理解任务上保持性能，为实时流式视频理解提供了高效的token压缩方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-accelerating-streaming-video-large-language-models-via-hierarchical-token-compression-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 4, \"index\": 1, \"width\": 2666, \"height\": 414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-accelerating-streaming-video-large-language-models-via-hierarchical-token-compression-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 2666, \"height\": 475}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-accelerating-streaming-video-large-language-models-via-hierarchical-token-compression-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 312, \"height\": 481}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-accelerating-streaming-video-large-language-models-via-hierarchical-token-compression-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 312, \"height\": 481}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-accelerating-streaming-video-large-language-models-via-hierarchical-token-compression-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 312, \"height\": 483}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-accelerating-streaming-video-large-language-models-via-hierarchical-token-compression-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 312, \"height\": 483}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-accelerating-streaming-video-large-language-models-via-hierarchical-token-compression-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 2933, \"height\": 562}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-accelerating-streaming-video-large-language-models-via-hierarchical-token-compression-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 2933, \"height\": 562}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-accelerating-streaming-video-large-language-models-via-hierarchical-token-compression-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 8, \"index\": 9, \"width\": 2933, \"height\": 562}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-accelerating-streaming-video-large-language-models-via-hierarchical-token-compression-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 8, \"index\": 10, \"width\": 2933, \"height\": 562}]"
motivation: 流式视频大模型需处理密集视觉token，ViT编码重复与预填充序列膨胀造成高延迟和高显存。
method: 提出可插拔的分层流式token压缩框架STC，在视觉编码与LLM预填充阶段逐级压缩冗余token。
result: 显著降低实时流式场景的延迟与内存开销，并在视频理解任务上保持性能。
conclusion: 分层token压缩是加速流式视频大模型实时部署的可行通用方案。
---

## Abstract
Streaming Video Large Language Models (VideoLLMs) have demonstrated impressive performance across various video understanding tasks, but they face significant challenges in real-time deployment due to the high computational cost of processing dense visual tokens from continuous video streams. In streaming video scenarios, the primary bottleneck lies in the Vision Transformer (ViT) encoding stage, where redundant processing of temporally similar frames leads to inefficiency. Additionally, inflated token sequences during LLM pre-filling further exacerbate latency and memory overhead. To address these challenges, we propose Streaming Token Compression (STC), a plug-and-play hierarchical framework that seamlessly integrates into existing streaming VideoLLMs, optimizing both ViT encoding and LLM pre-filling stages to accelerate processing. STC introduces two token-level accelerators: STC-Cacher, which reduces ViT encoding overhead by caching and reusing features from temporally similar frames, and STC-Pruner, which compresses the visual token sequence before it enters the LLM, preserving only the most salient tokens based on both spatial and temporal relevance. Extensive experiments on four baseline streaming VideoLLMs across five benchmarks demonstrate that STC outperforms other compression methods. Notably, STC retains up to 99% of accuracy on the ReKV framework while reducing ViT encoding latency and LLM pre-filling latency by 24.5% and 45.3%.

---

## 论文详细总结（自动生成）

## 1. 论文的核心问题与整体含义

- **研究背景**：流式视频大语言模型（Streaming VideoLLMs）需要持续处理连续视频帧并低延迟响应用户查询，但多帧输入会产生大量密集视觉 token，导致实时部署困难。
- **核心瓶颈**：
  - **ViT 编码阶段**：连续帧通常包含大量静态背景和相似内容，逐帧独立做 ViT 前向计算造成严重时序冗余；论文图 1 显示视频理解中 ViT 编码耗时约为图像理解的 2–3 倍。
  - **LLM 预填充阶段**：多帧视觉 token 序列膨胀，自注意力具有二次复杂度，且 KV cache 显存开销大；例如 LLaVA-OV 处理 32 帧可产生 \(32\times196=6272\) 个视觉 token。
- **流式场景的特殊约束**：模型不能提前获得完整视频，也不能预知用户指令，因此依赖全局视频特征或 query-aware 的压缩方法不适用，需要**因果、query-agnostic、future-agnostic** 的压缩策略。
- **整体含义**：论文提出 **Streaming Token Compression（STC）**，一个可插拔的分层 token 压缩框架，同时优化 ViT 编码和 LLM 预填充两个阶段，以加速流式视频理解，且无需重新训练即可嵌入现有流式 VideoLLM。

## 2. 论文提出的方法论

### 2.1 总体思想

- STC 由两个互补模块组成：
  - **STC-Cacher**：在 ViT 内部利用相邻帧时序冗余，缓存并复用静态 token 特征，只对动态 token 做选择性重计算。
  - **STC-Pruner**：在视觉 token 进入 LLM 前，基于时空双锚点新颖性评分剪枝冗余 token，缩短 LLM 预填充序列。
- 两个模块均不依赖未来帧和用户 query，符合流式因果约束。

### 2.2 STC-Cacher：ViT 内的选择性计算

- **参考帧全量计算与缓存**：对参考帧做完整 ViT 前向，并在每层缓存 Key、Value、Attention 输出和 MLP 中间表示：
  \[
  C^l_{\text{ref}}=\{K^l_{\text{ref}},V^l_{\text{ref}},A^l_{\text{ref}},M^l_{\text{ref}}\}
  \]
- **非参考帧动态 token 识别**：计算当前帧 Key 投影与缓存参考 Key 的余弦相似度，选择相似度最低的 top-k token 作为动态 token：
  \[
  S_f= \text{cosine}(K^l_{\text{curr},f},K^l_{\text{ref}}),\quad
  I_f=\arg\text{top-}k(1-S_f)
  \]
  其中 \(k=\lfloor T\cdot r\rfloor\)，由缓存复用比例 \(R_{\text{Cacher}}\) 控制。
- **选择性注意力与散射更新**：只对动态 token 重新计算 Query/Value 等表示，静态 token 复用缓存 Key/Value；将新计算结果散射回缓存注意力输出，再送入 MLP，并对 MLP 路径做类似复用。
- **超参数**：缓存间隔 \(N\) 控制参考帧更新频率；\(R_{\text{Cacher}}\) 控制动态 token 比例。例如 \(N=4, R_{\text{Cacher}}=75\%\) 表示每 4 帧更新参考帧，约 25% token 重新计算、75% 复用。
- **设计目的**：相比 ToMe 等 token 合并方法，STC-Cacher 通过“选择性重计算 + 缓存复用”减少计算，同时尽量保留原始时序信息。

### 2.3 STC-Pruner：双锚点 token 剪枝

- **建立两个上下文锚点**：
  - **Temporal Context Anchor（TCA）**：历史帧 token 均值向量的滑动窗口平均，表示过去时序上下文。
  - **Spatial Context Anchor（SCA）**：当前帧所有 token 的均值，表示当前帧全局背景/空间上下文。
- **动态性评分**：对每个 token \(z_j\)，用其到 TCA 和 SCA 的余弦距离加权评分：
  \[
  S(z_j)=\alpha\cdot d_{\text{cos}}(z_j,a_{\text{temporal}})
  +(1-\alpha)\cdot d_{\text{cos}}(z_j,a_{\text{spatial}})
  \]
  评分越高表示 token 相对历史和当前帧都更新颖。
- **剪枝流程**：按 \(R_{\text{Pruner}}\) 保留 top-k 高新颖性 token，\(k=\lfloor N\cdot(1-R_{\text{Pruner}})\rfloor\)；剪枝后的 token 序列送入 LLM，并将当前帧 SCA 追加到历史 buffer。
- **设计目的**：同时去除帧内冗余和帧间冗余，且不依赖 query 或未来信息。

## 3. 实验设计

- **数据集 / 场景**：
  - **流式视频理解**：OVO-Bench、StreamingBench。
  - **离线长视频理解**：EgoSchema、MLVU-dev、VideoMME。
- **基线模型**：
  - **端到端在线模型**：Dispider、LiveCC、StreamForest，使用 STC-Cacher 加速 ViT 编码。
  - **离线到在线框架**：ReKV，主干为 LLaVA-OV-7B，评估 STC-Cacher、STC-Pruner 及组合效果。
- **对比压缩方法**：
  - ViT 编码压缩：ToMe。
  - LLM 预填充压缩：VisionZip、VidCom 2。
  - 另与 STC-Pruner、STC-Cacher & Pruner 组合比较。
- **实验设置**：
  - 遵循原模型 0.5 fps 协议。
  - STC-Cacher 单独使用：\(N=4, R_{\text{Cacher}}=75\%\)。
  - STC-Pruner 单独使用：\(R_{\text{Pruner}}=75\%\)，序列压缩到 25%。
  - 组合使用：\(N=2, R_{\text{Cacher}}=75\%, R_{\text{Pruner}}=70\%\)，序列压缩到 30%。
- **评价指标**：各 benchmark 任务准确率；ViT 编码 16 帧耗时；LLM 预填充耗时。
- **消融实验**：在 OVO-Bench 的 EPM、STU、REC 子集和 EgoSchema 上，分析动态 token 特征选择、距离度量、Attention/MLP 复用方式、SCA/TCA 评分组合等。

## 4. 资源与算力

- 论文**未明确说明**使用的 GPU 型号、数量、训练时长或推理硬件平台。
- 方法本身强调 **plug-and-play、无需重新训练**，但实验中的基线模型训练成本、推理硬件配置和能耗信息未报告。
- 因此无法从论文中总结具体算力规模。

## 5. 实验数量与充分性

- **实验规模**：
  - 主实验覆盖 **5 个 benchmark、4 个流式 VideoLLM 基线**，并对比 ToMe、VisionZip、VidCom 2 等压缩方法。
  - 包含 OVO-Bench、StreamingBench 的流式任务，以及 EgoSchema、MLVU-dev、VideoMME 的离线长视频任务。
  - 消融实验覆盖动态 token 识别特征、相似度度量、ViT 中间特征复用策略、双锚点评分方式等。
- **充分性评价**：
  - 整体较充分：跨流式/离线场景、多模型、多任务、多压缩基线，并报告延迟指标。
  - 消融实验能支撑核心设计选择，例如 Key 状态用于动态 token 识别、余弦相似度、Attention+MLP 联合复用、TCA+SCA 联合评分。
- **公平性与客观性边界**：
  - 不同方法的压缩比例设置并不完全一致，组合方法压缩到 30%，部分基线压缩到 25%，需谨慎解读绝对对比。
  - 端到端在线模型只使用 STC-Cacher，STC-Pruner 主要在 ReKV 上评估，模块在不同模型上的覆盖不完全对称。
  - 未报告误差棒、多次运行方差或统计显著性检验。
  - 未与 LiveVLM、TimeChat-Online 等流式 KV cache/时序压缩方法直接对比。
  - 缺少推理硬件说明，延迟数据的跨平台可复现性有限。

## 6. 论文的主要结论与发现

- STC 在两个阶段均能带来效率收益：
  - STC-Cacher 可显著降低 ViT 编码延迟；论文表 1 中在线模型 ViT 延迟降低约 28.4%–34.7%。
  - STC-Pruner 可显著降低 LLM 预填充延迟；ReKV 上单独使用降低约 46.3%。
  - 组合使用在 ReKV 上降低 ViT 编码延迟 **24.5%**、LLM 预填充延迟 **45.3%**。
- 精度方面，摘要声称 STC 在 ReKV 上最高可保留约 **99%** 准确率；但不同 benchmark 和任务上存在波动，并非所有指标都严格保持 99%。
- 在 OVO-Bench 和 StreamingBench 上，STC 相比 VidCom 2 等先前方法平均提升约 1.6 分；STC-Pruner 在三个离线长视频 benchmark 上达到较强结果。
- STC 优于 ToMe 等 ViT 压缩方法，说明“缓存复用 + 选择性重计算”比 token 合并更能在效率和保真之间取得平衡。
- STC 具有模型兼容性：可插入 Dispider、LiveCC、StreamForest 等在线模型，也可用于 ReKV 这类离线到在线框架。

## 7. 优点

- **分层联合优化**：同时针对 ViT 编码和 LLM 预填充两个瓶颈，而非只优化单一阶段。
- **流式因果友好**：不依赖完整视频、未来帧或用户 query，符合真实流式部署约束。
- **可插拔、免训练**：无需重新训练即可嵌入现有流式 VideoLLM，工程实用性强。
- **选择性重计算而非简单丢弃**：STC-Cacher 通过缓存复用保留静态信息，降低 token 合并带来的信息损失。
- **双锚点剪枝设计合理**：TCA 捕捉帧间新颖性，SCA 捕捉帧内显著性，联合评分更全面。
- **实验覆盖较广**：包含流式与离线长视频、多个基线模型、多个压缩方法和多组消融。
- **效率收益明确**：报告了 ViT 编码和 LLM 预填充两类延迟指标，而不仅是准确率。

## 8. 不足与局限

- **算力与硬件信息缺失**：未报告 GPU 型号、数量、推理平台和训练成本，影响复现与部署评估。
- **显存/缓存开销分析不足**：虽然强调降低内存开销，但主要报告延迟，未系统量化缓存结构带来的额外显存和更新开销。
- **超参数细节有限**：STC-Pruner 中 \(\alpha\) 等超参数取值未在正文充分说明；文中对评分函数的文字描述称“乘积”，公式则为加权和，存在轻微表述不一致。
- **实验公平性边界**：不同压缩方法的压缩率、适用模型和模块组合不完全一致；部分结论依赖特定 backbone。
- **缺少统计显著性**：未报告多次运行方差、置信区间或误差棒。
- **应用限制**：在画面剧烈变化、高动态场景下，时序缓存复用收益可能下降；历史 buffer 和锚点设计对长时流式视频的漂移影响仍需进一步分析。
- **对比范围有限**：未直接与流式 KV cache 压缩、流式 token 丢弃方法进行充分对比；端到端吞吐、首 token 延迟和真实系统部署指标也未系统评估。

（完）
