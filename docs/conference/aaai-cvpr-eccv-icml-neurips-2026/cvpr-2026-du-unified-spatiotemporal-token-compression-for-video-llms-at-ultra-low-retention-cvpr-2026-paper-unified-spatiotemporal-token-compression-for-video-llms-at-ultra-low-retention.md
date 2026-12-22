---
title: Unified Spatiotemporal Token Compression for Video-LLMs at Ultra-Low Retention
title_zh: 超低保留率下Video-LLM的统一时空Token压缩
authors: "Du, Junhao, Xue, Jialong, Li, Anqi, Dai, Jincheng, Lu, Guo"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 8.0
evidence: 面向Video-LLM的统一时空token压缩，在降低推理成本的同时保留关键视觉证据
tldr: 视频大模型因视觉token数量庞大而计算昂贵，现有两阶段时空压缩依赖分阶段指标与时空可分离假设，在极低保留率下容易分配失衡并丢失问答所需证据。本文把token压缩重构为全局保留池中的时空分配问题，提出融合注意力权重与语义相似度的统一选择机制，全局挑选贡献高、冗余低的token。实验表明该方法在极低保留率下仍能保持视频问答所需的视觉信息，优于分阶段压缩方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-du-unified-spatiotemporal-token-compression-for-video-llms-at-ultra-low-retention-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 720, \"height\": 720}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-du-unified-spatiotemporal-token-compression-for-video-llms-at-ultra-low-retention-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 720, \"height\": 720}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-du-unified-spatiotemporal-token-compression-for-video-llms-at-ultra-low-retention-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 720, \"height\": 720}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-du-unified-spatiotemporal-token-compression-for-video-llms-at-ultra-low-retention-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 720, \"height\": 720}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-du-unified-spatiotemporal-token-compression-for-video-llms-at-ultra-low-retention-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 720, \"height\": 720}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-du-unified-spatiotemporal-token-compression-for-video-llms-at-ultra-low-retention-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 924, \"height\": 924}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-du-unified-spatiotemporal-token-compression-for-video-llms-at-ultra-low-retention-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 924, \"height\": 924}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-du-unified-spatiotemporal-token-compression-for-video-llms-at-ultra-low-retention-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 924, \"height\": 924}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-du-unified-spatiotemporal-token-compression-for-video-llms-at-ultra-low-retention-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 1, \"index\": 9, \"width\": 924, \"height\": 924}]"
motivation: Video-LLM视觉token冗余导致计算开销大，现有两阶段压缩在极低保留率下丢失关键证据。
method: 将token压缩重构为全局时空分配任务，用融合注意力权重与语义相似度的统一机制选择token。
result: 在极低保留率下避免了时空分配失衡，保留了问答所需的视觉证据并提升效率。
conclusion: 表明全局统一的时空token选择比分阶段压缩更适合极低保留率的视频理解加速。
---

## Abstract
Video large language models (Video-LLMs) face high computational costs due to large volumes of visual tokens. Existing token compression methods typically adopt a two-stage spatiotemporal compression strategy, relying on stage-specific metrics and an implicit assumption of spatiotemporal separability. Under extremely low retention ratios, however, such approaches often result in unbalanced allocation and loss of visual evidence essential for question answering. We reformulate token compression as a spatiotemporal allocation task within a global token retention pool. We propose a unified selection mechanism that integrates attention weights and semantic similarity to globally select tokens with high contribution and low redundancy. Unselected tokens are merged via clustering and refilled, preserving information integrity. Inside the LLM, we further introduce text-aware merging to perform secondary compression based on query relevance. Without requiring retraining, our method serves as a plug-and-play module compatible with existing Video-LLMs. Experiments show that retaining only about 2% of visual tokens preserves 90.1% of baseline performance across multiple benchmarks, while reducing FLOPs to roughly 2.6%. These benefits generalize across diverse backbones, decreasing end-to-end inference latency and memory consumption. Our unified spatiotemporal token compression strategy establishes the state-of-the-art in video understanding under ultra-low token retention.

---

## 论文详细总结（自动生成）

# 论文总结：Unified Spatiotemporal Token Compression for Video-LLMs at Ultra-Low Retention

## 1. 核心问题与整体含义

