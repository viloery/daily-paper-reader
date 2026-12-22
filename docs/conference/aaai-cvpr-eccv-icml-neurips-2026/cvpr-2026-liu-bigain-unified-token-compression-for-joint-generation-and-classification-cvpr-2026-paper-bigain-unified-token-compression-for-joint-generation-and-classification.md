---
title: "BiGain: Unified Token Compression for Joint Generation and Classification"
title_zh: BiGain：面向联合生成与分类的统一Token压缩
authors: "Liu, Jiacheng, Tang, Shengkun, Cui, Jiacheng, Xu, Dongkuan, Shen, Zhiqiang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_BiGain_Unified_Token_Compression_for_Joint_Generation_and_Classification_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 7.0
evidence: 免训练的token压缩，在减少计算的同时保持生成质量
tldr: 扩散模型的token合并与下采样加速通常只关注生成质量，却忽视模型本身的判别能力。本文提出BiGain，一种免训练、即插即用的统一token压缩框架，通过频域分离把细节与全局语义解耦，并设计两个频域感知算子分别服务生成保真与分类效用。实验表明该框架在显著降低计算的同时保持生成质量并明显提升分类表现，为加速生成模型提供了兼顾生成与理解的压缩思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-bigain-unified-token-compression-for-joint-generation-and-classification-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 456, \"height\": 428}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-bigain-unified-token-compression-for-joint-generation-and-classification-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 444, \"height\": 428}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-bigain-unified-token-compression-for-joint-generation-and-classification-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 444, \"height\": 422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-bigain-unified-token-compression-for-joint-generation-and-classification-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 490, \"height\": 416}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-bigain-unified-token-compression-for-joint-generation-and-classification-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 417, \"height\": 412}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-bigain-unified-token-compression-for-joint-generation-and-classification-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 436, \"height\": 424}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-bigain-unified-token-compression-for-joint-generation-and-classification-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 598, \"height\": 598}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-bigain-unified-token-compression-for-joint-generation-and-classification-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 598, \"height\": 598}]"
motivation: 现有扩散模型加速中的token合并或下采样只优化生成质量，忽略了模型的潜在判别能力。
method: 提出免训练即插即用的BiGain框架，借助频域分离与两个频域感知算子实现兼顾生成与分类的统一token压缩。
result: 在加速扩散模型中既保持了生成质量，又显著提升了分类准确率。
conclusion: 表明频域感知的token压缩可同时服务生成保真与判别效用，拓展了加速压缩的目标维度。
---

## Abstract
Acceleration methods for diffusion models (e.g., token merging or downsampling) typically optimize for synthesis quality under reduced compute, yet they often ignore the model's latent discriminative capacity. We revisit token compression with a joint objective and present **BiGain**, a training-free, plug-and-play framework that preserves generation quality while markedly improving classification in accelerated diffusion models. Our key insight is frequency separation: mapping feature-space signals into a frequency-aware representation disentangles fine detail from global semantics, enabling compression that respects both generative fidelity and discriminative utility. BiGain reflects this principle with two frequency-aware operators: (1) *Laplacian-gated token merging*, which encourages merges among spectrally smooth tokens while discouraging merges of high-contrast tokens, thereby retaining edges and textures; and (2) *Interpolate-Extrapolate KV Downsampling*, which downsamples keys/values via a controllable interextrapolation between nearest and average pooling while keeping queries intact, thereby conserving attention precision without retraining. Across DiT- and U-Net-based backbones and multiple datasets of ImageNet-1K, ImageNet-100, Oxford-IIIT Pets, and COCO-2017, our proposed operators consistently improve the speed-accuracy trade-off for diffusion-based classification, while maintaining, sometimes even enhancing generation quality under comparable acceleration. For instance, on ImageNet-1K, with 70% token merging ratio on Stable Diffusion 2.0, BiGain increases classification accuracy by 7.15% while also improving FID for generation by 0.34 (1.85%). Our comprehensive analyses indicate that balanced spectral retention, preserving high-frequency detail alongside low/mid-frequency semantic content is a reliable design rule for token compression in diffusion models. To our knowledge, BiGain is the first framework to jointly study and advance both generation and classification under accelerated diffusion, supporting lower-cost deployment of dual-purpose generative systems.

---

## 论文详细总结（自动生成）

# BiGain：面向联合生成与分类的统一 Token 压缩 — 论文总结

## 1. 核心问题与整体含义

