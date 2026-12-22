---
title: Content-Aware Dynamic Patchification for Efficient Video Diffusion
title_zh: 内容感知的动态分块实现高效视频扩散
authors: "Li, Sheng, Barnes, Connelly, Rizve, Mamshad Nayeem, Peng, Hongwu, Li, Zhengang, Dibua, Ohi, Ganjdanesh, Alireza, Tang, Xulong, Kang, Yan, Gong, Yifan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Content-Aware_Dynamic_Patchification_for_Efficient_Video_Diffusion_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 9.0
evidence: 内容感知的动态分块减少冗余视频token并保持生成质量
tldr: 扩散Transformer在视频生成上性能出色，但稠密时空token化带来高昂计算成本，现有均匀分块忽视内容差异导致大量冗余。本文提出DynaPatch，一个细粒度动态分块框架，用轻量路由器从编码的潜变量预测各时空区域的合适分块尺寸，从而按内容复杂度自适应分配token。实验表明该方法在保持视频生成质量的同时显著减少冗余token与计算量，为高效视频扩散提供了内容感知的加速路径。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-content-aware-dynamic-patchification-for-efficient-video-diffusion-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 4, \"index\": 1, \"width\": 648, \"height\": 395}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-content-aware-dynamic-patchification-for-efficient-video-diffusion-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 6, \"index\": 2, \"width\": 640, \"height\": 352}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-content-aware-dynamic-patchification-for-efficient-video-diffusion-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 6, \"index\": 3, \"width\": 640, \"height\": 352}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-content-aware-dynamic-patchification-for-efficient-video-diffusion-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 2887, \"height\": 664}]"
motivation: 视频扩散的均匀时空分块忽视内容差异，在简单或静止区域产生大量冗余计算。
method: 提出DynaPatch，用轻量路由器根据内容复杂度为每个时空区域自适应选择分块尺寸。
result: 在保持视频生成质量的前提下显著减少了冗余token与计算开销。
conclusion: 表明内容感知的动态token化是加速视频扩散且不损失质量的有效策略。
---

## Abstract
Diffusion Transformers (DiTs) achieve strong video generation performance but suffer from prohibitive computation cost due to dense spatiotemporal tokenization. Most existing works rely on uniform patchification, tokenizing non-overlapping spatiotemporal with a fixed patch size regardless of the underlying content. This content-agnostic tokenization results in substantial redundant computation, especially in visually simple or static areas. To address this inefficiency while preserving the video generation quality, we propose DynaPatch, a fine-grained dynamic patchification framework that adaptively selects patch sizes for each spatiotemporal region based on content complexity. A lightweight router predicts patch sizes directly from the latents encoded by 3D Variational Autoencoder (VAE), and is jointly optimized with the diffusion model through diffusion loss, an attention-guided saliency alignment loss, and a token-budget regularizer. Learnable patchify/unpatchify layers integrate seamlessly with standard DiT backbones, allowing flexible tokenization without architectural changes. Experiments demonstrate that DynaPatch can effectively reduce redundant computations while preserving fine details, achieving 1.3-1.8x acceleration with minimal quality degradation. On VBench, DynaPatch attains a Total Score of 83.42 at 30% token reduction, significantly outperforming prior patchification and token pruning approaches. These results indicate that content-aware patchification offers an effective direction for efficient and scalable video diffusion. Project page: https://shengli99.github.io/DynaPatch/.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：Diffusion Transformers（DiT）在视频生成上表现强，但稠密时空 token 化带来高昂计算成本，自注意力随 token 数呈二次增长，前馈网络开销也很大。
- **核心问题**：现有视频扩散模型多采用**固定、均匀的 patchification**，对所有时空区域使用相同 patch 大小，忽视内容复杂度差异；静态背景、平滑区域、低运动区域会产生大量冗余 token。
- **整体含义**：本文把 token 减少前移到 **token 创建阶段**，提出内容感知、细粒度、区域级动态 patchification，而非仅在 token 生成后做合并或剪枝。目标是按内容复杂度自适应分配 token，在保持生成质量的同时加速视频扩散。

## 2. 方法论

- **核心思想**：提出 **DynaPatch**，用轻量路由器直接根据 3D VAE 编码的噪声潜变量，为每个时空区域选择 patch 大小；路由器与 DiT 扩散模型联合优化，使路由决策服务于生成目标而非启发式熵。
- **整体流程**：
  - 3D VAE 编码器输出潜变量；
  - 路由器将潜变量划分为固定区域，预测每个区域的 patch 大小；
  - 对应 patchify 层将区域嵌入为不同粒度的 token；
  - DiT blocks 去噪；
  - 对应 unpatchify 层恢复原始时空分辨率；
  - 3D VAE 解码器生成视频。
