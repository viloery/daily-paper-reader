---
title: "OmniZip: Audio-Guided Dynamic Token Compression for Fast Omnimodal Large Language Models"
title_zh: OmniZip：音频引导的动态Token压缩加速全模态大语言模型
authors: "Tao, Keda, Shao, Kele, Yu, Bohan, Wang, Weiqiang, Liu, Jian, Wang, Huan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Tao_OmniZip_Audio-Guided_Dynamic_Token_Compression_for_Fast_Omnimodal_Large_Language_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 9.0
evidence: 免训练的音频引导动态token压缩，加速全模态大模型推理
tldr: 全模态大模型需处理长音频-视频联合token序列，计算开销成为瓶颈，而现有token压缩方法尚未解决多模态联合压缩问题。OmniZip提出免训练的音频引导音视频token压缩框架，先识别显著音频token，再为每个时间组计算音频保留分数以刻画信息密度，从而动态指导视觉token的压缩。该框架在优化多模态token表示的同时加速模型推理，为全模态大模型的高效推理提供了新的压缩范式。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-omnizip-audio-guided-dynamic-token-compression-for-fast-omnimodal-large-language-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1256, \"height\": 1192}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-omnizip-audio-guided-dynamic-token-compression-for-fast-omnimodal-large-language-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1250, \"height\": 1043}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-omnizip-audio-guided-dynamic-token-compression-for-fast-omnimodal-large-language-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 714, \"height\": 190}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-omnizip-audio-guided-dynamic-token-compression-for-fast-omnimodal-large-language-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 3550, \"height\": 2279}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-omnizip-audio-guided-dynamic-token-compression-for-fast-omnimodal-large-language-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 714, \"height\": 190}]"
motivation: 全模态大模型处理长音频-视频联合token序列计算开销高，现有token压缩方法未覆盖多模态联合压缩。
method: 提出免训练的音频引导音视频token压缩框架，先识别显著音频token，再按时间组计算音频保留分数动态指导视觉token压缩。
result: 在优化多模态token表示的同时降低联合序列计算量并加速全模态大模型推理。
conclusion: 填补了多模态联合token压缩的空白，为全模态大模型高效推理提供免训练方案。
---

## Abstract
Omnimodal large language models (OmniLLMs) have attracted increasing research attention of late towards unified audio-video understanding. However, the high computational cost of processing longer joint audio-video token sequences has become a key bottleneck. Existing token compression methods have not addressed the emerging need to jointly compress multimodal tokens. To bridge this gap, we present OmniZip, a training-free, audio-guided audio-visual token-compression framework that optimizes multimodal token representation and accelerates model inference. Specifically, OmniZip first identifies salient audio tokens, then computes an audio retention score for each time group to capture information density, thereby dynamically guiding video token pruning and preserving cues from audio anchors enhanced by cross-modal similarity. For each time window, OmniZip compresses the video tokens using an interleaved spatio-temporal scheme. Extensive results demonstrate the merits of OmniZip: it achieves a 3.42x inference speedup and a 1.4x memory reduction over other top-performing counterparts, while maintaining the performance of OmniLLMs without training.

---

## 论文详细总结（自动生成）

# OmniZip 论文结构化总结

## 1. 核心问题与研究动机

- **背景**：全模态大语言模型（OmniLLMs）致力于统一音频—视频理解，但处理音视频联合 token 序列的计算与内存开销成为实际部署的关键瓶颈（一个视频通常产生 10–20k 音视频 token，且注意力呈二次复杂度）。
- **现有空白**：已有 token 压缩方法几乎都从**纯视觉单模态**角度出发，尚未有工作系统研究**音视频联合压缩**；而音频 token 会进一步拉长序列，不可忽略。
- **核心难点**：音频与视频的时间尺度、稀疏性不同，二者**冗余与互补并存**，使剪枝对时间对齐关系高度敏感；主流压缩方法还依赖读取编码器/LLM 的注意力矩阵，与 FlashAttention 不兼容，易触发 OOM。
- **整体含义**：论文首次系统研究全模态输入下的 token 削减，提出免训练的音频引导压缩框架，为 OmniLLM 高效推理提供新范式。

## 2. 方法论：OmniZip