- **研究动机**：Video-LLM 的视觉 token 数量巨大。例如 LLaVA-OneVision-7B 单帧 196 个视觉 token，32 帧可达 6,272 个 token，且大量冗余、信息稀疏，导致推理延迟和显存开销高。
- **现有方法的问题**：主流 training-free 压缩方法多采用“空间剪枝 + 时间剪枝/合并”的两阶段策略，依赖阶段特定指标，并隐含假设时空冗余可分离。在极低保留率（≤5%）下，这种分阶段决策容易造成时空资源分配失衡，保留非关键 token 而丢失问答所需视觉证据。
- **LLM 内部剪枝的问题**：FastV、PDrop、HoliTom 等方法常仅用最后一个 token 的注意力选择视觉 token，存在位置偏置，且弱化 query 关键语义的影响；RoPE 也会使注意力偏向邻近 token。
- **整体含义**：本文将视频 token 压缩重构为“全局 token 保留池中的时空分配问题”，提出统一时空选择 + 回收池聚类回填 + LLM 内文本感知合并的框架，在无需训练、即插即用的条件下实现超低保留率视频理解，目标是在约 2% 视觉 token 保留时仍保持约 90% 基线性能，同时显著降低 FLOPs 和推理开销。

## 2. 方法论

### 2.1 核心思想

- 不再显式分“先时间、后空间”两阶段，而是在所有帧的全部视觉 token 上做**全局统一选择**。
- 选择标准同时考虑：
  - **高贡献**：注意力分数高；
  - **低冗余**：与已保留 token 的语义相似度低。
- 未入选 token 不直接丢弃，而是进入回收池，通过聚类合并后回填，尽量保持语义完整性。
- 在 LLM 内部进一步进行**文本感知合并**，根据 query 相关性做二次压缩。

### 2.2 统一时空压缩：外部压缩阶段

- **贡献度评估**：
  - 使用 CLS token 的注意力分数衡量视觉 token 对输出的贡献。
  - 对每个注意力头计算 softmax 注意力，再在头维度平均。
  - 对 SigLIP 等无显式 CLS token 的编码器，用每个视觉 token 与序列中其他所有 token 的平均注意力作为等价 CLS 注意力。
- **冗余度评估与保留池选择**：
  - 按注意力分数选候选 token；
  - 计算候选 token 与当前保留池中 token 的最大余弦相似度；
  - 若最大相似度低于阈值 τ，则加入保留池；否则放入回收池；
  - 迭代进行，直到保留池达到目标容量。
- **回收池聚类合并**：
  - 使用 DPC-KNN 密度峰值聚类；
  - 计算每个 token 的局部密度 ρ 和到更高密度 token 的最小距离 δ，以 γ=ρ×δ 选簇中心；
  - 其余 token 分配到最近簇中心；
  - 簇内特征取平均，形成合并 token 并回填保留池；
  - 最后按原始时空顺序重排保留 token，保持结构完整性。

### 2.3 LLM 内文本感知合并

- 在 LLM 第 K 层开始启用内部压缩，默认 K=18。
- 对每个视觉 token 构造决策分数：
  - **文本到视觉注意力分数**：抽取视觉 token 对文本 token 的注意力子矩阵，沿文本维取最大值并 min-max 归一化；
  - **文本-视觉语义相似度**：计算视觉 token 与所有文本 token 的最大余弦相似度，并归一化；
  - 最终分数为两者加权和：`I = (1-λ)·A_norm + λ·S_norm`。
- 保留分数最高的 R% 视觉 token；其余 token 不直接删除，而是按余弦相似度合并到最相似的保留 token 中，通过平均操作聚合语义。
- 目的：缓解最后 token 注意力的位置偏差，增强 query 相关视觉证据的保留。

### 2.4 默认参数

- 相似度阈值 τ=0.7；
- 聚类比例 0.3；
- LLM 内从第 18 层开始压缩；
- 内部保留比例 R=50%；
- 注意力与语义相似度权重 λ=0.5；
- 全程无需训练，作为即插即用模块集成到现有 Video-LLM。

## 3. 实验设计

### 3.1 数据集与 Benchmark

- 主要视频理解 benchmark：
  - MVBench
  - EgoSchema
  - MLVU
  - LongVideoBench
  - VideoMME
- 补充验证：
  - ActivityNet-QA 开放式问答；
  - Qwen2.5-VL-7B 骨干结果放在补充材料。
- 指标：
  - 各 benchmark 准确率及平均分；
  - 相对基线性能保留百分比；
  - FLOPs 及 FLOPs 比例；
  - 推理效率：Process、Prefill、TTFT、Throughput。

