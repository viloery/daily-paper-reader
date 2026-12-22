---
title: Dynamic World Generation Made Efficient
title_zh: 高效动态世界生成
authors: "Fengrui Tian, Jinqi Luo, Uday Kiran Reddy Tadipatri, Hancheng Min, Rene Vidal"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/2945.pdf"
tags: ["query:token-accel"]
score: 6.0
evidence: 基于视频扩散模型的高效动态世界生成并降低计算开销
tldr: 大规模动态3D世界生成缺乏训练数据，现有方法依赖多视角视频扩散模型逐视角生成并融合为3D表示，但独立生成难以保持运动一致性，顺序生成又带来巨大计算开销。本文针对该瓶颈提出高效生成方案，在保持跨视角运动一致性的同时降低生成所需计算。实验显示该方法在生成质量与效率之间取得更好平衡，为利用视频生成先验构建大尺度动态3D场景提供了实用路径。
source: ECCV-2026-Accepted-Program
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-0a552902815412234c794d0d/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2483, \"height\": 1636}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-0a552902815412234c794d0d/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 2476, \"height\": 361}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-0a552902815412234c794d0d/fig-003.webp\", \"caption\": \"\", \"page\": 5, \"index\": 3, \"width\": 808, \"height\": 991}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-0a552902815412234c794d0d/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 1661, \"height\": 991}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-0a552902815412234c794d0d/fig-005.webp\", \"caption\": \"\", \"page\": 6, \"index\": 5, \"width\": 2465, \"height\": 1197}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-0a552902815412234c794d0d/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 2474, \"height\": 722}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-0a552902815412234c794d0d/fig-007.webp\", \"caption\": \"\", \"page\": 11, \"index\": 7, \"width\": 2510, \"height\": 1353}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-0a552902815412234c794d0d/fig-008.webp\", \"caption\": \"\", \"page\": 12, \"index\": 8, \"width\": 1131, \"height\": 260}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-0a552902815412234c794d0d/fig-009.webp\", \"caption\": \"\", \"page\": 13, \"index\": 9, \"width\": 1247, \"height\": 680}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-0a552902815412234c794d0d/fig-010.webp\", \"caption\": \"\", \"page\": 13, \"index\": 10, \"width\": 1274, \"height\": 958}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-0a552902815412234c794d0d/fig-011.webp\", \"caption\": \"\", \"page\": 13, \"index\": 11, \"width\": 1275, \"height\": 958}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-0a552902815412234c794d0d/fig-012.webp\", \"caption\": \"\", \"page\": 13, \"index\": 12, \"width\": 1260, \"height\": 625}]"
motivation: 动态3D世界生成依赖多视角视频扩散模型，但逐视角生成计算开销大且运动一致性难保证。
method: 提出面向多视角视频扩散的高效生成流程，在减少计算的同时维持跨视角运动一致性。
result: 实验表明该方法能在保证动态世界视觉质量的前提下有效降低整体生成计算成本。
conclusion: 该工作说明视频扩散先验可被高效利用来构建大尺度动态3D场景，兼顾一致性与效率。
---

## Abstract
Generating large dynamic 3D worlds is important for appli-cations such as virtual reality, simulation, and robotics. However, the lackof large-scale 3D dynamic training data prevents training world-scale 3Dgenerative models directly. Recent progress in video generation providespowerful priors for generating 3D dynamic visual content. As a result,current approaches typically generate videos from multiple camera viewsusing image or video diffusion models and fuse them into a 3D represen-tation. However, these models generate each view independently, makingit difficult to maintain motion consistency across viewpoints. Existing so-lutions address this problem by sequentially generating each view whileupdating an explicit 3D representation, which introduces a significantcomputational bottleneck. In this work we propose D YN W ORLD, a frame-work that enables parallel generation of motion-consistent videos acrossmultiple views. Our key insight is that the latent tokens of transformer-based video generators implicitly encode spatial and dynamic informa-tion that can be geometrically related across cameras. We thus intro-duce a Spatial Token Memory that stores latent video tokens along withtheir estimated 3D positions. During generation, tokens from one vieware back-projected into 3D and re-projected into other views, allowingmultiple video generators to share consistent motion context through at-tention. This mechanism enforces cross-view motion consistency whileallowing all views to be generated simultaneously. Experiments showthat our method produces large, diverse, view-consistent dynamic worldswhile reducing generation time by an order of magnitude compared tosequential pipelines.

