---
title: "UniComp: Rethinking Video Compression Through Informational Uniqueness"
title_zh: UniComp：从信息独特性重新思考视频压缩
authors: "Yuan, Chao, Chen, Shimin, Lin, Minliang, Qiao, Limeng, Wan, Guanglu, Ma, Lin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Yuan_UniComp_Rethinking_Video_Compression_Through_Informational_Uniqueness_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 7.0
evidence: 以信息独特性驱动视频token压缩，在算力预算下最大化保真度
tldr: 视频token压缩在有限算力预算下易损失表示保真度，现有基于注意力的压缩方法缺乏对冗余的系统度量。本文从信息论视角将视觉压缩建模为最小化保留token与完整token间条件熵的优化问题，并提出信息独特性指标刻画token间内在冗余，据此设计帧组融合、token分配与空间动态压缩三个模块渐进压缩。实验表明该方法在受限计算预算下能更好地保持视频表示的信息保真度，为高效视频token压缩提供了新视角。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yuan-unicomp-rethinking-video-compression-through-informational-uniqueness-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yuan-unicomp-rethinking-video-compression-through-informational-uniqueness-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 960, \"height\": 540}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yuan-unicomp-rethinking-video-compression-through-informational-uniqueness-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yuan-unicomp-rethinking-video-compression-through-informational-uniqueness-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yuan-unicomp-rethinking-video-compression-through-informational-uniqueness-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yuan-unicomp-rethinking-video-compression-through-informational-uniqueness-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yuan-unicomp-rethinking-video-compression-through-informational-uniqueness-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yuan-unicomp-rethinking-video-compression-through-informational-uniqueness-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yuan-unicomp-rethinking-video-compression-through-informational-uniqueness-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 1, \"index\": 9, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yuan-unicomp-rethinking-video-compression-through-informational-uniqueness-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 1, \"index\": 10, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yuan-unicomp-rethinking-video-compression-through-informational-uniqueness-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 2, \"index\": 11, \"width\": 384, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yuan-unicomp-rethinking-video-compression-through-informational-uniqueness-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 2, \"index\": 12, \"width\": 384, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yuan-unicomp-rethinking-video-compression-through-informational-uniqueness-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 384, \"height\": 384}]"
motivation: 现有注意力驱动的视频压缩缺乏对token冗余的度量，算力受限时保真度下降。
method: 以条件熵最小化为目标，用信息独特性指标驱动帧组融合、token分配与空间动态压缩。
result: 在受限计算预算下获得更高的视频表示信息保真度。
conclusion: 为面向效率的视频token压缩提供了信息论视角的新框架。
---

## Abstract
Distinct from attention-based compression methods, this paper presents an information uniqueness driven video compression framework, termed UniComp, which aims to maximize the information fidelity of video representations under constrained computational budgets. Starting from the information-theoretic perspective, we formulate the vision compression as an optimization problem that minimizes conditional entropy (reconstruction error) between retained and full tokens. To achieve this, we introduce the notion of information uniqueness to measure intrinsic redundancy among tokens to link with reconstruction error. Based on uniqueness, we design three modules--Frame Group Fusion, Token Allocation, and Spatial Dynamic Compression--that progressively perform semantic frame grouping, adaptive resource allocation, and fine-grained spatial compression. Extensive experiments demonstrate that UniComp consistently outperforms existing compression methods in preserving essential visual tokens under limited computational budgets, highlighting the pivotal role of information uniqueness in token compression efficacy.

---

## 论文详细总结（自动生成）

# UniComp：从信息独特性重新思考视频压缩 — 论文总结

## 1. 核心问题与整体含义（研究动机与背景）

- **背景瓶颈**：多模态大模型（MLLMs）处理密集视频输入时，计算成本随帧数/Token数急剧膨胀，已成为可扩展性与效率的关键瓶颈。现有视频压缩方法（如 VisionZip、FastV、FastVid、HoliTom、DyCoke 等）虽在冗余建模与时空压缩上取得进展，但绝大多数依赖**注意力分数驱动的“重要性”评分**。
- **现有方法的三大缺陷**：
  1. 注意力显著性易在帧间与 Token 间引入冗余，且忽略细粒度细节；在激进压缩下易丢失关键信息。
  2. 像 FastVid、HoliTom 等方法需调优超过 5 个超参数，部署成本高。
  3. DyCoke、HoliTom 等需修改 LLM 内部注意力层，难以跨架构泛化。
- **核心主张**：视频压缩的本质不在“注意力”，而在“**信息独特性（Information Uniqueness）**”。在受限计算预算下，应优先保留携带**独特且不可替代信息**的帧与 Token，冗余表示可由其他帧/Token 重建或补偿。
- **整体含义**：论文从信息论视角重新形式化视觉 Token 压缩问题，提出一个统一、轻量、即插即用的压缩框架 UniComp，试图在极端压缩下同时保证语义保真度与部署通用性。

## 2. 方法论

