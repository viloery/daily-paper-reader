---
title: "EVATok: Adaptive Length Video Tokenization for Efficient Visual Autoregressive Generation"
title_zh: EVATok：面向高效视觉自回归生成的自适应长度视频分词
authors: "Xiong, Tianwei, Liew, Jun Hao, Huang, Zilong, Lin, Zhijie, Feng, Jiashi, Liu, Xihui"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Xiong_EVATok_Adaptive_Length_Video_Tokenization_for_Efficient_Visual_Autoregressive_Generation_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 9.0
evidence: 自适应长度视频分词减少生成词元计算并保持重建质量
tldr: 自回归视频生成依赖分词器把像素压缩为离散词元，而传统方法对不同视频片段均匀分配词元，既浪费在静态重复片段，又不足以刻画动态复杂片段。本文提出EVATok框架，为每个视频估计最优词元分配以实现质量与成本的最佳权衡，并设计轻量路由器快速预测。实验表明自适应长度分词能在降低生成计算量的同时保持重建质量。这为高效视觉自回归生成提供了通用分词方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiong-evatok-adaptive-length-video-tokenization-for-efficient-visual-autoregressive-generation-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 617, \"height\": 458}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiong-evatok-adaptive-length-video-tokenization-for-efficient-visual-autoregressive-generation-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 618, \"height\": 461}]"
motivation: 传统视频分词器对不同时序块均匀分配词元，在静态重复片段浪费算力而对复杂动态片段供给不足。
method: 提出EVATok，为每个视频估计最优词元分配并训练轻量路由器实现自适应长度的视频分词。
result: 实验显示自适应词元分配在降低生成计算成本的同时保持甚至改善重建质量。
conclusion: 表明按视频内容动态分配词元是兼顾视频生成效率与质量的有效途径。
---

## Abstract
Autoregressive (AR) video generative models rely on video tokenizers that compress pixels into discrete token sequences. The length of these token sequences is crucial for balancing reconstruction quality against downstream generation computational cost. Traditional video tokenizers apply a uniform token assignment across temporal blocks of different videos, often wasting tokens on simple, static, or repetitive segments while underserving dynamic or complex ones. To address this inefficiency, we introduce **EVATok**, a framework to produce **E**fficient **V**ideo **A**daptive **Tok**enizers. Our framework estimates optimal token assignments for each video to achieve the best quality-cost trade-off, develops lightweight routers for fast prediction of these optimal assignments, and trains adaptive tokenizers that encode videos based on the assignments predicted by routers. We demonstrate that EVATok delivers substantial improvements in efficiency and overall quality for video reconstruction and downstream AR generation. Enhanced by our advanced training recipe that integrates video semantic encoders, EVATok achieves superior reconstruction and state-of-the-art class-to-video generation on UCF-101, with at least 24.4% savings in average token usage compared to the prior state-of-the-art LARP and our fixed-length baseline.

---

## 论文详细总结（自动生成）

# 1. 核心问题与整体含义

- **研究背景**：自回归（AR）视频生成模型依赖视频 tokenizer 将像素压缩为离散 token 序列；token 序列长度直接决定重建质量与下游生成计算成本之间的权衡。
- **核心问题**：现有视频 tokenizer 通常对不同视频、不同时间块采用**固定/均匀 token 分配**。但视频信息密度在样本间和时间上差异很大：静态、简单布局、重复片段被分配过多 token，而动态、复杂布局片段 token 不足，导致效率与保真度同时受损。
- **既有方法不足**：已有自适应视频 tokenizer（如 ElasticTok、AdapTok）多采用阈值搜索或 mini-batch ILP 等启发式分配，容易忽略全局质量-成本最优，且受 batch 组成和固定平均预算约束；此前也缺乏对“每个样本最优 token 分配”的明确定义与估计方法。
- **整体含义**：论文提出 **EVATok**，将“为每个视频寻找最优 token 分配”形式化为可求解的最大代理奖励分配问题，并通过轻量路由器实现快速预测，从而在重建和下游 AR 生成中同时提升效率与质量。其核心主张是：**内容自适应长度视频 tokenization 可以优于固定长度基线，并在显著节省 token 的同时保持甚至提升质量。**

# 2. 方法论

## 2.1 问题设定