### 核心思想
基于注意力分析得到的两个关键观察——**音频 token 注意力持续高于视频 token**（音频主导），以及**注意力在时间窗内聚集、跨窗迅速衰减**（强局部性）——因此压缩应在**时间窗粒度**上进行，并用音频信息密度动态决定视频剪枝强度（"listen-to-prune"）。

### 三阶段流程（逐时间窗执行）

1. **音频 token 选择**
   - 取音频编码器最后一层注意力矩阵 `A = Softmax(QKᵀ/√d)`，计算每个音频 token 从其他音频 token 处收到的**平均注意力**作为重要性分数。
   - 对分数做平均池化以对齐（因多数模型会池化音频 token），保留得分最高的 `ρa%` 作为显著 token。

2. **音频锚点巩固（Audio Anchor Consolidation）**
   - 在非显著音频 token 中**均匀采样锚点**，保持时间覆盖。
   - 用归一化后的音—视频跨模态相似度 `S_cross = Ĥa·Ĥvᵀ`（余弦相似度 ∈ [−1,1]）选出每个锚点最相关的 top-G token 并**合并进锚点**，其余丢弃，从而同时保留语义显著性与多模态对齐。

3. **音频引导的视频动态压缩**
   - 将音频保留分数映射回时间窗，得到每窗保留率 `Sa(i) ∈ [0,1]`，视为**信息密度 / 事件边界先验**。
   - 按公式 `ρ′v(i) = ρmax − (ρmax − ρmin)·Sa(i)` 计算初始剪枝率：高保留窗**保守剪枝**，低保留窗**激进剪枝**；再全局归一化以保证总剪枝预算。
   - 约束：**音频剪枝始终比视频更保守**（ρa < ρv）。

### ISTC 模块（交错时空压缩）
- 以 4 帧为最小处理单元，交替处理时间与空间冗余，避免任一维度被过度压缩。
- **帧 2、4**：用相邻帧同位置 token 的**余弦相似度**评估时间冗余并合并。
- **帧 1、3**：用 **DPC-KNN**（局部密度 ρi 与到更高密度点距离 δi，得分 `δi × ρi`）做空间剪枝。

### 工程设计要点
- **不访问 LLM 内部注意力矩阵**，天然兼容 FlashAttention，避免显存峰值。
- 剪枝额外开销 **< 40 ms**，几乎不拖慢推理。

## 3. 实验设计

- **基座模型**：Qwen2.5-Omni-7B 与 3B。
- **评测基准**：
  - **AVUT**（音频为中心的 6 项任务：EL / OM / OR / IE / CC / CM）
  - **WorldSense**（8 个领域的联合音视频理解）
  - **ShortVid-Bench**（真实短视频理解）
  - **VideoMME**（长视频，含音频可提升精度）
- **对比方法**：Random 剪枝（对照）、**FastV**、**DyCoke(V&A)**（将其 TTM 模块同时作用于音频和视频）。
- **公平性设计**：以**整体 FLOPs 比**为统一比较口径；报告两种保留率（45% / 35%，约对应 60% FLOPs 削减）；采用 LMMs-Eval 统一评测。
- **关键超参**：ρmax=0.75、ρmin=0.35、k=5、G=15（AVUT）/3（其他）；45% 时 ρa=0.3/ρv=0.6，35% 时 ρa=0.4/ρv=0.7；每时间窗含 50 音频 token + 288 视频 token；VideoMME 最多 768 帧，其他 128 帧；FastV 注意力层设为 layer 5。

## 4. 资源与算力

- 实验使用 **NVIDIA A6000（48GB）GPU**；FastV 在 7B 上于 A6000 发生 OOM，故其 7B 结果改在**单张 H100（80GB）**上测得。
- 文中**未明确说明 GPU 数量、训练时长**——因为方法本身是**免训练（training-free）**的，仅涉及推理阶段压缩，剪枝开销 <40 ms。
- 未报告模型训练成本；论文属于推理加速类工作，未涉及模型预训练/微调算力统计。

## 5. 实验数量与充分性

