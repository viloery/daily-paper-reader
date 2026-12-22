---
title: Transition Matching Distillation for Fast Video Generation
title_zh: 面向快速视频生成的过渡匹配蒸馏
authors: "Nie, Weili, Berner, Julius, Ma, Nanye, Liu, Chao, Xie, Saining, Vahdat, Arash"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Nie_Transition_Matching_Distillation_for_Fast_Video_Generation_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 9.0
evidence: 将视频扩散模型蒸馏为少步生成器并匹配多步去噪轨迹以保持质量
tldr: 视频扩散与流模型生成质量优异，但多步采样导致推理缓慢，难以支撑实时交互应用。论文提出过渡匹配蒸馏TMD，将多步去噪轨迹与少步概率转移过程匹配，并把原骨干分解为主干与轻量转移模块以高效蒸馏。实验表明该方法能用极少步数生成高质量视频，为视频扩散模型的实时化提供了新的蒸馏框架。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nie-transition-matching-distillation-for-fast-video-generation-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 3355, \"height\": 2050}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nie-transition-matching-distillation-for-fast-video-generation-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 1016, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nie-transition-matching-distillation-for-fast-video-generation-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 1050, \"height\": 375}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nie-transition-matching-distillation-for-fast-video-generation-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 390, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nie-transition-matching-distillation-for-fast-video-generation-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 392, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nie-transition-matching-distillation-for-fast-video-generation-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 392, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nie-transition-matching-distillation-for-fast-video-generation-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 392, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nie-transition-matching-distillation-for-fast-video-generation-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 6, \"index\": 8, \"width\": 1740, \"height\": 718}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nie-transition-matching-distillation-for-fast-video-generation-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 6, \"index\": 9, \"width\": 1740, \"height\": 718}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nie-transition-matching-distillation-for-fast-video-generation-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 6, \"index\": 10, \"width\": 1751, \"height\": 1314}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nie-transition-matching-distillation-for-fast-video-generation-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 6, \"index\": 11, \"width\": 1751, \"height\": 1314}]"
motivation: 视频扩散与流模型多步采样效率低下，限制其在实时交互场景中的应用。
method: 提出过渡匹配蒸馏TMD，用轻量条件流匹配多步去噪轨迹，并分解骨干网络实现高效蒸馏。
result: 将视频扩散模型蒸馏为少步生成器，在极少采样步数下保持高生成质量。
conclusion: 轨迹到转移过程的匹配为快速高质量视频生成蒸馏提供了通用框架。
---

## Abstract
Large video diffusion and flow models have achieved remarkable success in high-quality video generation, but their use in real-time interactive applications remains limited due to their inefficient multi-step sampling process. In this work, we present Transition Matching Distillation (TMD), a novel framework for distilling video diffusion models into efficient few-step generators. The central idea of TMD is to match the multi-step denoising trajectory of a diffusion model with a few-step probability transition process, where each transition is modeled as a lightweight conditional flow. To enable efficient distillation, we decompose the original diffusion backbone into two components: (1) a main backbone, comprising the majority of early layers, that extracts semantic representations at each outer transition step; and (2) a flow head, consisting of the last few layers, that leverages these representations to perform multiple inner flow updates. Given a pretrained video flow model, we first introduce a flow head to the model, and adapt it into a conditional flow map. We then apply distribution matching distillation to the student model with flow head rollout in each transition step. Extensive experiments on distilling Wan2.1 1.3B and 14B text-to-video models demonstrate that TMD provides a flexible and strong trade-off between generation speed and visual quality. In particular, TMD outperforms existing distilled models under comparable inference costs in terms of visual fidelity and prompt adherence.

---

## 论文详细总结（自动生成）

# 论文总结：Transition Matching Distillation for Fast Video Generation

## 1. 核心问题与整体含义
- **研究动机**：大型视频扩散/流模型生成质量高，但依赖数百步迭代去噪，推理延迟和计算成本高，难以用于实时交互、视频编辑、世界模型等场景。
- **背景挑战**：现有蒸馏方法分为轨迹式蒸馏（知识蒸馏、一致性模型等）和分布式蒸馏（对抗蒸馏、变分分数蒸馏等）。图像领域可压缩到1–2步，但视频具有高时空维度、复杂帧间依赖，且多数方法把扩散网络视为单体映射，忽略大视频骨干中的层级结构和语义演进。
- **整体含义**：论文提出 **Transition Matching Distillation（TMD，过渡匹配蒸馏）**，将教师模型的多步去噪轨迹匹配为一个少步概率转移过程，每个转移由轻量条件流建模，从而在少于4步的推理预算下保持视觉保真度和提示词遵循度。