- **路由器设计**：
  - 三层 MLP，隐藏维度 1024；相比注意力路由更轻量，避免二次注意力开销。
  - 输入为 3D VAE 潜变量，不显式输入 timestep；噪声水平已隐含在噪声潜变量中，因此高噪声阶段倾向粗 patch，去噪后期倾向细 patch。
  - 候选 patch 大小：\((1,2,2)\)、\((2,2,2)\)、\((1,4,4)\)；路由区域大小由最粗 patch 决定，例如候选含 \((1,4,4)\) 时区域为 \((2,4,4)\)。
- **可微路由**：
  - 路由器输出各 patch 大小的 logits；
  - 使用 **Gumbel-Softmax** 得到软概率，前向用 argmax 得到 one-hot 硬决策；
  - 使用 **Straight-Through Estimator** 让梯度通过离散选择回传；
  - 温度从 1 线性退火到 0.2，早期探索、后期更确定。
- **Patchify/Unpatchify 与位置编码**：
  - 每个候选 patch 大小对应一个单层线性 patchify 层和 unpatchify 层，均与路由器、DiT 联合训练。
  - 位置编码先在最细粒度 \((1,2,2)\) 上生成；粗 patch 的位置编码由其包含的细 patch 位置编码平均得到，保证不同粒度 token 共享一致位置空间。
- **训练损失**：总损失为扩散损失 + 注意力引导损失 + token 预算正则项，系数 \(\lambda_{\text{attn}}=\lambda_{\text{budget}}=0.5\)。
  - **扩散损失**：标准 DiT 去噪损失，同时指导路由器选择有利于生成质量的路由。
  - **注意力引导损失**：将路由器选择最细 patch 的软概率与归一化区域注意力图做余弦相似度对齐，鼓励高注意力区域使用细 patch；该损失只更新路由器，不更新 DiT 参数。
  - **可靠注意力图选择**：随机采样 100 个视频，用 U2-Net 显著性图与各层/头注意力图比较，选 top 4 层和 top 4 头；仅在较低时间步（如 \(t<500\)）启用注意力引导，避免高噪声阶段注意力不稳定。
  - **Token 预算损失**：用软概率加权各 patch 的成本比（如 \((1,4,4)\) 相对 \((1,2,2)\) 成本为 1/4），与目标 token 预算比做均方误差正则；为软约束，允许按内容复杂度自适应波动。

## 3. 实验设计

- **数据集与场景**：
  - 主实验使用 **Adobe 内部视频-文本数据集**，约 1900 万视频-文本对，用于训练 DiT 与路由模块。
  - 默认生成分辨率为 **360p**，任务为文本到视频（T2V）。
  - 补充材料报告公开 **Wan2.1** 模型结果、更高输出分辨率、其他指标、训练稳定性、用户研究、更多生成视频等。
- **Benchmark**：
  - 主要使用 **VBench** 标准化评测协议，报告 Total Score、Quality Score、Semantic Score 和 Speedup。
- **对比方法**：
  - **Baseline**：固定 patch 大小 \((1,2,2)\) 的 DiT。
  - **FlexiDiT**：按扩散 timestep 做粗/细 patch 调度。
  - **D²iT**：基于熵图并训练路由器做区域级 patch 选择。
  - **SPViT**：基于注意力分数的 token 剪枝/跳过方法。
- **实验设置**：
  - 在 **20%、30%、40% token reduction** 三档下比较各方法。
  - 主模型：2B 参数、28 个 DiT blocks、50 个采样 timesteps。
  - 训练：20,000 steps，batch size 16。

## 4. 资源与算力

- 文中明确提到实验在 **8 × A100（80GB）GPU** 集群上进行。
- 训练规模：20,000 steps，batch size 16，使用 1900 万视频-文本对；基础模型为 2B 参数、28 个 DiT blocks、50 个采样步。
- **未明确说明**：总训练 GPU 小时、训练天数、推理阶段具体硬件与端到端 wall-clock 测量细节、能耗/内存开销。因此算力总结只能确定 GPU 型号数量和训练步数，无法精确估算总成本。

## 5. 实验数量与充分性