- 输入视频按时间下采样 4×，划分为 \(T\) 个因果时间块；每个块 \(t\) 从候选集合 \(K\)（如 \(\{512,256,128,64,32\}\)）中选择 token 数 \(k_t\)，形成分配 \(a=(k_1,\dots,k_T)\)，总长度为 \(L(a)=\sum_t k_t\)。
- 目标是预测每个视频的最优分配 \(a^*\)，以取得最佳质量-成本权衡。

## 2.2 四阶段框架

- **Stage 1：训练代理 tokenizer（Proxy Tokenizer）**
  - 采用 Q-Former 风格的 1D 变长 tokenizer：视频先做时空 patchify 得到 3D 嵌入；根据随机采样的分配 \(a\) 初始化 1D query 序列；通过因果注意力编码并向量量化；解码器用每个时间块首个 1D token 初始化 3D query，重建视频帧。
  - 不使用 tail-token-dropping，以避免被丢弃 token 的额外计算和尾部 query 角色歧义；token 长度在 query 初始化时即确定。
  - 训练损失：\(L_{\text{total}}=L_{\text{vqgan}}+\lambda L_{\text{align}}+\gamma L_{\text{entropy}}\)，默认 \(\lambda=0.7,\gamma=0.02\)。
  - 引入 V-JEPA2-L 视频语义特征做 patch-wise 表征对齐；使用 Transformer PatchGAN 判别器。
- **Stage 2：构建路由器训练数据**
  - 定义代理奖励：\(R_{\text{proxy}}=w_q Q(E_{\text{proxy}},x,a)-w_l L(a)\)，其中 \(Q\) 为重建质量（归一化 LPIPS），\(L(a)\) 为归一化 token 长度，\(w_q,w_l\) 表示质量/成本偏好。
  - 对每个视频暴力搜索所有候选分配，取 \(a^*=\arg\max_a R_{\text{proxy}}\)。
  - 从 WebVid-10M 采样 100k 视频片段，记录各候选分配下的 LPIPS、PSNR、MSE，并生成 \((视频, 最优分配)\) 数据集。
- **Stage 3：训练轻量路由器**
  - 路由器为 ViT-like 架构（ViT-S，约 19.9M 参数），将视频 patchify 后加 [CLS] token，把最优分配预测建模为 \(m^T\) 类分类任务（本文 \(5^4=625\) 类），用交叉熵训练。
  - 推理时一次前向即可预测分配，避免暴力搜索。
- **Stage 4：训练最终自适应 tokenizer**
  - 使用路由器预测的分配从头训练最终 tokenizer，使其在训练和推理时都使用内容自适应分配，缓解代理 tokenizer 和既有变长 tokenizer 的**训练-推理差距**。
  - 可选地使用冻结的 VideoMAE-B 作为语义判别器：提取多层特征并接可训练 1D CNN 头输出真假 logits；避免使用更大的 V-JEPA2 判别器以降低对抗训练不稳定性。
  - 下游 AR 模型为 Llama-like GPT，在变长 token 序列上训练。

# 3. 实验设计

- **数据集/场景**：
  - **UCF-101**：视频重建、class-to-video 生成。
  - **Kinetics-600（K600）**：帧预测。
  - **WebVid-10M**：视频重建验证；另采样 100k 片段用于路由器训练数据构建。
  - 所有实验使用 \(16\times128\times128\) 视频片段；空间下采样 8×、时间下采样 4×，得到 \(4\times16\times16\) 特征。
- **Benchmark 与指标**：
  - 重建：PSNR、LPIPS、rFVD。
  - 生成：gFVD（UCF class-to-video、K600 frame prediction）。
  - 效率：平均重建 token 数（#rTokens）、平均生成 token 数（#gTokens）。
- **对比方法/策略**：
  - 固定均匀分配（Uniform）基线。
  - 最大代理奖励分配（Max-Proxy-Reward）。
  - 路由器分配（Router）。
  - 阈值搜索式自适应分配（类似 ElasticTok 的启发式基线）。
  - 系统级对比：LARP、AdapTok、OmniTokenizer、MAGVIT-v2、MAGVIT、TATS、CogVideo、W.A.L.T、VideoFusion、HPDM 等。
  - 消融：代理 tokenizer vs 最终 tokenizer；是否使用 VideoMAE 语义判别器；是否使用 V-JEPA2 表征对齐；阈值法 vs 最大代理奖励法。
