---
title: "AlcheMinT: Fine-grained Temporal Control for Multi-Reference Consistent Video Generation"
title_zh: AlcheMinT：多参考一致视频生成的细粒度时间控制
authors: "Girish, Sharath, Ivanov, Viacheslav, Chen, Tsai-Shien, Chen, Hao, Siarohin, Aliaksandr, Tulyakov, Sergey"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Girish_AlcheMinT_Fine-grained_Temporal_Control_for_Multi-Reference_Consistent_Video_Generation_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 7.0
evidence: 基于时间戳条件的多参考一致视频生成框架
tldr: 现有主体驱动视频生成方法难以细粒度控制主体的出现与消失时机，限制了组合式合成与分镜等应用。本文提出统一框架AlcheMinT，引入显式时间戳条件与可编码时间区间的位置编码机制，并与预训练视频生成模型无缝集成，实现多参考主体的时间可控生成。实验表明该方法在保持主体一致性的同时实现精确的时间控制，拓展了可控视频合成的应用边界。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2965, \"height\": 1998}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 512, \"height\": 288}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 512, \"height\": 288}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 512, \"height\": 288}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 6, \"index\": 9, \"width\": 1894, \"height\": 2284}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 8, \"index\": 10, \"width\": 2751, \"height\": 773}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 512, \"height\": 288}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 341, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 8, \"index\": 13, \"width\": 341, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 8, \"index\": 14, \"width\": 512, \"height\": 288}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 8, \"index\": 15, \"width\": 512, \"height\": 288}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 8, \"index\": 16, \"width\": 512, \"height\": 288}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 8, \"index\": 17, \"width\": 512, \"height\": 288}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-girish-alchemint-fine-grained-temporal-control-for-multi-reference-consistent-video-generation-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 8, \"index\": 18, \"width\": 512, \"height\": 288}]"
motivation: 现有主体驱动视频生成缺乏对主体出现与消失时机的细粒度时间控制。
method: 提出AlcheMinT，引入显式时间戳条件与编码时间区间的位置编码机制并接入预训练视频模型。
result: 在保持多参考主体一致性的同时实现精确的主体出现与消失时间控制。
conclusion: 拓展了可控、组合式视频合成的应用范围。
---

## Abstract
Recent advances in subject-driven video generation with large diffusion models have enabled personalized content synthesis conditioned on user-provided subjects. However, existing methods lack fine-grained temporal control over subject appearance and disappearance, which are essential for applications such as compositional video synthesis, storyboarding, and controllable animation. We propose AlcheMinT, a unified framework that introduces explicit timestamps conditioning for subject-driven video generation. Our approach introduces a novel positional encoding mechanism that unlocks the encoding of temporal intervals, associated in our case with subject identities, while seamlessly integrating with the pretrained video generation model positional embeddings. Additionally, we incorporate subject-descriptive text tokens to strengthen binding between visual identity and video captions, mitigating ambiguity during generation. Through token-wise concatenation, AlcheMinT avoids any additional cross-attention modules and incurs negligible parameter overhead. We establish a benchmark evaluating multiple subject identity preservation, video fidelity, and temporal adherence. Experimental results demonstrate that AlcheMinT achieves visual quality matching state-of-the-art video personalization methods, while, for the first time, enabling precise temporal control over multi-subject generation within videos.

---

## 论文详细总结（自动生成）

# AlcheMinT 论文结构化总结

## 1. 核心问题与整体含义

- **背景**：大型扩散模型已能实现高质量、主体驱动的个性化视频生成，可根据用户提供的参考主体（人物、动物、物体、背景等）进行条件化生成。
- **核心痛点**：现有主体参考方法（如 Video Alchemist、MAGREF、SkyReels-A2、ConceptMaster 等）只能对**整段视频**施加主体条件，缺乏对主体“何时出现、何时消失”的**细粒度时间控制**。参考条件的注入机制通常会把生成结果偏向“主体从头到尾持续存在”的模式。
- **现实需求**：真实视频由多个事件/镜头构成，不同角色、logo 在用户指定时间戳出现与退场，这是分镜（storyboarding）、广告、可控动画等应用的必要能力；但当前的视频扩散模型无法严格遵循文本中的时间描述。
- **相关工作局限**：MiNT 提出的 ReRoPE 需按事件区间长度重缩放视频 token 的 RoPE，只能处理**非重叠**事件序列，且与 MM-DiT 式（仅自注意力）条件机制不兼容；而主体参考条件可能**重叠**（多个主体同时出现）。
- **整体含义**：论文提出 AlcheMinT，一个统一框架，支持多参考主体以及每个主体对应的**显式时间戳区间**，在不引入额外交叉注意力模块、参数开销极小的前提下，实现时间可控、身份一致的多主体视频生成，并首次建立相应评测基准。