- **正文实验数量**：
  - 主结果表：20%/30%/40% 三档 token reduction，对比 FlexiDiT、D²iT、SPViT 与 Baseline。
  - 消融实验：注意力引导损失在 20%/30%/40% 三档下的有无对比。
  - 额外分析：token reduction 随去噪步变化曲线、注意力图层/头选择可视化、生成结果与 patch 分配可视化。
  - 补充材料包含：Wan2.1 公开模型、高分辨率、其他评价指标、训练稳定性、patch 候选消融、VBench 全维度结果、用户研究、更多视频样例。
- **充分性评价**：
  - 覆盖了主要 token reduction 档位、多个代表性基线、关键损失消融和可视化，整体较充分。
  - 但正文主实验主要基于 **Adobe 内部模型和内部数据**，外部可复现性有限；公开模型结果放在补充材料。
  - 对比实验在同 token reduction 和 VBench 协议下进行，形式上较公平；但未报告多次运行方差/置信区间、基线复现细节、训练超参对齐程度，以及加速比是否包含路由器与 patchify/unpatchify 开销。
  - 缺少对更长视频、更高分辨率、不同 VAE/DiT 架构的系统性泛化实验。

## 6. 主要结论与发现

- DynaPatch 能在显著减少 token 的同时保持视频生成质量：
  - 20% token reduction：VBench Total 83.56，基线 83.61，约 1.3× 加速。
  - 30% token reduction：Total 83.42，基线 83.61，约 1.5× 加速。
  - 40% token reduction：Total 82.19，基线 83.61，约 1.8× 加速。
- 在 20%/30%/40% 三档下均显著优于 FlexiDiT、D²iT 和 SPViT；例如 30% 档 DynaPatch 为 83.42，而 FlexiDiT 80.25、D²iT 81.08、SPViT 79.20。
- 路由器能学习到与内容复杂度相关的时空分配：语义重要前景和运动区域倾向使用细 patch，静态/简单区域使用粗 patch；可视化显示细 patch 区域可随目标运动跨帧移动。
- 注意力引导损失有效：去掉后各压缩档质量均下降，且 token reduction 越高，差距越明显。
- 内容感知动态 patchification 是提升视频扩散效率的有效方向，可无缝接入标准 DiT 主干而无需改架构。

## 7. 优点

- **细粒度时空路由**：在区域级同时考虑空间和时间变化，优于 timestep 级、整帧级或纯熵启发式方法。
- **端到端联合优化**：路由器由扩散损失、注意力引导和预算正则共同训练，路由决策直接服务于生成目标。
- **可微离散选择设计**：Gumbel-Softmax + STE 使离散 patch 选择可训练，温度退火兼顾探索与稳定。
- **即插即用**：通过可学习 patchify/unpatchify 层集成到标准 DiT，不改 DiT 主干；位置编码平均策略保持跨粒度时空一致性。
- **注意力监督较可靠**：通过显著性检测器选择层-头对，并限制在低时间步使用，减少噪声注意力误导。
- **软预算约束**：不强制固定 token 数，允许按内容复杂度灵活分配，避免硬约束不稳定。
- **实验对比清晰**：在统一 VBench 和 token reduction 档位下与多种动态 patchification/剪枝方法比较，并展示运动跟踪可视化。

## 8. 不足与局限

- **可复现性限制**：主实验依赖 Adobe 内部视频-文本数据集和内部 2B 视频扩散模型，外部难以完全复现；公开模型结果仅在补充材料。
- **实验覆盖有限**：主文默认 360p、T2V、固定候选 patch 集合；更长视频、更高分辨率、图像生成、其他 DiT/VAE 架构的泛化仍需更多验证。
- **质量仍有下降**：40% token reduction 时 VBench Total 从 83.61 降至 82.19，说明高压缩率下仍有明显质量损失。
- **软预算不保证严格加速**：token budget 是正则项而非硬约束，实际 token 数和加速比可能随内容波动；加速比是否包含路由器和 patchify/unpatchify 开销未详细说明。
- **候选 patch 设计手工**：仅使用三种 patch 大小，虽经补充消融，但最优候选集合可能依赖模型与数据。
- **监督依赖显著性检测器**：注意力图选择使用 U2-Net 和离线采样，增加训练准备成本，且显著性先验可能引入偏差。
- **统计与公平性细节不足**：未报告多次运行方差、置信区间、基线复现细节和能耗/内存；VBench 分数差异较小处需谨慎解读。
- **应用限制**：需要与扩散模型联合训练路由模块，可能不适合无法微调的大规模已部署模型；注意力引导仅低时间步启用，跨模型迁移性需验证。

（完）