- **背景**：扩散模型（DDPM、DDIM、DPM-Solver、Stable Diffusion、DiT 等）采样计算开销大，因此出现了大量免训练的 token 压缩加速方法（如 ToMe、ToDo、TokenLearner、ToMeSD、DiP-GO 等）。
- **被忽视的问题**：这些加速方法几乎只以**生成/合成保真度**（FID、感知质量）为优化目标，忽略了同一骨干网络本身的**判别能力**（扩散分类器、线性探针、特征蒸馏、label-conditioned 似然分类）。
- **关键观察**：实验显示，对生成"几乎无损"的压缩，会让分类准确率大幅崩塌；且分类对压缩的敏感度**比生成更高、更早出现**（例如 COCO-2017 上极端稀疏时分类近乎崩溃）。
- **核心矛盾**：朴素压缩倾向于删除识别所依赖的结构（边缘/纹理线索、小物体、高对比度边界），即使全局外观"看起来完整"，也造成"**看着好 ≠ 分类好**"的差距。
- **论文主张**：将 token 压缩重新表述为一个**双目标优化问题**，同时保障生成保真度与判别效用；据作者称，这是**首个在扩散加速场景下联合研究并同时提升生成与分类的框架**，面向"双用途"生成系统的低成本部署。

## 2. 方法论

### 2.1 核心思想：频率分离 / 平衡频谱保留
- 将中间特征的信号映射到**频率感知表示**，把**高频细节**（边缘、细纹理）与**低/中频内容**（形状、布局、全局语义）解耦。
- 设计规则：**balanced spectral retention**——保留支撑识别的高频成分，同时维持支撑连贯生成的低/中频带。

### 2.2 基础设定（形式化）
- 扩散前向：$x_t=\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\epsilon$；去噪器 $\epsilon_\theta(x_t,c,t)$ 训练为噪声预测。
- **扩散分类器决策规则**：对所有类别共享蒙特卡洛采样 $(t_s,\epsilon_s)$，计算 $\ell(x,c;t_s,\epsilon_s)=\|\epsilon_s-\epsilon_\theta(x_{t_s},c,t_s)\|_2^2$，类分数 $\hat L(x,c)=\frac1S\sum_s\ell$，预测 $\hat y=\arg\min_c \hat L(x,c)$。
- 大规模类别时使用**自适应分阶段剪枝（staged pruning）**：$N_{stages}$ 轮，累积预算 $(T_1,\dots)$ 与保留数 $(K_1,\dots)$，每阶段只保留分数最低的 $K_i$ 类，最终 argmin 不变。
- **形状保持的 token 缩减**：$M\in\mathbb R^{N'\times N}$，必要时配 $U\in\mathbb R^{N\times N'}$ 做 unmerge，使输出长度仍为 $N$。
- 所有算子**timestep-local、给定 X 确定性、不使用跨时间步缓存**——这是与扩散分类器兼容的关键（保证各类别接收相同压缩调度，配对差分估计仍有效）。

### 2.3 算子一：Laplacian-Gated Token Merging (L-GTM)
- 将 $X\in\mathbb R^{N\times d}$ reshape 为 $H\times W\times C$，用**空间拉普拉斯核**（$\begin{bmatrix}0&1&0\\1&-4&1\\0&1&0\end{bmatrix}$）卷积，通道聚合（mean 或 $\ell_2$）得每位置频率幅值 $F\in\mathbb R^{H\times W}$。
- **门控合并**：在每个网格/stride 中，$F$ 值最低的 token 作为**destination**（低频锚点），其余作为**source**；再做**全局二部匹配**，选 top $r\%$ 最相似的 source–destination 对，等权平均合并。
- 效果：鼓励在频谱平滑区合并，抑制高对比度 token 被合并，从而保留边缘与纹理。
- **不改动** DiT 的 class token、U-Net cross-attention 的 time/text conditioning token；架构无关、免训练。
- **快速变体**：
  - *Cached Assignment Merge*：在 U-Net 最高分辨率阶段（下采样 2 个 Transformer block、上采样 3 个），只算一次 merge/unmerge 映射并在该阶段复用。
  - *Adaptive Block Merging (ABM)*：按 $s\times s$ 块聚合，若块内 $\phi(t)=\max_{(i,j)\in t}F_{ij}<\tau$（$\tau$ 为 $F$ 的分位数）则整块平均池化，否则原样保留；无需逐 token 匹配。