## 2. 方法论

### 2.1 基础框架
- 基于预训练文本到视频潜扩散模型：3D VAE + Diffusion Transformer（DiT），采用 rectified flow 形式。
- 视频经 VAE 编码为潜变量 $z=\mathcal{E}(x)$；构造线性插值 $z_t=(1-t)z+t\epsilon$，训练损失为流匹配损失 $\|v_\theta(z_t,t,c_{\text{text}})-(\epsilon-z)\|_2^2$，训练中随机丢弃文本条件以支持 CFG。
- DiT 结构：patchifier + 时空自注意力块（交替文本交叉注意力与 FFN），时空位置通过 RoPE 编码。

### 2.2 输入与核心思想
- 模型输入为 $N$ 个三元组：参考图 $I_n$、时间区间 $[t_0^n,t_1^n]$、描述实体词 $w^n$。
- **核心思想**：不做额外的交叉注意力设计，而是把参考 token 与视频 token **按序列拼接**（MM-DiT 式联合自注意力），并通过对参考 token 的 RoPE 时间频率进行加权改造（WeRoPE）来隐式控制注意力随时间区间变化。

### 2.3 关键技术细节
- **VAE 直接编码 + 序列拼接**：
  - 参考图直接用与视频相同的 VAE 编码，得到与单帧视频等长的 token 序列，与视频 token 拼接后共同处理。
  - 优点：无额外交叉注意力/专用编码器（CLIP、DINO、ArcFace 等）与 IP-Adapter/Q-Former 等复杂模块，参数开销可忽略；参考与视频特征空间天然对齐，身份保持更强；DiT 支持可变 token 数，可自然扩展到可变数量参考。
- **MidRoPE 的不足**：若只用区间中点 $t_{\text{mid}}=(t_0+t_1)/2$ 的频率，衰减率固定，无法区分中点相同但长度不同的区间（如 $[8,10]$ 与 $[1,17]$）。
- **WeRoPE（Weighted RoPE）**：
  - 参考 token 保持 2D 空间 RoPE，仅修改时间频率。
  - 定义左右边界时刻 $t_l=t_0/2,\ t_r=(T-t_1)/2$（$T$ 为潜帧数），将中点频率与边缘频率加权组合：
    $\hat r_{xy}=R\big(r_{xy},\, w_p\theta_{t_{\text{mid}}}+w_n(\theta_{t_l}+\theta_{t_r})\big)=w_pR(r_{xy},\theta_{t_{\text{mid}}})+w_n\sum_{t_i\in\{t_l,t_r\}}R(r_{xy},\theta_{t_i})$。
  - 权重取 $w_p=1.67$、$w_n=-0.33$（正/负组合）；利用 RoPE 线性性与相对性，使区间内视频 token 对参考 token 注意力强、区间外平滑衰减，形成自然进出场过渡，且**无需任何其他条件模块**。
- **多参考解耦与文本绑定**：
  - 为每个参考加入独立的**可学习索引嵌入（index embedding）**，区分不同参考在同一空间位置的 token。
  - 加入**参考词标签**（实体词）作为额外文本 token，经小 MLP 映射后与同一索引嵌入绑定；文本 token 同样应用 WeRoPE 时间频率与对角空间 RoPE（类似 Qwen-Image）。
  - 作用：把视频字幕中的实体词、参考词标签与参考图像绑定，缓解同类实体（如 man/woman）的歧义与混淆。
- **数据采集流水线**：
  - LLM 提取实体词标签（过滤身体部位、群体、不可分割的大场景，强制唯一性）。
  - Grounding DINO 在多个时间戳检测候选框，选与实体词 CLIP 相似度最高者；SAM2 前后向跟踪生成 mask 轨迹。
  - 以 mask 像素数超过阈值的首末帧确定该实体的时间戳区间。
  - 训练时**从视频采样帧之外**采样该实体的 mask 作为参考图，形成姿态、光照、位置差异的强增强；再叠加模糊、缩放、颜色抖动、翻转、重定位等增强；对 mask 裁剪并居中，避免 RoPE 空间偏置导致直接复制粘贴。