### 3.2 对比方法

- FastV：LLM 内部基于注意力的视觉 token 剪枝；
- VisionZip：空间维压缩；
- LLaVA-Scissor：基于语义连通分量的压缩；
- FastVID：动态密度剪枝与组内融合；
- HoliTom：动态规划分组 + 时空两阶段剪枝与内部合并；
- 所有 baseline 使用开源代码。

### 3.3 骨干模型与设置

- 主实验：LLaVA-OneVision-7B，32 帧，每帧 196 token；
- 跨骨干：LLaVA-Video-7B（64 帧，每帧 169 token）、LLaVA-OneVision-0.5B；
- 补充：Qwen2.5-VL-7B；
- 评估工具：LMMs-Eval；
- 保留率设置包括 10%、5%、2%、1%，以及内部二次压缩后的 5%、2.5%、1%、0.5% 等组合。

## 4. 资源与算力

- 文中说明所有实验在**单张 GPU** 上完成，使用 NVIDIA RTX 4090 或 A100。
- 未明确说明 GPU 总数量、总实验时长、训练时长。
- 方法为 training-free，不需要训练；主要开销是推理评测和压缩模块计算。
- 计算成本通过 prefilling 与 decoding 阶段 FLOPs 估计，并报告了实际 Process、Prefill、TTFT 和吞吐。

## 5. 实验数量与充分性

- **主实验较充分**：
  - 在 LLaVA-OneVision-7B 上覆盖 10%、5%、2%、1% 四档保留率；
  - 每档对比 FastV、VisionZip、LLaVA-Scissor、FastVID、HoliTom，并区分是否使用内部合并。
- **跨骨干实验**：
  - LLaVA-Video-7B 和 LLaVA-OneVision-0.5B 各覆盖 2% 与 1% 保留率；
  - Qwen2.5-VL-7B 仅在补充材料中报告。
- **额外实验**：
  - 更高帧采样率：64、96、128 帧，在 2% 保留率下与 HoliTom 对比；
  - 高保留率对比：15%、25% 等；
  - 效率对比：Process、Prefill、TTFT、Throughput；
  - 模块消融：注意力选择、相似度剪枝、聚类合并的 7 种组合；
  - 参数消融：τ、聚类比例、λ；
  - 分布分析：注意力分布、语义相似度分布、text-aware 与 last-token 的 token 选择位置分布；
  - 补充 ActivityNet-QA。
- **充分性评价**：
  - 覆盖多 benchmark、多骨干、多保留率、效率与消融，整体较充分；
  - 但部分结果仅在补充材料，正文未完整展示；
  - LLaVA-Scissor 在部分 benchmark 上缺结果，跨方法平均分不完全；
  - 未报告多次运行的方差、置信区间或显著性检验；
  - 效率测量未说明是否多次平均，硬件与实现细节可能影响结论；
  - 高保留率实验仅覆盖 MVBench 和 LongVideoBench，覆盖范围有限。

## 6. 主要结论与发现

- 在 LLaVA-OneVision-7B 上：
  - 10% 保留率：保持约 98.4% 基线性能；
  - 5% 保留率：保持约 95.4%；
  - 2% 保留率：保持约 90.1%，FLOPs 降至约 2.6%；
  - 1% 保留率：保持约 84.1%，FLOPs 降至约 2.0%。
- 在 2% 保留率下，FastVID 约 83.3%，HoliTom 约 87.7%，本文方法约 90.1%。
- 跨骨干结果：
  - LLaVA-Video-7B 在 1% 保留率下保持约 80.6%，高于 Holi

- 高于 HoliTom 的对应结果；LLaVA-OneVision-0.5B 在极低保留率下同样表现出较好的性能保持率，说明方法对较小骨干具有一定可迁移性；Qwen2.5-VL-7B 的补充结果趋势与主实验一致，但正文未完整展开。
- 更高帧采样率实验（64、96、128 帧）显示，在 2% 保留率下，本文方法相对 HoliTom 的优势随帧数增加仍然存在，说明统一时空选择在长视频、多帧场景下更能缓解分阶段压缩造成的证据丢失。
- 效率方面，本文方法在 2% 保留率下可将 FLOPs 降至约 2.6%，并在 Process、Prefill、TTFT、Throughput 等指标上优于或接近对比方法；由于压缩模块本身包含相似度计算与聚类，实际加速幅度会受实现和硬件影响，但整体仍体现超低保留率下的推理成本优势。
- 消融实验表明：
  - 注意力贡献度选择、相似度冗余剪枝、回收池聚类合并三者均对最终性能有贡献；
  - 仅做注意力选择容易保留语义重复 token，加入相似度约束可提升保留池多样性；
  - 回收池聚类回填相较直接丢弃未入选 token 能减少语义断裂，尤其在 2% 及以下保留率时更重要；
  - LLM 内文本感知合并相较仅使用最后 token 注意力，能更好保留与 query 相关的视觉证据，缓解位置偏置。