### 核心思想
- 将压缩建模为**最小化条件熵** $H(X|S)$（保留集合 $S$ 与全量 Token 集 $X$ 之间的信息损失），并证明其等价于最小化重建误差。
- 定义“信息独特性”以量化 Token 间内在冗余，并推导出**重建误差上界与独特性的理论联系**，从而把“保持独特”作为统一压缩原则。

### 关键公式与算法流程
- **成对独特性**：$u_{ij} = 1 - \frac{x_i^\top x_j}{\|x_i\|\|x_j\|}$（即 1 减去余弦相似度）。
- **Token 独特性**：$U_i = 1 - \frac{1}{N}\sum_{j=1}^{N}\frac{x_i^\top x_j}{\|x_i\|\|x_j\|}$（与所有 Token 的平均独特性）。
- **优化目标**：$S^* = \arg\min_{S\subset X, |S|=K} H(X|S)$。
- **信息损失→重建误差**：假设 Token 特征服从各向同性高斯分布，则 $\arg\min H(X|S) = \arg\min E(S)$，其中 $E(S)=\sum_{j\in X}\|x_j-\hat{x}_j\|^2$。
- **独特性上界**：$E(S) \le 2\sum_{j\in X}\min_{i\in S} u_{ij}$，将重建误差与独特性显式挂钩，自然导出基于独特性的贪心选择策略。

### 三个协同模块（统一原则：Keep Unique）
1. **Frame Group Fusion（FGF，帧组融合）**：
   - 先对每帧 Token 做平均池化得到全局帧特征 $\hat{f}_t$。
   - 顺序扫描帧序列：若当前帧与当前组代表帧 $f_r$ 的独特性 $u(f_t,f_r) < U_f$，则视为语义冗余并入同组；否则新建组。
   - 每组通过均值池化融合为代表特征 $\tilde{f}_k$，实现结构化时序压缩。
2. **Token Allocation（TA，Token 分配）**：
   - 基于全局帧独特性 $U_t = 1 - \frac{1}{K_f}\sum_s \frac{\tilde{f}_t^\top \tilde{f}_s}{\|\tilde{f}_t\|\|\tilde{f}_s\|}$。
   - 归一化并乘以 $\sqrt{K_f}$ 放大差异，再经 softmax 得到每帧 Token 预算 $K_t = \lfloor \frac{e^{U_t}}{\sum_s e^{U_s}}\cdot \text{TOKEN}_{\max}\rceil$。
   - 对超出帧 Token 上限的浪费预算进行再分配，并加入**换行 Token** 隔离帧间信息。
3. **Spatial Dynamic Compression（SDC，空间动态压缩）**：
   - 使用 ViT 最后一层注意力的 **Keys** 计算 Token 独特性（维度低、表征好）。
   - 按独特性降序贪心选择代表 Token；若 $u_{ij}^{(t)} < U_c$ 则认为冗余，执行**邻居 Token 融合**：$x_i^{(t)} \leftarrow \frac{1}{2}\big(x_i^{(t)} + \frac{1}{|N_i^{(t)}|}\sum_{j\in N_i^{(t)}} x_j^{(t)}\big)$。
   - 实现上用**矩阵级并行**优化，整体复杂度降低约 **20×** 且无性能损失；最终保留 Token 按原始 Token 顺序输入 LLM。

### 超参数
- 仅两个超参数：$U_f = 0.005$（帧级）、$U_c = 0.2$（Token 级），所有模型/实验共享默认设置，无需逐模型调参。

## 3. 实验设计

- **数据集 / Benchmark**：四个长视频理解基准——**LongVideoBench、EgoSchema、MLVU、VideoMME**，覆盖时序推理、因果理解、多步事件推理等场景。
- **基座模型**：**LLaVA-OneVision-7B**（主实验）、**LLaVA-Video-7B**、**Eagle2.5**（长视频 SOTA 模型，用于验证可扩展性与跨架构泛化）。
- **对比方法（均为 training-free 压缩基线）**：FastV、PDrop、DyCoke、VisionZip、PruneVid、FastVid、HoliTom，均使用官方代码与推荐超参数。
- **实验设置**：
  - 32 帧输入 × 25%/20%/15%/10% 四种保留比例（Table 1）。
  - 大帧数输入：128/256/320 帧压缩到 6272 Token 上限（Table 2）。
  - LLaVA-Video-7B 上的短/长设置对比（Table 3）。
  - 消融实验：模块级（FGF/TA/SDC，32 帧与 320 帧，Table 4）、设计级（Table 5）。
  - 超参数敏感性分析（Fig. 6）、效率分析（TTFT，Fig. 5）、可视化对比（Fig. 1/2）。
- **评估工具**：统一使用 **Lmms-Eval** 框架。

## 4. 资源与算力

