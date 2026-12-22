---
title: "When Distillation Breaks Motion Control: Restoring Generative Trajectories for Fast Video Generators"
title_zh: 当蒸馏破坏运动控制：为快速视频生成器恢复生成轨迹
authors: "Jintao Rong, Xin Xie, Xinyi Yu, Linlin Ou, Xinyu Zhang, Chunhua Shen, Dong Gong"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/2331.pdf"
tags: ["query:token-accel"]
score: 9.0
evidence: 分析蒸馏如何改变加速视频生成器的去噪动力学并恢复质量与运动控制
tldr: 免训练运动定制方法通常针对需多步去噪的完整扩散模型，直接迁移到蒸馏加速的少步视频生成器时失效。本文分析发现蒸馏根本改变了去噪动力学，少步采样丢弃了稠密中间状态，导致测试时引导失效。作者据此提出恢复生成轨迹的方法，在蒸馏生成器上重建可用的引导轨迹。实验表明该方法在不牺牲加速优势的前提下恢复了运动可控性与生成质量，为蒸馏视频模型的质量保持提供了新视角。
source: ECCV-2026-Accepted-Program
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-d61e9d0740c25dc01ac9b893/fig-001.webp\", \"caption\": \"\", \"page\": 6, \"index\": 1, \"width\": 954, \"height\": 249}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-d61e9d0740c25dc01ac9b893/fig-002.webp\", \"caption\": \"\", \"page\": 6, \"index\": 2, \"width\": 946, \"height\": 275}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-d61e9d0740c25dc01ac9b893/fig-003.webp\", \"caption\": \"\", \"page\": 8, \"index\": 3, \"width\": 5555, \"height\": 3510}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-d61e9d0740c25dc01ac9b893/fig-004.webp\", \"caption\": \"\", \"page\": 9, \"index\": 4, \"width\": 5496, \"height\": 3269}]"
motivation: 免训练运动定制在蒸馏加速的少步视频生成器上失效，因蒸馏改变了去噪动力学。
method: 分析蒸馏导致的中间轨迹缺失，提出恢复生成轨迹的测试时方法以重建运动引导。
result: 在不牺牲少步加速优势的前提下恢复运动可控性与生成质量。
conclusion: 揭示了蒸馏对生成动力学的破坏并给出质量保持的修复路径。
---

## Abstract
Training-free motion customization imposes motion patterns from reference videos onto video generators through test-time computation. Most existing methods target full diffusion models, requiring many denoising steps and high computational cost. With the rise of efficient distilled models, a natural question arises: can test-time motion customization be applied directly to distilled generators with their accelerated sampling and efficiency gains? However, our analysis reveals that existing training-free techniques fail on distilled models. Distillation fundamentally alters the denoising dynamics that prior test-time guidance relies on, and the large denoising steps of distilled generators discard the dense intermediate states that score guidance requires, rendering existing motion control strategies incompatible with fast generation. To address this limitation, we propose MotionEcho, a novel training-free test-time distillation framework that enables motion customization for distilled video generators. The key idea is to correct the student model’s sampling trajectory with restricted usage of a high-quality diffusion teacher at inference time. Teacher supervises the student’s denoising by re-noising the student’s endpoint onto its dense trajectory to form a motion-aligned clean endpoint, then interpolating it with the student’s, while an adaptive scheduling mechanism determines when and how much teacher guidance is needed. As a result, MotionEcho restores generative trajectories for distilled video generators via lightweight, adaptive test-time teacher guidance, enabling accurate motion control without compromising generation efficiency. Extensive experiments on multiple distilled video generation models demonstrate that our method significantly improves motion fidelity and visual quality while retaining the efficiency advantages of distilled generation. Project page: MotionEcho.

---

## 论文详细总结（自动生成）

### 1. 核心问题与整体含义
- **研究动机**：免训练的运动定制（training-free motion customization）通常在测试时通过运动能量/梯度引导，把参考视频的运动模式迁移到文本生成视频中；但现有方法大多面向需要几十步去噪的完整扩散模型，计算成本高。
- **核心问题**：随着一致性蒸馏、轨迹分布蒸馏等快速视频生成器兴起，能否把免训练运动定制直接迁移到少步蒸馏模型？论文通过初步实验发现：**直接迁移会显著失效**，出现运动迁移不准、结构崩坏、时序不一致等问题。
- **原因分析**：蒸馏把多步去噪压缩为少量大步更新，导致：
  1. 运动梯度需跨越过大的去噪区间，原本渐进式的引导变成粗粒度、不稳定的潜空间漂移；
  2. 蒸馏学生模型学习的是宏观端点跳跃，与教师模型稠密时间步上的去噪动力学不匹配；
  3. 少步采样丢弃了 score guidance 所需的稠密中间状态。