---

## 论文详细总结（自动生成）

### 1. 论文的核心问题与整体含义（研究动机与背景）

- **目标**：从单张输入图像、世界描述和相机路径出发，生成大规模、多视角一致、包含物体运动与纹理动态的 3D 动态世界，服务于 VR/AR、仿真、机器人等应用。
- **核心矛盾**：
  - 直接训练世界级 3D 动态生成模型缺乏大规模 3D 动态训练数据。
  - 现有方法多借助视频扩散/流匹配模型生成多视角视频，再融合为 3D 表示（如 Gaussian Splatting、点云、NeRF）。
  - 若各视角独立生成，容易出现**跨视角运动不一致**：同一物体在不同相机下运动或外观不同。
  - 若采用顺序生成并不断更新显式 3D 表示来保持一致性，则产生严重**计算瓶颈**；例如 DynamicVoyager 生成 8 个视角约需 2 小时 56 分钟，部分方法需 3–6 小时。
- **整体含义**：论文提出 **DYN WORLD**，核心观点是 transformer 视频生成器的 latent tokens 隐式编码空间与动态信息，若为 token 附加估计的 3D 位置并进行跨相机几何重投影，就能在**并行生成多视角视频**的同时共享运动上下文，从而在保持跨视角一致性的同时显著降低生成时间。

### 2. 论文提出的方法论

#### 核心思想
- 利用 transformer 视频生成模型注意力层中的 **KV tokens** 作为共享的动态/空间表示。
- 构建 **Spatial Token Memory**：存储 KV tokens 及其估计的 3D 位置；生成时将其他视角的 token 反投影到 3D，再重投影到当前视角，并通过注意力注入当前生成过程。
- 通过几何位置变换而非简单缓存 token 或噪声混合，实现跨视角、甚至非重叠视角之间的运动一致性。

#### 三阶段流程
1. **静态世界构建**
   - 输入单张 RGB 图像、世界描述和相机路径。
   - 用深度/法线估计模型初始化 3D Gaussian Splatting：每个像素一个 Gaussian，参数包括 3D 位置、旋转、尺度、透明度和颜色。
   - 沿相机路径逐视角渲染当前 3D 场景，对未见区域用图像 outpainting 模型补全，再初始化新 Gaussian 并用 L1、SSIM 损失优化。
   - 重复该过程得到沿相机路径完整的静态 3D 世界，并保留多视角图像用于后续动态生成。

2. **带 Spatial Token Memory 的视频生成**
   - 对静态世界采样多个视角，使用 transformer-based flow matching 视频模型并行生成固定视角视频；提示词前加 “Camera is strictly fixed”。
   - **Memory 定义**：存储各去噪步的 key/value token 矩阵及其 3D 位置，token 长度随合并增长。
   - **跨视角 token 共享**：
     - 将 memory 中的 3D token 位置通过当前相机矩阵投影到当前视角的 2D 位置。
     - 对 key token 使用 RoPE 注入投影后的 2D 位置，value token 直接复用。
     - 将变换后的 KV tokens 与当前注意力层原有 KV tokens 拼接，计算注意力输出。
   - **Memory 更新**：
     - 存储应用 RoPE 之前的 key tokens 和 value tokens。
     - 需要估计 token 深度：利用 flow matching 的 posterior mean 性质，从当前噪声 latent 估计干净 latent，解码为视频帧后用视频深度模型估计深度。
     - 为降低计算，仅在去噪轨迹的早期、中期、晚期三个锚点时间步估计深度并缓存复用。
   - **Token 深度对齐**：
     - 视频深度图逐视角独立估计，存在尺度与偏移不一致。
     - 用静态 3D 世界渲染得到的多视角一致深度图作为几何锚点，为每个视角求最优尺度参数和偏移参数，对视频深度图进行全局校准。
     - 将校准后的深度下采样到 token 分辨率，索引得到每个 token 的标量深度，再通过相机到世界变换计算其 3D 位置。
   - 对视频生成模型进行微调以纳入该 memory 机制；正文称完整微调细节在补充材料。