## 2. 方法论
- **核心思想**：用少量“外层转移步”近似教师的多步去噪过程；每个外层转移内部由轻量 **flow head** 执行若干“内层流更新”，以匹配教师分布。
- **解耦学生架构**：
  - **主骨干（main backbone）**：由教师早期多数层构成，输入噪声样本、时间步和文本条件，输出语义特征。
  - **流头（flow head）**：由最后少数层构成，条件于主骨干特征和文本条件，迭代预测辅助目标。
  - 采用时间条件门控融合层融合主特征与内层噪声目标，尽量保持学生初始前向与教师一致。
  - 目标变量采用 Difference Transition Matching 形式 \(y=x_1-x\)，即噪声与数据之差；文中称其优于直接预测样本 \(y=x\)。
- **内层流建模**：在给定外层转移步上，定义内层 rectified flow 调度 \(y_s=(1-s)y+s y_1\)，flow head 通过多步内层更新从较噪声状态 \(y_s\) 预测较少噪声目标 \(y_r\)。
- **Stage 1：Transition Matching MeanFlow 预训练（TM-MF）**：
  - 将 flow head 适配为条件流图，使用 MeanFlow 目标学习平均速度。
  - 参数化为 \(u_\epsilon(y_s,s,r;m)=y_1-\text{head}_\epsilon(y_s,s,r;m)\)，使 \(r\to s\) 时 head 输出逼近教师速度预测。
  - 不冻结主骨干特征；使用 CFG、文本条件丢弃、自适应损失归一化。
  - 由于 JVP 与 FlashAttention、FSDP、上下文并行等大规模训练技术兼容性复杂，采用有限差分近似 JVP。
  - 普通 Transition Matching 可视为 \(r=s\) 的特例。
- **Stage 2：带 flow head rollout 的分布蒸馏**：
  - 基于改进版 **DMD2-v** 做分布匹配，结合 VSD 损失与 GAN 损失。
  - DMD2-v 三项改进：① GAN 判别器使用 **Conv3D** 以建模局部时空特征；② **KD warm-up 仅用于一步蒸馏**，多步蒸馏中使用会带来粗粒度伪影；③ 对 DMD 损失噪声水平和学生去噪时间步使用 **timestep shifting**，提升性能并防止模式崩溃。
  - **Flow head rollout**：每个外层转移展开 \(N\) 个内层流步骤，将展开后的学生输出送入 VSD 损失，梯度反传经过全部内层步骤，缩小训练与推理差距。
  - 计算开销可控：例如从30个 DiT 块中取最后5块作为 flow head、展开2步，学生参数更新额外计算小于17%。
- **有效 NFE 定义**：\(\text{Effective NFE}=M(1+(N-1)H/L)\)，其中 \(M\) 为外层去噪步数，\(N\) 为内层流步数，\(H\) 为 flow head 块数，\(L\) 为教师总块数。由此可提供分数 NFE，细粒度调节速度—质量权衡。

## 3. 实验设计
- **模型与数据**：
  - 教师模型：Wan2.1 1.3B 和 14B 文本到视频模型，480p 版本。
  - 潜在分辨率 \([T,H,W]=[21,60,104]\)，解码为81帧、\(480\times832\) 像素视频。
  - 训练数据：50万文本—视频对；文本提示来自 VidProM 并用 Qwen-2.5 扩展，视频由 Wan2.1 14B T2V 生成。
- **评测基准**：
  - **VBench**：报告总分、质量分、语义分。
  - **用户偏好研究**：盲测二选一（2AFC），比较 TMD-N4H5 与 DMD2-v，在一步和两步设置下评估视觉质量与提示词对齐；从 VBench 随机采样60个挑战性提示，每个提示每个模型5个不同随机种子。
  - 定性视觉比较（图3、图4）。
- **对比方法**：
  - 表1（蒸馏 Wan2.1 1.3B 或相近规模教师）：VideoCrafter2 1.4B、CogVideoX-2B、Seaweed-7B、Wan2.1 1.3B 教师；蒸馏基线 DOLLAR、T2V-Turbo-v2、rCM、DMD2-v、APT，按学生步数 \(M=4/2/1\) 分组。
  - 表2（蒸馏 Wan2.1 14B）：HunyuanVideo 13B、Wan2.1 14B 教师；rCM、DMD2-v、TMD 在 \(M=4/2/1\) 下比较。
  - 注意：部分基线教师不同，论文用符号标注。

## 4. 资源与算力
- 提取文本**未明确给出 GPU 型号、GPU 数量、训练时长或总 GPU 小时数**，因此无法评估总训练算力。
- 文中提到的计算相关设置包括：Wan2.1 1.3B/14B、50万训练样本、FSDP、上下文并行、FlashAttention，以及有限差分 JVP 以兼容大规模训练。
- 推理成本以有效 NFE 衡量；flow head 仅含最后少数 DiT 块，展开内层流带来的额外学生更新计算小于17%（示例设置下）。