- **训练配置**：全量微调基础 T2V DiT；新增参数包括主体索引嵌入、文本嵌入 MLP、以及处理 dense caption 的并行交叉注意力分支（带 ReRoPE）；新参数学习率 1e-4、基础参数 3e-5，1K 次迭代线性 warmup；丢弃参考条件时不将对应时间戳区间置零（否则生成出现伪影）；推理采用 40 步 rectified flow，time-shift 5.66，并对参考/文本/联合使用不同 CFG 值。

## 3. 实验设计

- **数据集**：通过自建流水线（LLM 实体抽取 + Grounding DINO + SAM2 跟踪）从大规模文本-视频语料中构建，含全局字幕与带时间的密集字幕，每段视频带多个实体的 mask 轨迹与时间戳标签。正文未给出数据集规模数字。
- **新基准 S2VTime**：
  - 构建：文本 prompt 经 LLM 生成至多 2 个参考实体及合理时间戳；再生成全局/密集字幕与实体描述；实体描述经文本到图像模型生成参考图，实体可为开放集（主体、物体、场景等）。
  - 评测协议：Grounding DINO + SAM2 跟踪生成 mask，取 CLIP 最高分框，按 mask 面积阈值得到预测区间。
  - 指标：时间遵循用归一化 IoU（t-IOU ↑）与起止索引 L2 误差（t-L2 ↓）；身份保持用 mask 与参考文本的 CLIP 分数（CLIP_text）及 mask 与参考图的 CLIP 分数（CLIP_ref）。
- **对比方法**：MiNT、SDV-Gen、MAGREF、VACE、SkyReels-A2、Video Alchemist。为公平起见，对基线在 prompt 中追加模板“<entity word> appears between <t0> seconds and <t1> seconds”来表达时间。
- **实验分组**：
  - 表 1：单参考与双参考两种设置下的定量对比（MiNT 仅出现在单参考设置中）。
  - 表 2：用户研究（1–5 分，Overall / ID / Motion / Timestamp 四维度，对比 SkyReels、MAGREF、Alchemist）。
  - 表 3：消融实验（参考文本嵌入有无；MidRoPE vs WeRoPE），消融模型使用全局与密集字幕拼接、无 dense 交叉注意力分支的变体。
  - 图 4/5/6：定性可视化与两个消融的定性对比。

## 4. 资源与算力

- 训练：**30K 迭代，16 张 80GB H100，batch size 32**；另在基准评估前额外训练 **10K 迭代**以改善时间戳遵循与参考条件（表 1 结果应基于该额外训练版本）。
- 推理：40 步 rectified flow，time-shift 5.66。
- **未明确说明**：总 GPU 小时数、数据采集与训练的端到端成本、数据集样本量、基础 T2V DiT 骨干的具体型号与参数量（正文均未给出）。文中的“每卡迭代数/批次”等仅隐含在 batch size 中。

## 5. 实验数量与充分性

- **实验规模**：定量对比 2 组设置 × 6 个基线（表 1，共约 11 行结果）；用户研究 4 方法 × 4 维度；消融 2 组共 4 个变体（表 3）；另有若干定性对比图。
- **充分性评估**：
  - 覆盖了单/多参考、定量指标 + 人工评测 + 消融 + 定性，基本结构完整。
  - 但消融**偏少**：未定量消融索引嵌入、VAE 拼接 vs 专用编码器（论文的核心主张之一，只有定性论证）、权重 $w_p/w_n$ 的敏感性（仅称在补充材料讨论）、参考数量 >2 的可扩展性、重叠时间区间的专门定量评测。
  - 表 1 与表 3 的数值不一致（表 1 Ours 为 0.220/0.574，表 3 WeRoPE 为 0.288/0.469），原因是不同训练配置，降低了消融结论的直接可读性。