3. **动态世界构建**
   - 用前景分割将生成视频分解为前景和背景。
   - 背景：用前景移除模型补全背景视频，估计并校准深度和法线；背景几何静态、颜色随时间变化，用时间变化颜色的 Gaussian 表示。
   - 前景：深度和法线逐帧估计，前景 Gaussian 的所有参数均随时间变化。
   - 联合优化前景与背景 Gaussian，使用 L1 和 SSIM 损失，将多视角一致视频提升为统一动态 3D 表示。

### 3. 实验设计

- **任务与场景**：
  - 单图输入 + 世界描述 + 相机路径，生成多视角动态 3D 世界。
  - 示例包括魔法师施法、移动汽车、帆船、火焰、云、行人、蝴蝶、海浪等动态物体和纹理；典型结果包含 7 个视角，输入视角位于世界中部。
- **Benchmark**：
  - **WorldScore**：评估世界生成的静态与动态质量，包含 Overall Score、Dynamics、Controllability、Quality 等多维指标；论文额外报告 Dynamics 维度平均分。
  - **VideoScore**：评估渲染视频的 CLIP、视觉质量 VQ、时间一致性 TC、文本-图像对齐 TA、事实一致性 FC。
- **对比方法**：
  - WorldScore：LucidDreamer、WonderJourney、InvisibleStitch、WonderWorld、Voyager、T2V-Turbo、4D-fy。
  - VideoScore：MOTIA、VACE、DynVoyager。
  - 定性对比：VACE（outpainting）、SyncSDE（denoising score stitching）、DynamicVoyager、WonderWorld。
- **效率实验**：
  - 比较不同视频帧数（16、53、121）和视角数量下的端到端耗时。
  - 研究仅在部分注意力层注入 memory 的效率-质量权衡。
- **消融实验**：
  - 去掉 Spatial Token Memory。
  - 去掉 3D token 几何变换。
  - 去掉 token 深度对齐。
  - 去掉背景补全。
  - 去掉前景 Gaussian。
  - 另有图 5 对 memory 和 token 位置变换的定性消融。

### 4. 资源与算力

- 文中明确说明：所有实验在 **8 块 NVIDIA A40 GPU（48GB 显存）** 上进行。
- 视频生成模型采用 **Hunyuan1.5_480p_i2v_distilled**。
- 每视角空间分辨率 **512×512**，视频帧数 **F=37**。
- 辅助模型包括 Marigold Depth、Video-Depth-Anything、Marigold Normal、Minimax-Remover。
- **未明确说明**：模型微调的训练时长、训练数据规模、总 GPU 小时数等；正文称微调细节在补充材料中。效率结果主要报告推理/生成耗时：8 视角、16 帧约 18–22 分钟，相比 DynamicVoyager 的 2 小时 56 分钟约 10 倍加速；整体声称从约 3 小时降至 15–30 分钟。

### 5. 实验数量与充分性

- **实验数量概览**：
  - 1 组 WorldScore 定量对比，含 8 个方法、多维指标。
  - 1 组 VideoScore 定量对比，含 4 个方法、5 项指标。
  - 多组定性对比：VACE、SyncSDE、DynamicVoyager、WonderWorld。
  - 2 组效率研究：不同帧数/视角数耗时；不同注意力层注入配置。
  - 5 项定量消融 + 1 组定性消融。