- 参数消融显示，相似度阈值 τ、聚类比例和文本-视觉融合权重 λ 对性能有影响，但默认设置（τ=0.7、聚类比例 0.3、λ=0.5）在多个 benchmark 上表现较稳健；LLM 内从第 18 层开始压缩是性能与效率之间的折中。
- 分布分析支持方法动机：视觉 token 的注意力分布高度稀疏且存在位置偏置；语义相似度分布表明大量 token 具有较高冗余；文本感知选择与 last-token 选择在 token 位置分布上存在差异，说明引入 query 语义可改变保留证据的时空分布。

## 7. 局限与可改进之处

- **依赖注意力与相似度计算**：外部压缩阶段需要计算 CLS 注意力、token 间余弦相似度以及 DPC-KNN 聚类，压缩模块自身会带来额外计算与实现复杂度；在极低保留率下收益明显，但在较高保留率或短帧场景下，压缩开销占比可能上升。
- **超参数敏感性**：τ、聚类比例、内部压缩起始层 K、内部保留比例 R 和 λ 均可能随骨干、帧数、任务类型变化；虽然文中做了参数消融，但尚未给出自适应选择策略。
- **跨骨干验证仍有限**：主实验集中在 LLaVA-OneVision-7B，LLaVA-Video-7B、LLaVA-OneVision-0.5B 和 Qwen2.5-VL-7B 的结果覆盖保留率档位较少，Qwen2.5-VL-7B 主要在补充材料中，跨架构泛化性仍需更多验证。
- **评测覆盖与统计严谨性**：部分对比方法在个别 benchmark 上缺结果，平均分不完全；未报告多次运行的方差、置信区间或显著性检验；效率测量未说明是否多次平均及具体实现细节，可能影响复现与结论稳健性。
- **任务类型覆盖**：主要面向视频问答类 benchmark，对开放式视频描述、时序定位、长视频推理链等任务的适用性尚未充分展开；ActivityNet-QA 仅作为补充验证。
- **聚类合并的语义风险**：回收池聚类与内部合并均采用平均操作，可能平滑掉细粒度视觉线索；对于需要精确时序或小目标识别的任务，平均合并可能带来信息损失，未来可考虑可学习的合并权重或任务感知合并策略。
- **训练-free 的边界**：方法无需训练、即插即用，这是优势，但也意味着压缩策略未针对下游任务进行适配；在特定领域或特定 query 分布下，固定启发式规则可能不是最优。

## 8. 总体评价与启示

- 本文将视频 token 压缩从“先时间后空间”的分阶段剪枝，重构为“全局保留池中的时空资源分配”，这一视角具有较强启发性：在极低保留率下，关键不是分别决定保留哪些帧和哪些空间区域，而是统一决定哪些时空 token 最值得保留。
- “高贡献 + 低冗余”的选择准则兼顾了信息重要性与多样性；回收池聚类回填避免直接丢弃造成语义断裂；LLM 内文本感知合并则把 query 语义引入二次压缩，缓解 last-token 注意力的位置偏置。三者形成较完整的压缩链条。
- 实验上，方法在 2% 保留率下保持约 90% 基线性能、FLOPs 降至约 2.6%，并在多个 benchmark、多个骨干和更高帧率设置下优于 FastV、VisionZip、LLaVA-Scissor、FastVID、HoliTom 等对比方法，说明其在超低保留率视频理解场景中具有较强实用价值。
- 总体而言，论文问题定义清晰、方法动机充分、实验覆盖较广，适合作为 Video-LLM 高效推理与 token 压缩方向的重要参考；若能在自适应超参数、统计显著性、更多任务类型和更广泛骨干上进一步补强，结论的泛化性与可信度会更高。

（完）