- **主要实验组**：
  - 图 4：WebVid 与 UCF 上的质量-成本权衡曲线，比较 uniform、max-proxy-reward、router。
  - 表 1：WebVid 上最终 tokenizer 验证，比较 proxy/final、是否加 VideoMAE 判别器。
  - 表 2：UCF 上最终 tokenizer 重建与下游 AR 生成。
  - 表 3：系统级 UCF 重建、UCF class-to-video、K600 帧预测对比。
  - 表 4：K600 帧预测效率对比（AdapTok、LARP、EVATok）。
  - 图 5：阈值分配 vs 最大代理奖励 vs 均匀分配。
  - 表 5：视频语义编码器（表征对齐、语义判别器）消融。

# 4. 资源与算力

- 论文**未明确报告 GPU 型号、GPU 数量、训练总时长或能耗**，因此无法据此精确评估算力成本与可复现性。
- 文中可获得的资源相关信息包括：
  - 路由器为 19.9M 参数的 ViT-S。
  - 最终 tokenizer 约 145M 参数；下游生成器约 327M/633M 参数；UCF class-to-video 使用 99M GPT-B。
  - 多个 tokenizer 对比实验训练 400k iterations。
  - 路由器训练数据为 100k WebVid 视频片段。
  - 默认 codebook size 为 16384；UCF/K600 最终 tokenizer 为公平对比使用 8192。
- 结论：算力细节缺失是该论文在可复现性和成本评估上的一个信息缺口。

# 5. 实验数量与充分性

- **实验数量**：至少包含 5 个主表、2 组曲线图（图 4、图 5）及多组系统级对比，覆盖 WebVid、UCF-101、K600 三个数据集，任务包括重建、质量-成本曲线、路由器泛化、训练-推理差距验证、class-to-video 生成、帧预测和语义编码器消融。
- **充分性**：
  - 对核心主张“自适应分配优于固定均匀分配”“路由器可近似最大代理奖励”“最终 tokenizer 优于代理 tokenizer”“语义编码器有益”均有直接实验支撑。
  - 路由器在 WebVid 训练、UCF 未见数据上仍表现接近 max-proxy-reward，说明一定泛化性。
  - 表 1 控制相同训练迭代数（400k），表 2/3 使用相同下游生成设置，表 4 对 K600 帧预测采用相同条件帧生成方式，公平性较好。
- **仍需注意的公平性/客观性问题**：
  - 不同方法的 tokenizer/生成器参数量、token 长度和训练配置并不完全一致，系统级对比存在模型规模差异。
  - 生成实验主要集中于 UCF class-to-video 和 K600 帧预测，WebVid

上主要用于重建验证与路由器训练数据构建，未覆盖开放域文本条件生成、长视频/多镜头生成、跨域零样本生成等场景；因此生成侧泛化性证据仍不完整。此外，论文未报告多次运行的方差、置信区间或显著性检验，也未分析路由器分类准确率与最终质量-成本曲线之间的误差传播；这些会影响结论稳健性的量化判断。消融方面，论文覆盖了代理/最终 tokenizer、VideoMAE 语义判别器、V-JEPA2 表征对齐以及阈值法 vs 最大代理奖励法等关键因素，但缺少对候选集合 \(K\) 大小、时间下采样率、路由器规模、奖励权重 \(w_q,w_l\) 敏感性、路由器类别空间规模等的系统消融；这些超参对质量-成本权衡和部署成本有直接影响。因此，实验整体较系统，但在统计稳健性、超参敏感性和开放域生成泛化方面仍有补充空间。

## 6. 主要结果与发现