**大致规模：**
- 表 1：2 个模型 × 2 个保留率 × 4 种方法 × 4 个基准（含多子任务）。
- 表 2：WorldSense 8 领域细分对比（含两种保留率）。
- 表 3：实际效率对比（GPU 显存、预填充时间、准确率、单样本延迟）。
- 图 4：ρa 与 ρv 敏感性扫描 + 不同压缩率下的横向对比。
- 图 5：动态剪枝率可视化；图 6：各基准预填充加速（2.7–3.8×）。
- 表 4：token 选择方法消融（ISTC / DyCoke-TTM / VisionZip 全局选择 / Random）。
- 表 5：核心组件消融（DP 动态剪枝、AC 音频锚点巩固）。

**充分性评价：**
- ✅ 覆盖多基准、多模型规模、双保留率、效率与精度双维度，且用 FLOPs 统一口径，**较为客观公平**；消融实验较完整，能支撑各模块贡献。
- ⚠️ 对比基线偏少（仅 Random/FastV/DyCoke 及其变体），缺乏更多 OmniLLM 专用或更新方法；缺少与量化、KV-cache 等正交加速手段的组合实验；VideoMME 结果呈现相对粗略。

## 6. 主要结论与发现

- **精度保持**：45% 保留率下（约 60% FLOPs 削减），7B 模型平均精度保留 **99.1%**；35% 保留率下仍有 **97.6%**，且 WorldSense 上 35% 的 OmniZip（45.3）**优于 50% 保留率的 DyCoke（44.6）**。
- **效率提升**：预填充加速 **2.51–3.42×**（7B），整体推理延迟 1.42× 加速；显存最高降低 **10GB**（35G→25G）；跨基准预填充加速 **2.7–3.8×**。
- **小模型更易压缩**：3B 在压缩下精度衰减更小。
- **音频应比视频更保守**：音频剪枝率高于视频会显著掉点；视频剪枝应占主导。
- **设计有效性**：ISTC 优于 DyCoke 的 TTM；**全局 token 选择（VisionZip/GS）在全模态下不适用**，因其破坏时间窗结构与跨模态对齐，且计算视觉注意力矩阵易 OOM。
- **消融**：DP 与 AC 两项技术均带来稳定增益，缺失任一都掉点。

## 7. 优点与亮点

- **首创性**：首个面向 OmniLLM 的**音视频联合 token 压缩**框架，填补研究空白。
- **免训练、即插即用**：无需微调，可直接作为推理期后处理使用。
- **工程友好**：规避 LLM 内部注意力矩阵，**兼容 FlashAttention**，不引入 OOM 风险；剪枝开销 <40 ms。
- **音频引导的动态分配**：用音频保留率作为信息密度/事件边界先验，**保持总预算不变**却实现逐窗自适应，既保留关键帧又保留时序对齐。
- **ISTC 交错设计**：时空冗余交替处理，避免单一维度过度削减，思路清晰。
- **实验公平性**：以 FLOPs 比为统一对比口径，并给出随机剪枝对照组。

## 8. 不足与局限

- **模型覆盖有限**：仅在 Qwen2.5-Omni（3B/7B）上验证，未测试其他 OmniLLM 架构（如 Video-SALMONN、Qwen3-Omni、MiniCPM-o 等），泛化性待证。
- **基线较少**：缺乏更多近期单模态/多模态压缩方法对比；DyCoke 仅使用其 TTM 模块，适配方式较简化。
- **对音频的强依赖**：方法以音频注意力与保留率为引导，若遇到**静音、弱音频、噪声或视频主导信息**的场景，动态分配先验可能失效（论文未做此类鲁棒性测试）。
- **超参敏感与数据集相关**：G（15 vs 3）、ρa/ρv 需按任务调节；ρmax/ρmin 为固定经验值，跨数据集迁移需重新调参。
- **时间窗粒度固定**：每窗 50 音频 + 288 视频 token 的设定对时长差异极大的视频适配性存疑；视频帧数上限（768/128）可能影响长视频评测完整性。
- **未探索组合增益**：未与量化、KV-cache 压缩、流式推理等正交加速技术联合评测；多轮对话/流式场景虽声称兼容但缺乏实验验证。
- **资源报告不完整**：未明确 GPU 数量与总实验耗时；未讨论在更大模型（如 70B 级）或边缘设备上的可扩展性。
- **潜在偏差风险**：基准均以英文音视频理解为主，未涉及多语言、字幕依赖等场景。

（完）
