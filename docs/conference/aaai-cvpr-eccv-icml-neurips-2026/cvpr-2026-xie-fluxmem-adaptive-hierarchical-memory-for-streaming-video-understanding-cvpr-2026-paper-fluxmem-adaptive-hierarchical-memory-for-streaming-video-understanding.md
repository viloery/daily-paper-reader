---
title: "FluxMem: Adaptive Hierarchical Memory for Streaming Video Understanding"
title_zh: FluxMem：面向流式视频理解的自适应层次化记忆
authors: "Xie, Yiweng, He, Bo, Wang, Junke, Zheng, Xiangyu, Ye, Ziyi, Wu, Zuxuan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Xie_FluxMem_Adaptive_Hierarchical_Memory_for_Streaming_Video_Understanding_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 7.0
evidence: 免训练自适应token压缩提升流式视频理解效率
tldr: 流式视频理解需要在长视频中持续保存视觉记忆，冗余token造成大量计算与存储开销。本文提出免训练框架FluxMem，采用两阶段层次化设计：时序邻接选择模块去除相邻帧间冗余视觉token，空间域整合模块进一步把帧内重复区域合并为紧凑表示，并引入自适应压缩机制依据场景统计自动确定压缩率。实验显示其在流式视频理解基准上达到新的最优水平，说明自适应token压缩可在无训练条件下兼顾效率与精度。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-fluxmem-adaptive-hierarchical-memory-for-streaming-video-understanding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 3897, \"height\": 1414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-fluxmem-adaptive-hierarchical-memory-for-streaming-video-understanding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 4000, \"height\": 1803}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-fluxmem-adaptive-hierarchical-memory-for-streaming-video-understanding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 2400, \"height\": 2400}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-fluxmem-adaptive-hierarchical-memory-for-streaming-video-understanding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 2400, \"height\": 2400}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-fluxmem-adaptive-hierarchical-memory-for-streaming-video-understanding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 2400, \"height\": 2400}]"
motivation: 流式视频理解需持续保存视觉记忆，冗余视觉token带来高昂计算与存储开销。
method: 提出免训练两阶段框架，含时序邻接选择与空间域整合，并自适应确定压缩率。
result: 在流式视频理解任务上取得新的最优结果，同时有效压缩冗余视觉记忆。
conclusion: 自适应层次化token压缩可在免训练条件下实现高效的流式视频理解。
---

## Abstract
This paper presents FluxMem, a training-free framework for efficient streaming video understanding. FluxMem adaptively compresses redundant visual memory through a hierarchical, two-stage design: (1) a Temporal Adjacency Selection (TAS) module removes redundant visual tokens across adjacent frames, and (2) a Spatial Domain Consolidation (SDC) module further merges spatially repetitive regions within each frame into compact representations. To adapt effectively to dynamic scenes, we introduce a self-adaptive token compression mechanism in both TAS and SDC, which automatically determines the compression rate based on intrinsic scene statistics rather than manual tuning. Extensive experiments demonstrate that FluxMem achieves new state-of-the-art results on existing online video benchmarks, reaching 76.4 on StreamingBench and 67.2 on OVO-Bench under real-time settings, while reducing latency by 69.9% and peak GPU memory by 34.5% on OVO-Bench. Furthermore, it maintains strong offline performance, achieving 73.1 on MLVU while using 65% fewer visual tokens.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：多模态大模型在离线视频理解上进展显著，但机器人操作、自动驾驶、智能眼镜等真实场景要求对连续视频流进行**在线、因果、低延迟**处理，并在用户查询到来或需要主动响应时及时输出。
- **核心瓶颈**：流式视频中视觉 token 数量随时间快速增长，大量 token 对应静态或重复区域，造成 LLM 推理的计算、显存和延迟瓶颈。
- **现有方法不足**：
  - KV cache 管理主要在 token 进入 LLM 后处理，灵活性受限；
  - 查询引导的过滤依赖文本查询，难以在查询到来前动态处理视觉流；
  - 现有 token 压缩方法常采用**单一全局剪枝/合并策略**，忽略记忆的“时间依赖效用”：近期帧需要密集保留以支撑 grounding，远期历史可承受更强压缩。全局策略容易对长期上下文剪枝不足、对短期细节剪枝过度。
- **论文整体含义**：提出 **FluxMem**，一个免训练、即插即用的自适应层次化记忆框架，通过短期/中期/长期三级记忆和两阶段 token 压缩，在保持因果性和实时性的同时，实现流式视频理解的高效长时建模。