- **整体含义**：论文指出“蒸馏破坏运动控制”的根本动力学原因，并提出在推理时用教师模型选择性恢复学生生成轨迹，从而在不牺牲少步生成效率的前提下实现运动定制。

### 2. 方法论：MotionEcho
- **核心思想**：保持蒸馏学生模型作为主要推理骨干以维持效率；在推理时有限度地调用高质量全扩散教师模型，对学生的采样轨迹进行“回声式”校正。教师通过将学生预测的干净端点重新加噪到其稠密轨迹上，形成运动对齐的干净端点，再与学生端点插值。
- **基本流程**：
  1. 从参考视频提取运动先验，初始化带运动保持信息的噪声潜变量；
  2. 在学生模型的少步去噪中，按现有运动引导方式（如 MotionClone 的时序注意力运动损失）计算运动梯度并修正噪声预测；
  3. 将学生带运动引导的干净潜变量作为锚点，重新加噪到教师轨迹上的中间时间步 \(t_s \in [t_i, t_{i+1}]\)；
  4. 教师在该区间内执行多步运动定制，得到更精确、运动对齐的干净端点预测；
  5. 构造 SDS 式蒸馏目标，对齐学生端点与教师端点。为避免对网络求 Jacobian，论文把学生预测的干净端点视为独立优化变量，梯度下降退化为闭式线性插值：新端点 = \((1-\lambda)\) 学生端点 + \(\lambda\) 教师端点；
  6. 用插值后的干净端点重新加噪到下一噪声流形，学生继续少步生成。
- **自适应加速策略**：
  - **步级引导激活**：用滑动窗口计算近期平均运动损失；若超过阈值 \(\delta_1\)，才在该步启用教师引导；
  - **动态截断**：教师内部引导过程中，若运动损失低于置信阈值 \(\delta_2\)，提前终止教师多步过程，直接推进到目标时间步。
- **面向 DiT 的适配**：对 Video-Blade 等 DiT 蒸馏模型，采用 MOFT、DMT、DiTFlow 等广义运动提取器；针对 DiT 全时空注意力中运动与内容纠缠的问题，按 DiTFlow 方式注入参考视频的 key/value 运动先验。
- **兼容性**：方法不绑定单一运动引导器，可与 MotionClone、MOFT、DMT、DiTFlow 等结合，并支持 UNet 与 DiT 两类骨干。

### 3. 实验设计
- **数据集/基准**：
  - **TurboBench**：用于 TurboV2/VideoCrafter2 体系，包含 22 个唯一视频衍生的 66 个 video-edit text pairs，来源包括 DAVIS、WebVID 和在线视频资源；覆盖多物体类别、不同场景及平移、非刚性变形等运动。
  - **DavisBench**：用于 Wan2.1-1.3B/Video-Blade 体系，从 DAVIS 提取 34 个真实视频，每个视频配 easy/medium/hard 三个难度文本提示，共 102 个视频-文本对。
  - 补充材料还报告了其他基准与额外消融。
- **评价指标**：Text Alignment（TA）、Temporal Consistency（TC）、Motion Fidelity（MF）、FID、Inference Time Cost（ITC）、Training Time Cost（TTC）。
- **对比方法**：
  - 训练型：ControlVideo、Control-A-Video、MotionDirector、MotionInversion；
  - 免训练型：MotionClone、MOFT、DMT、DiTFlow；
  - 本文方法在 TurboV2 上结合 MotionClone，分别测试 16/8/4 步；在 Video-Blade 上结合 MOFT/DMT/DiTFlow，测试 8 步。
- **其他实验**：定性对比（对象运动、相机运动、混合运动）、诊断性失败展示、消融实验、用户研究（36 个样本、50 名参与者、4 个感知维度）。

### 4. 资源与算力
- 论文明确说明：**所有实验使用 NVIDIA A100-40G GPU**。
- **未明确说明**使用的 GPU 数量、总 GPU 小时、训练时长；这是因为 MotionEcho 本身是免训练方法，不需要额外训练。
- 论文表格报告了部分基线训练时间成本，例如 MotionDirector 在 TurboV2 上约 300s、在 Wan2.1-1.3B 上约 3629s；Control-A-Video 需数小时；MotionInversion 约 489s。本文方法无额外训练成本。
- 具体实验配置与超参数在补充材料中，正文未完全展开。