- **公平性与偏差风险**：
  - 基准为自建，且训练数据来自同一自建流水线，存在**分布与评测方式偏向自身方法**的潜在风险；基线用简单 prompt 模板表达时间，虽合理但未必是各基线的最佳适配方案。
  - 用户研究差距较小（Overall 3.996 vs MAGREF 3.864；ID 4.300 vs 4.293），提升幅度有限，统计显著性未报告。
  - MiNT 作为事件时间控制方法被纳入主体参考对比，其 t-L2 明显劣于其他方法，比较性质上略有差异。

## 6. 主要结论与发现

- AlcheMinT 在保持主体身份与视频保真度的同时，**首次实现多主体视频的精确时间区间控制**；在单参考与双参考设置下，t-L2、t-IOU、CLIP_text、CLIP_ref 四项指标均优于对比方法（单参考 0.220 / 0.574 / 0.259 / 0.787；双参考 0.235 / 0.552 / 0.260 / 0.776）。
- 用户研究中 Overall（3.996）与 Timestamp（3.673）评分最高，ID 与 Motion 与 MAGREF 相当（Motion 略低）。
- **参考文本绑定**是解耦相似实体的关键：加入参考词嵌入后 t-L2/t-IOU/CLIP_ref 改善（0.135/0.755/0.724），但 CLIP_text 略降；定性上可正确把字幕中“doctor”与参考词“man”对齐，去掉后出现实体混淆与面部伪影。
- **WeRoPE 优于 MidRoPE**：时间误差更低（t-L2 0.288 vs 0.300，t-IOU 0.469 vs 0.453），但 CLIP 身份分数略降，存在“时间遵循 vs 身份保真”的权衡；定性上 MidRoPE 无法在短区间（4.58–5.83 s）正确放置主体，而 WeRoPE 可。
- 序列拼接式条件化即可达到与复杂交叉注意力方案相当的保真度，说明无需引入专用编码器。

## 7. 优点

- **架构极简**：以序列拼接替代额外交叉注意力/专用编码器，无新增注意力模块，参数开销可忽略，且天然支持可变参考数量。
- **WeRoPE 设计巧妙**：利用 RoPE 的相对性与线性性，通过中点与边缘频率的加权（含负权重）编码区间长度信息；不重缩放视频 token 频率，因此兼容重叠区间与 MM-DiT 式自注意力条件，规避 ReRoPE 的核心局限；区间内强、区间外平滑衰减，带来自然进出场过渡。
- **数据流水线实用**：多阶段实体抽取—检测—跟踪，利用跟踪 mask 在目标视频帧之外采样参考，形成强增强，防止复制粘贴；裁剪居中避免 RoPE 空间偏置泄漏。
- **基准贡献**：S2VTime 填补了主体到视频生成中“时间戳遵循”评测的空白，且支持开放集实体、可重叠区间与多参考。
- **评测较全面**：定量指标 + 人工用户研究 + 消融 + 定性对比，并额外报告了消融中身份-时间权衡的负面现象，较为诚实。

## 8. 不足与局限

- **时间控制是隐式偏置**：WeRoPE 只改变注意力衰减轮廓，不构成显式约束，作者也承认其导致 CLIP 身份分数下降；区间边界精度与稳定性受区间长度、潜帧数 $T$ 影响。
- **参考数量与重叠场景验证不足**：基准与实验限于至多 2 个参考实体，未定量评测参考数 >2 或时间区间重叠（尽管这是论文强调的优势场景）。
- **基准自建带来的偏差风险**：S2VTime 与训练数据同源流水线，评测工具（Grounding DINO + SAM2）与数据构建一致，可能对自身方法有利；基线仅通过 prompt 模板注入时间，可能低估基线能力。
- **消融不充分**：未定量比较 VAE 拼接 vs 专用编码器（核心主张之一）、索引嵌入的独立贡献、权重 $w_p/w_n$ 敏感性；表 1 与表 3 数值不一致使消融解读困难。
- **数据与骨干信息缺失**：数据集规模、来源、筛选细节（仅在补充材料），基础 DiT 骨干未具名，泛化到其他视频 DiT 未验证。
- **增益幅度有限**：用户研究中与 MAGREF 的 ID/Motion 差异很小（Motion 略低），优势主要体现于时间戳维度。
- **应用限制**：结论中将长视频生成列为未来方向，本文仅验证短片段；时间区间以潜帧归一化表示，跨帧率/长度迁移性未讨论；依赖参考图需带 mask 裁剪，对输入质量与实体可分割性有要求。

（完）