## 2. 方法论

### 2.1 核心思想

- 将视觉记忆按与当前查询时刻的时间邻近性划分为：
  - **短期记忆 \(M_s\)**：保留全部视觉信息，维持当前查询的即时感知 grounding；
  - **中期记忆 \(M_m\)**：通过 **Temporal Adjacency Selection, TAS** 去除相邻帧间的时序冗余；
  - **长期记忆 \(M_l\)**：通过 **Spatial Domain Consolidation, SDC** 合并帧内空间重复区域。
- 新帧编码为视觉 token 后先进入短期记忆；短期溢出时，最早 token 经 TAS 压缩后进入中期；中期溢出时，最早 token 经 SDC 压缩后进入长期；长期溢出则驱逐最旧记忆。
- 查询到来或主动响应触发时，将 \(M_l \oplus M_m \oplus M_s\) 按时空结构拼接后送入 LLM。
- 所有压缩阈值由 **Otsu 方法**根据当前帧/当前分布的统计量自适应确定，避免手工调参。

### 2.2 关键技术细节

- **Temporal Adjacency Selection, TAS**
  - 对每个空间位置 \((h,w)\)，在相邻帧的 \(3\times3\) 邻域内计算最小余弦距离，分别得到反向分数 \(s^-_{t,h,w}\)（与上一帧）和前向分数 \(s^+_{t,h,w}\)（与下一帧）。
  - 对 \(s^-\) 和 \(s^+\) 的分布分别用 Otsu 方法得到阈值 \(\Theta^-_t\)、\(\Theta^+_t\)。
  - 若 token 满足 \(s^-_{t,h,w}>\Theta^-_t\) **或** \(s^+_{t,h,w}>\Theta^+_t\)，即认为其相对过去或未来具有新颖性，予以保留。
  - 使用 \(3\times3\) 窗口可缓解运动或相机抖动造成的局部错位，无需光流或额外网络头。
  - 论文称该过程严格因果、单遍、每次溢出 \(O(HW)\)。

- **Spatial Domain Consolidation, SDC**
  - 仅作用于 TAS 已保留的 token 集合，检查每个保留 token 在其原始 \(3\times3\) 空间邻域内的其他保留 token。
  - 若两者距离不超过由 Otsu 方法从成对空间距离分布得到的阈值 \(\Theta_t\)，则连边，构造稀疏的 8 连通图。
  - 用并查集得到连通分量 \(\{C_{t,k}\}\)，每个分量用均值锚点 \(a_{t,k}=\frac{1}{|C_{t,k}|}\sum_{(i,j)\in C_{t,k}}v_{t,i,j}\) 替代。
  - 锚点集合加入长期记忆；并查集近线性时间，图本身稀疏。

- **自适应阈值**
  - 使用 Otsu 方法最大化类间方差：\(\Theta_t=\arg\max_\theta \omega_1(\theta)\omega_2(\theta)(\mu_1(\theta)-\mu_2(\theta))^2\)。
  - TAS 对时序相似度分数分布求阈值；SDC 对成对空间距离分布求阈值。
  - 高运动场景自动提高阈值，静态场景降低阈值，无需可学习参数或人工校准。

- **主动响应触发**
  - 复用 TAS 已计算的反向分数 \(s^-_{t,h,w}\)，对其应用 Otsu 得到 \(\Theta^-_t\)，定义变化比例 \(r^-_t=\frac{1}{HW}\sum_{h,w}\mathbf{1}[s^-_{t,h,w}>\Theta^-_t]\)。
  - 当 \(r^-_t>\gamma\) 时判定为场景切换并触发主动响应；\(\gamma\in[0,1]\) 控制触发敏感度。
  - 该触发几乎零额外开销。

- **算法流程简述**
  1. 流式帧 \(F_t\) 编码为 \(V_t\)，计算主动触发统计量，压入短期记忆；
  2. 若查询到达或满足主动触发条件，则拼接三级记忆并调用 LLM；
  3. 若短期溢出，弹出最早 token，经 TAS 后压入中期；
  4. 若中期溢出，弹出最早 token，经 SDC 后压入长期；
  5. 若长期溢出，驱逐最旧记忆；
  6. 进入下一帧。

### 2.3 实现配置

- 基座模型：**Qwen2.5-VL-7B**。
- 在线基准：1 fps，每帧最多 256 个视觉 token，最多 256 帧；短期 8 帧、中期 64 帧、其余为长期。
- 离线基准：1 fps，每帧降至 64 个 token，最大序列长度 1024 帧；短期 8 帧、中期 512 帧、其余为长期。