- **充分性判断**：
  - 覆盖了定量 benchmark、定性对比、效率分析和主要模块消融，整体较完整。
  - 但仍有不足：缺少多次运行方差或置信区间；消融主要报告单组自动指标；未报告用户研究；与部分静态世界生成方法比较时，动态维度天然为 0，比较对象存在异质性；对最新动态世界方法的全面定量对比仍有限。
- **公平性注意点**：
  - 使用公开自动指标，具有一定客观性。
  - 但不同方法的输入设置、生成视角数量、渲染协议、是否使用动态先验等可能不完全一致；论文未详细讨论所有基线的公平重训练/调参情况。
  - 某些结论依赖定性图，自动指标与人类感知之间可能存在偏差。

### 6. 论文的主要结论与发现

- DYN WORLD 能从单张图像生成较大规模、多视角一致的动态 3D 世界，包含多样物体运动与动态纹理。
- Spatial Token Memory 能通过 3D 几何重投影在注意力层共享运动上下文，显著改善跨视角运动一致性，包括非重叠视角。
- 相比顺序生成管线，并行生成带来约 **10 倍加速**：从约 3 小时降至 **15–30 分钟**；8 视角 16 帧设置下为 18–22 分钟。
- 定量上，DYN WORLD 在 WorldScore Overall 上达到 **48.90**，在 VideoScore 上 CLIP 24.55、VQ 2.781、TC 2.447、TA 2.997、FC 2.235，优于所列 MOTIA、VACE、DynVoyager 等基线。
- 消融表明：Spatial Token Memory、3D token 几何、深度对齐、背景补全和前景 Gaussian 均对最终质量或一致性有贡献。
- 仅在部分注意力层注入 memory 可在较小 FID 增幅下进一步降低约 10 分钟耗时，体现效率-质量可调。

### 7. 优点

- **方法创新性**：将视频生成器 KV tokens 与 3D 几何位置结合，用 token 级注意力共享替代顺序 outpainting 或噪声混合，思路新颖。
- **并行性**：多视角视频可同时生成，直接针对现有顺序世界生成管线的效率瓶颈。
- **跨视角一致性机制更灵活**：通过 3D 反投影/重投影传播上下文，不要求视角间有图像重叠，优于仅依赖重叠区域噪声混合的 stitching 方法。
- **几何校准设计**：利用静态 3D 世界渲染深度对逐视角视频深度做尺度-偏移对齐，提升 token 3D 位置的一致性。
- **动态表示解耦**：背景采用静态几何+时变颜色，前景采用全时变 Gaussian，符合背景/前景动态特性差异。
- **实验较系统**：包含两个 benchmark、多类基线、效率分析和多项消融，结论有较好支撑。
- **效率提升显著**：约一个数量级的加速对实际应用具有吸引力。

### 8. 不足与局限

- **作者自述局限**：
  - 依赖历史视角 KV tokens 维持 3D 一致性，但 **KV token 生命周期管理**尚未优化，memory 可能随生成增长。
  - token 几何估计依赖外部深度模型，对不准确深度预测敏感。
- **实验覆盖与偏差风险**：
  - 缺少统计显著性分析、误差条和多次运行结果。
  - 缺少用户研究或人工偏好评估。
  - 与静态世界方法在动态指标上比较存在天然不对称；部分基线可能并非同一任务设置。
  - 定量对比方法数量仍有限，未覆盖所有最新动态世界生成方法。
  - 主要展示 512×512、37 帧、有限视角设置；长时序、大范围相机轨迹、复杂动态几何下的扩展性未充分验证。
- **应用限制**：
  - 生成时间 15–30 分钟仍非实时；距离交互式实时世界生成有差距。
  - 依赖单图初始化和逐视角 outpainting，误差可能沿相机路径累积。
  - 动态前景 Gaussian 逐帧参数化，存储与优化成本可能随帧数和视角数增加。
  - 背景假设恒定深度/法线，可能限制具有复杂几何变化的动态场景。
  - 训练/微调数据、训练成本和复现细节在正文中不完整，需依赖补充材料。

（完）