### 2.4 算子二：Interpolate–Extrapolate KV-Downsampling (IE-KVD)
- 保持 **Q 全分辨率**（维持定位/对齐精度与判别线索），仅对 K、V 做步长 $s$ 的下采样。
- 每位置的可控插值/外推：$D_{\alpha,s}(Z)[i]=\alpha Z[\text{nearest}(i)]+(1-\alpha)\frac{1}{|N_s(i)|}\sum_{j\in N_s(i)}Z[j]$，$\tilde K=D_{\alpha,s}(K)$、$\tilde V=D_{\alpha,s}(V)$。
- 注意力复杂度从 $O(N^2d)$ 降为 $O(N\tilde N d)$，输出长度仍为 $N$。
- **$\alpha$ 可调度**：分类时固定 $\alpha=0.9$；生成时线性从 0.8（早期步）变到 1.2（后期步），实现从低频到高频信息的重心转移；DiT 上分类/生成均固定 $\alpha=0.1$。

## 3. 实验设计

### 3.1 模型与数据
- **骨干**：Stable Diffusion v2.0（U-Net + text conditioning）、DiT-XL/2（Transformer），均用官方预训练权重。
- **分类数据集**：ImageNet-1K（按 [12] 取 **2,000 张验证子集**）、ImageNet-100、Oxford-IIIT Pets、COCO-2017。
- **生成数据集**：COCO-2017 captions、ImageNet-100、ImageNet-1K（DiT 仅 ImageNet 类索引条件，无自由文本 prompt）。
- **指标**：单标签 Top-1 accuracy；多标签 COCO 报 Top-1 precision + mAP(macro)；生成报 FID；效率报稀疏率与 FLOPs（总/注意力）。
- **实现约定**：每个去噪步、每个 block 均重算压缩（不缓存配对/池化索引），保证时间一致性与低方差。

### 3.2 对比方法（benchmark）
- Token 合并/剪枝类：**ToMe**、**SiTo**、**DiP-GO**、**MosaicDiff**。
- Token 下采样类：**ToDo**；以及 **Avg-pooling** 作为下采样基线。
- 无加速 baseline 作为参照。

### 3.3 实验组构成
- Table 1：Pets 上 ~10% / 14.2% FLOPs 缩减下的 SOTA 对比。
- Table 2 / 3：Token Downsampling 下分类 + FID 随下采样因子（2×~8× / 2×~5×）变化（SD-2.0 覆盖 4 个数据集；DiT-XL/2 覆盖 ImageNet-100）。
- Table 4 / 5：Token Merging 下分类 + FID 随合并比（10%~70%）变化（SD-2.0 覆盖 4 数据集；DiT-XL/2 覆盖 ImageNet-100）。
- Table 6：缩减位置消融（SA / SA+CA / SA+MLP / SA+CA+MLP，$r\in\{0.7,0.5,0.3\}$）。
- Table 7：三种快速变体（L-GTM / Cached / ABM）在 4 数据集、7 个合并比下的表现 + GFLOPs。
- Table 8：8 种 token 打分启发式消融（global mean deviation、$\ell_1$/$\ell_2$ 范数、通道方差、Laplacian $\ell_1$/$\ell_2$、DFT 谱质心/幅值、邻域/全局余弦）。
- 定性：Fig. 3（TM 与 ToMe 生成对比）、Fig. 4（TD 与 ToDo 对比）、Fig. 5（100 次噪声采样的 Laplacian 频率显著性随时间步可视化）、Fig. 6（90% 合并下 ToMe vs BiGain 的合并掩膜对比）。

## 4. 资源与算力

- **文中未明确报告 GPU 型号、数量、训练时长或推理 wall-clock 时延**。
- 由于方法**完全免训练**（不微调、不重训，仅推理时插入算子），主要开销为推理/采样；文中以 **FLOPs 与稀疏率**作为效率度量（如 Table 7 给出 $r=0.7$ 时约 695–705 GFLOPs 量级），而非实测速度。
- 因此，实际部署速度收益、显存占用与端到端延迟在正文中缺少直接实测证据。

## 5. 实验数量与充分性

- **规模**：8 个定量表 + 4 组定性图；覆盖 2 种架构（U-Net / DiT）、4 个分类数据集、3 个生成数据集、两种加速范式（合并与下采样）、多个压缩强度梯度，并包含位置、打分函数、快速变体三类消融。
- **充分性**：整体较充分，尤其是对"频率感知必要性"的消融（Table 8）与"在哪里压缩"的消融（Table 6）支撑了核心设计。
- **公平性**：在相近 FLOPs 下与 ToMe/ToDo/DiP-GO/SiTo/MosaicDiff 对比，且对同一 baseline 给出 $\Delta$ 值；分类与生成共用同一压缩调度，便于直接对照。
- **可能的不足**：
  - ImageNet-1K 仅用 2,000 张验证子集（受 $|C|$ 线性成本限制），统计噪声不可忽视。
  - DiT-XL/2 仅在 ImageNet 系列上验证（2 个数据集），覆盖偏窄。
  - 缺少 wall-clock 时延、显存、吞吐实测。
  - 与某些最新方法（如其他 2025 年结构剪枝/稀疏化工作）对比可能不完整。