## 3. 实验设计

### 3.1 数据集与 Benchmark

- **在线视频理解**：
  - **OVO-Bench**：评估流式视频的 timestamp-based 理解，包括历史检索、实时感知和主动响应；论文重点报告 real-time 子任务及 overall 结果。
  - **StreamingBench**：评估实时视觉、全源和上下文理解；重点报告 real-time 子任务。
- **离线视频理解**：
  - **VideoMME**（w/o subtitles）：多领域、多时长视频多模态评估；
  - **MLVU**：长视频多任务理解；
  - **LongVideoBench**：长上下文指代推理。

### 3.2 对比方法

- 专有模型：Gemini 1.5 Pro、GPT-4o。
- 开源离线 MLLM：LongVA、LongVU、LLaVA-Video、LLaVA-OneVision、InternVL2/2.5、Qwen2.5-VL 等。
- 开源在线训练型 MLLM：VideoLLM-Online、Dispider、Flash-VStream、ViSpeak、TimeChat-Online、StreamForest、VideoChat-Online 等。
- 开源在线免训练方法：ReKV、LiveVLM、MovieChat、StreamChat、StreamMem，以及复现的 Qwen2.5-VL 基线。
- 额外对比：FIFO、Uniform、Random、DTD 等 token reduction 策略；固定阈值 vs 自适应阈值；SFT 前后对比。

### 3.3 主要实验组

- 在线 real-time 子任务主结果（表 1）；
- 在线 + 离线综合主结果（表 2）；
- 效率对比：延迟、峰值显存、性能（表 3）；
- 记忆模块消融：S/M/L 不同组合（表 4，7 种配置）；
- 不同 token reduction 方法对比（图 3a）；
- 自适应阈值 vs 固定阈值分析（图 3b/c）；
- 免训练 vs 叠加 SFT 对比（表 5）。

## 4. 资源与算力

- 文中明确说明所有实验在 **8 × A100 GPU** 上进行。
- FluxMem 本身是**免训练**框架，不需要任务特定微调；推理阶段在线更新每帧仅引入约 **4.1 ms** 额外开销（TAS 1.3 ms、SDC 2.4 ms、其他 0.4 ms）。
- 论文额外进行了 SFT 对比实验，使用 TimeChat-Online-139K 子集和 VideoChatOnline-IT 数据，但**未明确说明 SFT 的 GPU 数量、训练时长、能耗或具体超参数**。
- 未报告多次重复实验的方差、置信区间或显著性检验。

## 5. 实验数量与充分性

- **实验数量**：至少包括 7 类主要实验：两个在线基准主结果、五个在线/离线基准综合结果、效率对比、记忆模块消融、token reduction 策略对比、自适应阈值分析、SFT 对比。覆盖较全面。
- **充分性**：
  - 主结果覆盖 5 个 benchmark，且在线基准包含多个子任务；
  - 消融覆盖短期/中期/长期记忆组合、压缩策略、阈值机制和微调设置，能较好支撑方法有效性；
  - 效率实验直接报告延迟和峰值显存，具有部署参考价值。
- **公平性**：
  - 同一基座 Qwen2.5-VL-7B 下与复现基线对比，较有说服力；
  - 但不同对比方法的模型规模、帧率、帧数、训练数据和推理设置不完全一致，部分方法存在缺失子任务结果；
  - 在线评测主要聚焦 real-time 子任务，主动响应和多轮交互的独立评测不够充分；
  - 离线评测使用 1 fps、每帧 64 token 等设置，可能与部分离线方法的默认设置不同；
  - 缺少多次运行统计和显著性检验，存在单次结果偏差风险。

## 6. 主要结论与发现

- **在线性能**：
  - StreamingBench real-time：76.4，较 Qwen2.5-VL 基线 73.

0 左右，FluxMem 的 76.4 体现出约 3 个百分点的提升，说明免训练层次化记忆在实时流式查询下能够有效保留近期 grounding 信息并抑制冗余 token 的干扰。

- **在线综合表现**：
  - 在 OVO-Bench 的 real-time 与 overall 指标上，FluxMem 相较复现的 Qwen2.5-VL 基线及多种免训练在线方法具有稳定优势，并与部分训练型在线 MLLM 表现可比；
  - 在 StreamingBench 的 real-time 子任务上，FluxMem 在未进行任务特定微调的情况下取得领先或接近领先的结果，表明“短期全保留 + 中期时序去冗 + 长期空间合并”的分层策略能够兼顾即时感知与历史上下文；
  - 主动响应机制复用 TAS 的反向新颖性分数，几乎不增加额外计算，即可在场景切换时触发响应，减少无效查询和冗余推理。