- **内容自适应分配优于固定均匀分配**：WebVid 与 UCF 上的质量-成本曲线显示，路由器分配与最大代理奖励分配整体位于均匀分配曲线之上/左上方，说明在相同 token 预算下可提升重建质量，或在相同质量下减少 token 数。
- **路由器可近似暴力搜索的最优分配**：在 WebVid 训练、UCF 未见数据上，路由器分配接近最大代理奖励分配，表明轻量 ViT-S 路由器能够学习视频内容到 token 分配的映射，并以一次前向替代逐样本枚举搜索。
- **最终 tokenizer 缓解训练-推理差距**：表 1 中，使用路由器预测分配从头训练最终 tokenizer 优于直接使用代理 tokenizer，说明训练与推理阶段分配分布一致对变长 tokenizer 很关键；加入 VideoMAE 语义判别器后重建指标进一步改善。
- **下游 AR 生成受益**：UCF class-to-video 与 K600 帧预测中，EVATok 在更少平均生成 token 下取得有竞争力或更优的 gFVD，系统级对比体现出效率-质量权衡优势；但跨方法比较受模型规模、训练配置和 token 预算差异影响，应视为趋势性证据。
- **语义编码器有效但需权衡成本**：V-JEPA2 表征对齐与 VideoMAE 语义判别器对重建/生成有增益，但会引入额外特征提取或对抗训练成本；论文选择较小判别器以降低不稳定性，体现了效果与训练稳定性的折中。
- **质量-成本偏好可调**：通过 \(w_q,w_l\) 改变代理奖励，可在保真度与 token 节省之间移动工作点；这为不同部署预算下的 tokenizer 配置提供了可调接口，但论文对权重敏感性披露有限。

## 7. 局限性与潜在风险

- **代理奖励的代理性**：以归一化 LPIPS 与 token 长度的线性加权作为质量-成本代理，未必完全反映下游 AR 生成质量、运动保真度或语义一致性；权重需人工设定，可能引入偏好偏差。
- **组合搜索与类别空间扩展性**：Stage 2 对每个视频枚举所有候选分配，候选集合或时间块数增大时组合爆炸；路由器将分配预测建模为 \(5^4=625\) 类分类，若时间块数 \(T\) 或候选数 \(K\) 增大，类别数指数增长，需改用因子化/自回归/多标签预测等结构。
- **块间依赖与全局约束**：当前分配以时间块为单位选择 token 数，未显式建模块间运动连续性、场景切换或全局预算约束；路由器一次分类可能输出非全局最优组合。
- **评测范围有限**：实验集中于 \(16\times128\times128\) 短片段和 UCF/K600/WebVid，尚未验证长视频、高分辨率、开放域文本条件生成、实时流式生成等场景；生成侧泛化证据弱于重建侧。
- **效率报告不完整**：缺少 GPU 型号、训练时长、能耗、推理延迟/吞吐和显存占用等系统级数据；路由器虽仅约 19.9M 参数，但变长 tokenizer 与变长 AR 训练的实际实现开销未被充分量化。
- **系统级公平性风险**：与 LARP、AdapTok、OmniTokenizer、MAGVIT-v2 等方法的对比中，tokenizer/生成器参数量、训练数据、token 预算和实现细节不完全一致，结论更适合作为相对趋势而非严格同预算排名。
- **语义判别器的域偏差**：使用冻结 VideoMAE-B 作为语义判别器可能将预训练域先验带入训练，且额外特征提取增加成本；对不同视频域的鲁棒性仍需验证。

## 8. 结论与启示

- **核心贡献**：EVATok 将“为每个视频寻找最优 token 分配”形式化为代理奖励最大化问题，用暴力搜索构建监督数据，再以轻量路由器摊销搜索成本，并通过最终 tokenizer 从头训练消除训练-推理分配差距。其关键不是单一模块，而是“最优分配定义—可求解代理—快速预测—最终适配”的闭环。
- **方法启示**：视频 tokenizer 的序列长度应被视为内容条件变量而非固定超参；质量-成本偏好可通过奖励权重显式调节；轻量路由器加两阶段训练是较实用的自适应 tokenization 范式，可迁移到图像、音频或多模态 tokenization。
- **改进方向**：未来可引入全局预算约束、块间依赖建模、因子化分类或可微/强化学习分配，以缓解组合爆炸；用下游生成感知奖励替代纯重建代理；在长视频、高分辨率和开放域文本条件生成上验证泛化性，并补充算力、延迟、方差和显著性报告。
- **总体评价**：论文问题定义清晰，方法链条完整，实验覆盖重建、质量-成本曲线、路由器泛化、训练-推理差距和下游 AR 生成，较有力地支撑了“内容自适应长度视频 tokenization 可优于固定长度基线”的主张；但算力细节、超参敏感性、长视频扩展性和开放域生成证据仍不足，适合作为该方向的有力基线与可复现研究起点。

（完）