- 文中明确提到：**所有实验在 H800 GPU 上使用 Lmms-Eval 评估**。
- **未明确说明 GPU 数量与具体训练/推理时长**；由于 UniComp 是 training-free 方法，不涉及训练过程，因此无训练算力开销描述。
- 效率方面给出推理侧指标：在 320 帧、10% 保留率下实现 **4.15× 的 Time-To-First-Token（TTFT）加速**。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 主对比：4 个保留比例 × 多方法 × 4 个 benchmark（Table 1）；3 种帧数设置 × 4 方法 × 4 benchmark（Table 2）；LLaVA-Video-7B 上 4 组设置（Table 3）。
  - 消融：模块级 2 组设置（32 帧 / 320 帧，Table 4）；设计级 8 组变体（Table 5）。
  - 分析类：超参数分析（2 个超参数 × 4 benchmark）、效率分析（4 种帧数下的 TTFT 分解）、多组可视化。
- **充分性**：整体较为充分——覆盖多个基座模型、多个 benchmark、多种压缩比例与帧数规模，并有模块/设计两级消融与超参数敏感性分析。
- **客观性与公平性**：
  - 对比方法均使用官方代码与推荐超参数，评估统一走 Lmms-Eval，横向比较基本公平。
  - 表中部分方法在个别 benchmark 上结果缺失（用“-”表示），略微影响完全对齐比较。
  - Eagle2.5 的详细结果放在补充材料，正文仅作简要说明。

## 6. 主要结论与发现

- **全面超越 SOTA**：在所有保留比例下平均准确率最高——25% 保留率达 60.78%（超 FastV 2.18 点）；20% 达 60.48%（超 VisionZip 1.2 点）；10% 达 59.80%（超 HoliTom 0.9 点）。
- **甚至超过未压缩基线**：在多种设置下 UniComp 压缩后性能可超过全 Token 未压缩基线（如 25% 保留率下 Avg. 60.78 vs. Vanilla 59.95）。
- **长视频可扩展性**：320 帧输入、固定 6272 Token 预算下，平均准确率 62.45%，超次优方法 1.02%，相比未压缩基线提升 2.5%；而 FastVid/VisionZip 随帧数增加性能快速下降。
- **跨架构泛化**：在 LLaVA-Video-7B 与 Eagle2.5 上使用同一组超参数仍取得领先结果。
- **效率优势**：最高 4.15× TTFT 加速；矩阵级并行优化使 SDC 复杂度降低约 20×。
- **消融验证**：FGF 融合优于仅保留首帧；TA 自适应分配优于均匀分配；SDC 的独特性选择+邻居融合优于注意力 Top-k 与纯 Top-k 选择；禁用融合或打乱原始 Token 顺序均导致性能下降。

## 7. 优点

- **理论支撑清晰**：从条件熵最小化出发，推导出重建误差上界与独特性的显式联系，为压缩提供信息论依据，而非纯启发式。
- **统一框架**：FGF（时序）、TA（全局分配）、SDC（空间）三模块统一在“Keep Unique”原则下，覆盖时间、空间、全局三个维度。
- **工程友好**：即插即用、仅两个超参数、无需修改 LLM 内部注意力层，跨 ViT/LLM 架构泛化性好。
- **实现优化**：矩阵级并行将 SDC 复杂度降低约 20×，兼顾效果与效率。
- **实验较全面**：多模型、多 benchmark、多压缩比例、多帧数规模，并附模块/设计消融与超参数鲁棒性分析。
- **“压缩后反超未压缩”的现象**：表明独特性筛选不仅保留信息，还能过滤冗余 Token、提升表示效率。
- **细节考虑周到**：浪费预算再分配、换行 Token 隔离帧间信息等工程细节增强了实用性。

## 8. 不足与局限

- **理论假设偏强**：条件熵→重建误差的等价性依赖“Token 特征服从各向同性高斯分布”的假设，实际特征分布未必满足，上界的紧致性未充分验证。
- **算力信息不完整**：仅提及 H800 GPU，未说明数量与时长，复现与成本评估受限。
- **帧组融合的顺序敏感性**：FGF 采用顺序扫描 + 与组首帧比较的策略，可能对帧顺序与代表帧选择敏感，未讨论乱序/非均匀采样场景。
- **架构依赖**：SDC 依赖 ViT 最后一层注意力的 Keys，对不提供该接口或使用不同视觉编码器的模型适配性需额外验证。
- **对比范围有限**：仅与 training-free 压缩方法对比，未与 training-time 压缩方法（如 LongVU、Chat-UniVi、LLaMA-VID 等）直接比较；部分表格存在结果缺失（“-”）。
- **模型覆盖有限**：主要在 LLaVA 系列与 Eagle2.5 上验证，更大规模或不同族系 MLLM 的泛化性证据不足。
- **极端场景验证不足**：320 帧是正文最大输入，对小时级超长视频、极低保留率（如 <5%）的系统性评估不足（Fig. 1 虽展示 5% 保留的可视化，但未给出量化基准）。
- **超参数虽少但非零调参**：$U_c$ 的轻微调优仍可带来额外收益，说明默认设置并非对所有 benchmark 最优。

（完）