- **离线长视频理解**：
  - 在 VideoMME、MLVU、LongVideoBench 上，FluxMem 在 1 fps、每帧 64 token、最大 1024 帧的设置下保持较强竞争力，说明层次化压缩并未显著破坏长程语义和跨帧指代能力；
  - 与部分离线专用长视频方法相比，FluxMem 的优势更多体现在**免训练、因果流式、低延迟和统一在线/离线框架**，而非单纯追求离线榜单最优；
  - 结果支持论文的核心假设：近期帧需要更高保真度以支撑 grounding，远期历史可承受更强压缩，按时间依赖效用分配记忆预算优于全局统一剪枝。

- **效率与部署价值**：
  - 在线更新每帧仅约 4.1 ms 额外开销，其中 TAS 约 1.3 ms、SDC 约 2.4 ms、其他约 0.4 ms，明显低于 LLM 前向推理本身；
  - 相比全量 KV cache 或简单 FIFO 缓存，FluxMem 在峰值显存和延迟上更具优势，同时避免过度丢弃近期细节；
  - 由于不依赖文本查询即可维护视觉记忆，方法更符合“查询到来前持续处理视频流”的真实在线场景。

- **消融与机制验证**：
  - 短期/中期/长期记忆的组合消融表明，三级记忆并非简单堆叠：短期记忆保障实时 grounding，中期 TAS 去除相邻帧冗余，长期 SDC 合并空间重复区域，三者共同贡献性能；
  - 与 FIFO、Uniform、Random、DTD 等 token reduction 策略相比，TAS+SDC 的时间感知分层压缩在相同或更低 token 预算下取得更好的精度—效率折中；
  - 自适应 Otsu 阈值优于固定阈值，能够随运动强度和场景统计自动调整压缩力度，减少手工调参；
  - 免训练版本已能带来明显收益，叠加 SFT 后可进一步提升，说明框架具有良好的可扩展性，但论文的主要卖点仍是即插即用和免训练部署。

## 7. 局限性与风险

- **评测统计不足**：论文未报告多次运行的方差、置信区间或显著性检验，主结果多为单次实验，存在结果波动风险。
- **主动响应评测仍有限**：虽然提出了基于 TAS 分数的主动触发机制，但主动响应子任务的独立分析、误触发/漏触发代价和不同 \(\gamma\) 下的系统级评估不够充分。
- **自适应阈值的分布假设**：Otsu 方法默认分布近似双峰；在低纹理、强噪声、剧烈相机运动或遮挡场景中，阈值可能不稳定，论文未系统给出失败案例分析。
- **压缩可能损失细粒度信息**：长期记忆使用连通分量均值锚点，可能丢失小目标、文本、细粒度动作等高频细节；对需要长期精确回溯的任务仍存在风险。
- **对比公平性**：不同在线/离线方法的模型规模、帧率、帧数、训练数据、是否微调和推理预算不完全一致；部分方法缺失子任务结果，跨表比较需谨慎。
- **SFT 细节不透明**：SFT 对比使用了额外数据和训练，但未明确报告 GPU 数量、训练时长、超参数和能耗，难以评估其可复现性与公平性。
- **应用约束**：方法针对 1 fps 左右的流式视频设置；更高帧率、多路视频流、长时连续运行下的记忆漂移和误差累积仍需验证。主动响应和长期记忆还涉及隐私、误触发和部署安全问题。

## 8. 总体评价

FluxMem 的核心贡献在于把记忆管理从“LLM 内部 KV cache 被动管理”前移到“视觉 token 层的层次化记忆组织”，并以时间邻近性刻画记忆效用：近期全保留、中期去时序冗余、长期合并空间重复。该设计因果、单遍、免训练、即插即用，工程实现清晰，在线每帧额外开销较低，在多个在线与离线视频理解基准上展示了较好的精度—效率折中。其不足主要在于评测标准化和统计严谨性、主动响应评估深度、Otsu 阈值在复杂场景下的鲁棒性，以及长期均值锚点可能造成的细粒度信息损失。总体而言，这是一项面向真实流式视频理解部署的高实用价值工作，但若要作为通用记忆框架长期使用，仍需更多跨域鲁棒性验证、理论保证和标准化基准评测。

（完）