## 5. 实验数量与充分性
- **实验规模**：
  - 两个主实验表：1.3B 和 14B 蒸馏，涵盖多类基线及不同 NFE 分组。
  - 两组定性视觉比较（1.3B 与14B）。
  - 一组用户偏好研究。
  - 多组消融：判别器头设计（表3）、KD warm-up（表4）、timestep shifting（表5）、TM-MF vs TM 预训练（表6）、flow head rollout 收敛性（图7）、内层步数/flow head 层数带来的性能—效率权衡（图6）。
- **充分性**：覆盖主模型、多个基线、消融、用户研究和效率分析，整体较充分；对关键设计选择均有消融支持。
- **公平性与客观性**：
  - 使用 VBench 自动指标和盲测用户偏好，比较维度较全面；按 NFE 或有效 NFE 对齐推理预算。
  - 但部分基线教师模型不同（文中已标注），且有效 NFE 是计算量代理指标，不等同实际墙钟延迟。
  - 用户研究仅60个提示、每提示5个种子，未报告评分者数量和显著性检验；缺少多次训练方差/置信区间。
  - DMD2-v 是作者改进的基线，TMD 相对原始 DMD2 的提升需区分“基线改进”和“TMD 框架贡献”。

## 6. 主要结论与发现
- TMD 在可比或更低有效 NFE 下，整体优于现有视频蒸馏方法，视觉保真度和提示词遵循度更好。
- 蒸馏 Wan2.1 1.3B：
  - \(M=2\)、TMD-N2H5、有效 NFE=2.33 时 VBench 总分84.68，超过最强基线 rCM 的4步结果84.43，也超过 DMD2-v 的2步/3步结果。
  - \(M=1\)、有效 NFE=1.17 时总分83.80，优于一步 rCM（82.65）和一步 DMD2-v（83.24）。
- 蒸馏 Wan2.1 14B：
  - \(M=1\)、TMD-N4H5、有效 NFE=1.38 时总分84.24，显著优于一步 rCM（83.02）和一步 DMD2-v（83.69）。
  - \(M=2\)、有效 NFE=2.75 时总分84.92，未超过两步 rCM（85.05），但优于四步 DMD2-v（84.52）。
- 用户研究显示 TMD 在一步和两步设置下均被偏好，提示词对齐优势更明显。
- 消融表明：Conv3D GAN 判别器、仅一步使用 KD warm-up、timestep shifting、TM-MF 预训练、flow head rollout 均带来收益；增加内层步数或 flow head 层数通常提升质量但增加有效 NFE。

## 7. 优点
- **框架新颖**：将多步去噪轨迹压缩为少步概率转移过程，把过渡匹配思想扩展到大规模视频蒸馏。
- **解耦架构设计合理**：主骨干复用教师语义表示，轻量 flow head 做内层迭代，兼顾效率与细节修正。
- **两阶段训练清晰**：TM-MF 预训练提供良好初始化，DMD2-v 分布蒸馏进一步对齐教师分布。
- **flow head rollout**：训练时展开内层流并反传梯度，有效缓解训练—推理不匹配，收敛更快、性能更好。
- **灵活的效率—质量权衡**：通过 \(M,N,H\) 可产生分数有效 NFE，便于按预算调节。
- **实验较系统**：涵盖两个规模模型、多类基线、VBench、用户偏好、多项消融和效率分析。

## 8. 不足与局限
- **算力信息缺失**：未披露 GPU 型号、数量、训练时长，复现和成本评估受限。
- **实验覆盖有限**：主要验证 Wan2.1 系列 480p 文本到视频，未覆盖更高分辨率、更长视频、其他模型家族或图像/多模态任务。
- **数据偏差风险**：训练视频由 Wan2.1 14B 合成，蒸馏效果可能受教师生成数据分布影响。
- **并非所有设置全面领先**：14B 两步设置下未超过 rCM 两步结果，说明优势依赖步数和预算配置。
- **评估局限**：VBench 自动指标不能完全代表人类感知；用户研究规模较小且缺少统计显著性报告；有效 NFE 不等于实际延迟。
- **方法复杂度**：两阶段训练、内层流展开、额外超参数 \(N,H\) 和 DMD2-v 多项改动增加实现与调参成本；未来需统一为单阶段并进一步简化。
- **应用限制**：尚未与特征缓存、稀疏/线性注意力等系统级优化结合；极端少步下仍需注意模式崩溃和细节损失，论文也指出 timestep shifting 对避免模式崩溃很重要。

（完）