### 5. 实验数量与充分性
- **实验规模**：
  - 两张主定量表：TurboBench 上的 VideoCrafter2/TurboV2 体系对比；DavisBench 上的 Wan2.1-1.3B/Video-Blade 体系对比；
  - 一张关键组件消融表（MG、TG、AA 逐项加入）；
  - 一组用户研究；
  - 多组定性图与失败诊断图；
  - 补充材料另有额外基准与消融。
- **充分性**：
  - 覆盖两类蒸馏范式：UNet 一致性蒸馏（T2V-Turbo-V2）与 DiT 轨迹蒸馏（Video-Blade）；
  - 覆盖多种运动引导器（MotionClone、MOFT、DMT、DiTFlow）和 4/8/16 步设置；
  - 指标较全面，兼顾文本对齐、时序一致性、运动保真、图像质量和推理/训练时间。
- **公平性与客观性**：
  - 优点：报告 ITC 与 TTC，考虑训练成本；用户研究补充主观评价；消融能分离各模块贡献。
  - 需注意：部分基线使用完整 VideoCrafter2 或 Wan2.1-1.3B 多步模型，而本文使用蒸馏少步学生模型，骨干/步数并非严格一致；本文还额外使用教师模型，虽然 ITC 计入推理时间，但教师显存与部署成本未充分讨论。
  - 未见多次随机运行的方差、置信区间或显著性检验；用户研究规模中等；主基准规模相对有限。

### 6. 主要结论与发现
- 现有免训练运动定制方法直接用于少步蒸馏视频生成器时会显著退化，原因在于蒸馏改变了去噪动力学并丢弃稠密中间状态。
- MotionEcho 通过教师引导的测试时蒸馏和端点插值，可恢复学生模型的生成轨迹，显著提升运动保真度和视觉质量。
- 在 TurboBench 上，MotionEcho（MC 16 steps）达到 TC 0.976、TA 0.348、MF 0.933、FID 322.97、ITC 13s；8 步和 4 步仍保持较强性能，ITC 分别约 9s 和 6s。
- 在 DavisBench 上，结合 DiTFlow 的 8 步 MotionEcho 达到 MF 0.733、FID 131.82、ITC 54s，优于 MOFT/DMT/DiTFlow 基线的 MF 与推理速度，并避免 MotionDirector* 约 3629s 的训练成本。
- 消融显示：仅加运动引导可将 MF 从 0.562 提升到 0.833；加入教师引导后升至 0.912，但 ITC 增至 20s；再加入自适应加速后 MF 达 0.933、ITC 降至 13s，整体最佳。
- 用户研究中，MotionEcho 在文本对齐、时序一致性、运动保真和外观吸引力四个维度均获最高偏好，外观吸引力约 52.9%、时序一致性约 46.5%。

### 7. 优点
- **问题诊断清晰**：首次系统指出蒸馏少步生成器与测试时运动引导之间的动力学不兼容，并用失败案例和消融提供证据。
- **免训练、架构无关**：不更新学生或教师参数，兼容 UNet 与 DiT 蒸馏模型，并可搭配多种运动引导器。
- **方法设计巧妙**：将教师校正转化为干净端点空间的闭式插值，绕过网络 Jacobian，计算上可行；教师只作为选择性“轨迹校正器”。
- **效率意识强**：自适应激活与动态截断减少教师调用；保持蒸馏学生少步生成的速度优势，并显式报告训练/推理时间。
- **实验维度较全**：定量、定性、消融、用户研究结合，覆盖对象运动、相机运动和混合运动。

### 8. 不足与局限
- **额外教师依赖**：推理时仍需加载高质量教师模型，带来额外显存、模型管理和潜在部署成本；教师与学生需共享或对齐潜空间，未来工作才探索非配对、非共享潜空间教师。
- **公平性限制**：部分对比基线为完整多步模型，与本文蒸馏学生+教师引导的设置不完全同构；教师调用成本是否在所有场景下都被 ITC 完全覆盖需进一步说明。
- **实验覆盖有限**：主基准规模不大；消融主要在 TurboV2/TurboBench 上完成；对阈值 \(\delta_1,\delta_2\)、窗口大小 \(W\)、插值强度 \(\lambda\) 的敏感性主要在补充材料，正文未充分展开。
- **统计严谨性**：未报告多次运行的方差或显著性检验；用户研究为 36 个样本、50 名参与者，规模中等。
- **应用限制**：方法仍依赖参考视频运动先验和文本提示；在极端复杂运动、快速相机运动或长视频上的泛化仍需更多验证；少步数下文本对齐在部分设置中略低于某些基线（如 DavisBench 上 TA 约 0.311–0.313，低于 DMT 的 0.321）。

（完）