## 6. 主要结论与发现

- **联合目标可行且有效**：BiGain 在两个骨干、多数据集上系统性改善"速度–精度"权衡，分类提升显著、生成质量持平甚至略优。
- **代表性数字**：SD-2.0 + ImageNet-1K + 70% 合并比下，分类准确率 **+7.15%**，同时 FID **改善 0.34（1.85%）**；Pets 上 ~10% FLOPs 缩减时 BiGain TM 仅掉 2.65%（ToMe 掉 8.07%、SiTo 掉 12.19%），BiGain TD 仅掉 1.13%（ToDo 掉 1.88%）。
- **压缩强度越大优势越明显**：合并比/下采样因子增大时，相对 ToMe/ToDo 的领先幅度单调扩大。
- **DiT 上的稳定性优势**：ToDo 在 DiT-XL/2 上严重崩溃（如 TD 5× 时 FID 215.04），而 BiGain 保持稳定（40.55）。
- **小幅压缩可"无损甚至增益"**：2× 下采样时分类与生成可匹配或略超未加速模型。
- **设计规则被验证**：局部 Laplacian 打分显著优于全局范数/方差/DFT/余弦等启发式（领先 0.3–1.9%）；仅压缩 self-attention 是最佳折中（避免 CA 破坏 prompt 对齐、避免 MLP 误差叠加）。
- **频域可视化证据**：保留低频 token 稳定分类，选择性保留高频 token 保生成质量，单一启发式可同时服务两任务；L-GTM 在 90% 极端合并下仍保留更多类别判别性结构（如猫的边缘）。

## 7. 优点

- **问题视角新颖**：把 token 压缩从"单目标生成加速"重构为"生成 + 判别双目标"，并给出首个系统性联合研究框架。
- **免训练、即插即用、架构无关**：可直接插入 U-Net 与 DiT，无需重训或修改权重；不改动 class token 与 conditioning token。
- **原理清晰且有物理解释**：以拉普拉斯（二阶局部差分）作为频率代理，直觉与消融一致，可解释性强。
- **调度灵活**：$\alpha$ 可跨时间步线性调度（早期偏低频、后期偏高频），支持"分级压缩"策略；同时给出 Cached / ABM 两种更低开销变体且精度损失极小。
- **与扩散分类器严格兼容**：timestep-local、无跨步缓存、各类别共享 $(t_s,\epsilon_s)$ 与压缩调度，保持配对差分估计有效。
- **实验体系较完整**：双范式（合并 + 下采样）、双骨干、多数据集、多强度梯度 + 三类消融 + 定性/可视化，$\Delta$ 标注清晰。

## 8. 不足与局限

- **算力与效率报告不完整**：无 GPU 型号/数量、无训练与推理时长、无实测 wall-clock 加速比与显存数据；仅有 FLOPs 估计，难以判断真实部署收益。
- **绝对性能仍有损失**：除小幅压缩外，BiGain 的分类准确率相对无加速 baseline 仍下降（如 Pets 78.38% vs 81.03%）；"提升"是相对于其他加速方法的相对优势，且论文中"提升分类准确率 7.15%"实为相对 ToMe 等基线的 $\Delta$，需注意表述口径。
- **评测覆盖偏窄**：ImageNet-1K 仅 2,000 张子集；DiT-XL/2 仅 ImageNet 系列；未涉及视频、3D、医学、遥感等论文引言所举应用场景的实测。
- **超参数需人工设定**：$\alpha$（0.9 / 0.1 或 0.8→1.2 线性调度）、合并比、$\tau$ 分位数、步长 $s$ 均依赖经验设定，跨模型/跨任务的迁移性与鲁棒性未充分探讨。
- **生成质量增益有限**：生成侧主要是"维持"而非显著提升（FID 改善多在 0.0–0.7 量级），生成方面的卖点弱于分类方面。
- **方法假设**：Laplacian 打分假设特征是规则二维网格且局部性成立，对非网格/变长结构或高分辨率极端稀疏（如 90%）的适用性存疑（文中 90% 仅作定性展示，未给定量指标）。
- **可能的选择偏差**：对比方法与压缩比/因子选择由作者设定；分阶段剪枝等分类侧技巧与压缩的耦合效应未做单独消融。
- **缺少误差/方差报告**：除可视化中 100 次噪声采样平均外，主表未给出多次随机种子下的置信区间，ImageNet-1K 子集结论的统计稳健性存疑。

（完）
