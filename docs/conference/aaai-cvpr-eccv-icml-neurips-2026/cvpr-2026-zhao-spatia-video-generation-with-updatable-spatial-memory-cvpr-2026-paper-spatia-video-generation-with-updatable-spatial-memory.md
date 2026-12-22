---
title: "Spatia: Video Generation with Updatable Spatial Memory"
title_zh: Spatia：具有可更新空间记忆的视频生成
authors: "Zhao, Jinjing, Wei, Fangyun, Liu, Zhening, Zhang, Hongyang, Xu, Chang, Lu, Yan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Zhao_Spatia_Video_Generation_with_Updatable_Spatial_Memory_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 6.0
evidence: 维护可更新三维空间记忆以提升长时一致性的视频生成框架
tldr: 现有视频生成模型受限于视频信号稠密高维，难以维持长时空间与时间一致性。本文提出Spatia框架，显式保留三维场景点云作为持久空间记忆，并以视觉SLAM持续更新，通过动静态解耦设计在生成中保持空间一致性同时保留真实动态。实验表明该方法提升了长视频一致性，并支持显式相机控制与三维感知交互编辑，为几何可控视频生成提供了新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 649, \"height\": 366}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 649, \"height\": 366}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 690, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 690, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 690, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 690, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 690, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 690, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 1, \"index\": 9, \"width\": 690, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 1, \"index\": 10, \"width\": 690, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 1, \"index\": 11, \"width\": 426, \"height\": 421}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 1, \"index\": 12, \"width\": 692, \"height\": 390}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 1, \"index\": 13, \"width\": 692, \"height\": 390}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 1, \"index\": 14, \"width\": 692, \"height\": 390}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 1, \"index\": 15, \"width\": 619, \"height\": 349}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 1, \"index\": 16, \"width\": 622, \"height\": 351}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 1, \"index\": 17, \"width\": 470, \"height\": 265}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 1, \"index\": 18, \"width\": 649, \"height\": 366}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 1, \"index\": 19, \"width\": 649, \"height\": 366}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 1, \"index\": 20, \"width\": 1206, \"height\": 945}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 1, \"index\": 21, \"width\": 748, \"height\": 561}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 1, \"index\": 22, \"width\": 406, \"height\": 411}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 1, \"index\": 23, \"width\": 690, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 1, \"index\": 24, \"width\": 690, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 1, \"index\": 25, \"width\": 690, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 1, \"index\": 26, \"width\": 690, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 4, \"index\": 27, \"width\": 532, \"height\": 300}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 4, \"index\": 28, \"width\": 538, \"height\": 304}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 4, \"index\": 29, \"width\": 465, \"height\": 303}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 4, \"index\": 30, \"width\": 666, \"height\": 376}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 4, \"index\": 31, \"width\": 1248, \"height\": 704}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 4, \"index\": 32, \"width\": 590, \"height\": 333}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 4, \"index\": 33, \"width\": 612, \"height\": 363}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 4, \"index\": 34, \"width\": 538, \"height\": 303}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 4, \"index\": 35, \"width\": 538, \"height\": 303}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 4, \"index\": 36, \"width\": 468, \"height\": 264}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 4, \"index\": 37, \"width\": 612, \"height\": 354}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 4, \"index\": 38, \"width\": 612, \"height\": 345}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-039.webp\", \"caption\": \"\", \"page\": 4, \"index\": 39, \"width\": 612, \"height\": 350}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-040.webp\", \"caption\": \"\", \"page\": 4, \"index\": 40, \"width\": 612, \"height\": 348}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-041.webp\", \"caption\": \"\", \"page\": 4, \"index\": 41, \"width\": 612, \"height\": 349}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-042.webp\", \"caption\": \"\", \"page\": 4, \"index\": 42, \"width\": 612, \"height\": 350}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-043.webp\", \"caption\": \"\", \"page\": 6, \"index\": 43, \"width\": 495, \"height\": 388}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-spatia-video-generation-with-updatable-spatial-memory-cvpr-2026-paper/fig-044.webp\", \"caption\": \"\", \"page\": 6, \"index\": 44, \"width\": 406, \"height\": 410}]"
motivation: 视频生成模型难以在长时生成中保持空间与时间一致性。
method: 以三维点云作为持久空间记忆并用视觉SLAM迭代更新，结合动静态解耦生成视频片段。
result: 提升长时空间一致性，并支持显式相机控制与三维感知编辑。
conclusion: 为几何一致且可交互控制的视频生成提供了记忆增强框架。
---

## Abstract
Existing video generation models struggle to maintain long-term spatial and temporal consistency due to the dense, high-dimensional nature of video signals. To overcome this limitation, we propose Spatia, a spatial memory-aware video generation framework that explicitly preserves a 3D scene point cloud as persistent spatial memory. Spatia iteratively generates video clips conditioned on this spatial memory and continuously updates it through visual SLAM. This dynamic-static disentanglement design enhances spatial consistency throughout the generation process while preserving the model's ability to produce realistic dynamic entities. Furthermore, Spatia enables applications such as explicit camera control and 3D-aware interactive editing, providing a geometrically grounded framework for scalable, memory-driven video generation.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：视频生成模型难以在长时、多片段生成中保持长期空间与时间一致性。核心原因是视频信号稠密、高维：论文举例，5 秒 480P、24 FPS 的视频有 120 帧，经空间 16×、时间 4× 下采样后约 36,000 个时空 token，而同等 token 数在 LLM 中约可表示 27,000 个词。因此视频模型无法像 LLM 那样直接关注全部历史 token。
- **整体含义**：作者提出 **Spatia**，一种“空间记忆感知”的视频生成框架。它显式维护一个 **3D 场景点云**作为持久空间记忆，并在迭代生成中通过视觉 SLAM 持续更新。该设计实现动态–静态解耦：静态场景由点云记忆锚定，动态实体由生成模型产生，从而在保持动态内容真实性的同时增强长期空间一致性。
- **应用意义**：除长时视频生成外，Spatia 还支持显式相机控制、多视角空间一致生成和 3D 感知交互编辑，为几何可控、记忆驱动的视频生成提供框架。

## 2. 方法论

### 2.1 核心思想

- 将视频生成建模为多模态条件生成问题，条件包括：文本指令、空间记忆（3D 场景点云）、时间上下文（初始图像或前序视频片段）。
- 生成过程分两步迭代：
  1. 基于当前空间记忆、前序片段、参考帧和文本生成新视频片段；
  2. 用新生成帧和已有帧更新 3D 场景点云，使后续生成与演化场景保持几何一致。
- **动态–静态解耦**：点云只表示静态场景；动态实体不写入空间记忆，而由视频生成模型生成，从而避免动态物体污染长期几何记忆。

### 2.2 训练数据构造与预处理

- 训练视频 \(V\) 被拆分为三部分：
  \[
  V=\{T\}_N \cup \{P\}_M \cup \{C\}_O
  \]
  其中 \(\{T\}_N\) 为目标帧集合，\(\{P\}_M\) 为紧邻目标片段的前序片段，\(\{C\}_O\) 为候选帧集合。
- **视角特定场景点云估计**：
  - 从候选帧中随机采样一帧，用 **MapAnything** 估计场景点云 \(S\)。
  - 若视频含动态实体，先用 **Keye-VL-1.5** 识别动态实体并生成文本提示，再用 **ReferDINO** 分割移除动态实体，保证点云只包含静态场景。
  - 用 MapAnything 估计所有帧的相机位姿 \(\{\theta_T\}_N,\{\theta_P\}_M,\{\theta_C\}_O\)。
  - 将各相机位姿应用于点云 \(S\)，渲染得到各帧对应的视角特定点云序列 \(\{S_T\}_N,\{S_P\}_M,\{S_C\}_O\)。
- **参考帧检索**：
  - 基于目标帧与候选帧的场景点云计算空间对应关系，检索与目标片段空间重叠最大的最多 \(K\) 帧作为参考帧 \(\{R\}_K\)。
  - 论文提到使用 IoU 阈值 \(\varepsilon\) 判断候选帧与目标帧的空间重叠。

### 2.3 网络架构

- 骨干网络初始化自 **Wan2.2**，约 5B 参数。
- 输入 token 包括：
  - 目标视频 token \(X_T\)；
  - 前序视频 token \(X_P\)；
  - 参考帧 token \(X_R\)；
  - 目标场景投影视频 token \(X_{ST}\)；
  - 前序场景投影视频 token \(X_{SP}\)；
  - 文本 token \(X_{\text{text}}\)。
- 点云序列被投影到 2D 图像平面，缺失像素填零，再经视频编码器编码。
- 网络包含 8 个 block，每个 block 由 **1 个 ControlNet block 与 4 个主 block 并行**组成：
  - 主 block 沿用 Wan2.2 设计，包含 self-attention、cross-attention 和 FFN；
  - ControlNet block 结构相同，并在 FFN 后加 MLP projector；
  - 第一个 ControlNet block 处理 \(X_{SP}\) 与 \(X_{ST}\) 的拼接，输出经投影后注入对应主 block；
  - 文本 token 通过 cross-attention 注入；
  - 参考帧、前序视频 token 和噪声目标 token 在主 block 中处理。

### 2.4 训练目标

- 采用 **Flow Matching**。给定目标视频 token \(X_T\)，从 logit-normal 分布采样 \(t\in[0,1]\)，噪声 \(x_0\sim\mathcal{N}(0,I)\)，构造中间样本：
  \[
  x_t=(1-t)x_0+tX_T
  \]
- 模型预测速度场 \(v_t\)，最小化与真实速度 \(u_t=dx_t/dt\) 的均方误差：
  \[
  \mathcal{L}=\mathbb{E}_{t,x_0,X_T}\|v_t-u_t\|^2
  \]
- 训练分两阶段：
  1. 冻结主网络，训练 ControlNet blocks 8,000 次迭代；
  2. 冻结 ControlNet blocks，用 LoRA（rank=64）微调主 blocks 5,000 次迭代。

### 2.5 推理流程

- 第一轮：用户提供初始图像，Spatia 估计初始 3D 场景点云；用户给定文本指令和相机路径，沿路径渲染点云投影视频，条件生成 clip-1。
- 后续轮：
  1. 用此前所有生成帧通过 MapAnything 更新空间记忆点云；
  2. 用户基于更新后的场景指定新文本和相机路径；
  3. 检索参考帧，结合前序片段和新的点云投影视频生成下一片段。
- 默认首轮生成 81 帧，后续每轮生成 72 帧，并以 9 个已生成帧为条件。
- 相机控制是显式几何控制：直接将相机路径应用于 3D 点云并渲染 2D 点云序列作为条件，而非把相机轨迹编码进隐特征。
- 3D 感知交互编辑：用户可在生成前修改或删除点云中的物体，编辑会反映到生成视频中。

## 3. 实验设计

### 3.1 数据集与 Benchmark

- **WorldScore benchmark**：
  - 提供 3,000 个 text/image-to-video 测试样本；
  - 包含静态与动态视觉质量、相机控制、物体控制、内容对齐、3D 一致性、照片一致性、风格一致性、主体质量、运动指标等。
- **RealEstate 测试集**：
  - 随机采样 100 个视频，以首帧为条件图像生成视频；
  - 与原始视频比较 PSNR、SSIM、LPIPS。
- **记忆机制评估**：
  - 从 WorldScore 随机选 100 个样本；
  - 设计闭环视频：相机轨迹使最终帧回到初始视角；
  - 比较最终帧与初始图像的 PSNR\(_C\)、SSIM\(_C\)、LPIPS\(_C\) 及 Match Accuracy。
- **长时生成评估**：
  - 自回归生成 2、4、6 个片段；
  - 相机左右移动并回到原视角，比较空间一致性和视觉质量。
- **点云密度消融**：
  - 用不同体素立方体边长 \(d\) 下采样点云，评估 RealEstate 上的视觉质量。

### 3.2 对比方法

- **静态场景生成模型**：WonderJourney、InvisibleStitch、WonderWorld、Voyager。
- **基础视频生成模型**：VideoCrafter2、EasyAnimate、Allegro、CogVideoX-I2V、Vchitect-2.0、LTX-Video、Wan2.1。
- **RealEstate 对比**：SEVA、VMem、ViewCrafter、FlexWorld、Voyager。
- **记忆机制对比**：ViewCrafter、FlexWorld、Voyager。
- **长时生成对比**：Wan2.2（5B），以每段最后一帧作为下一段起始帧。

## 4. 资源与算力

- 训练使用 **64 × AMD MI250 GPU**，batch size 为 64。
- 两阶段训练：
  - ControlNet blocks：8,000 次迭代，学习率 \(1\times10^{-5}\)；
  - LoRA 微调主 blocks：5,000 次迭代，学习率 \(1\times10^{-4}\)。
- 骨干模型为 Wan2.2，约 5B 参数；训练数据为 RealEstate 40K 视频和 SpatialVID HD 子集 10K 视频，分辨率 720P。
- 论文未明确报告总训练墙钟时间、GPU 小时数或推理成本。

## 5. 实验数量与充分性

- 主要实验包括：
  - WorldScore 视觉质量对比（Table 1）；
  - RealEstate 视觉质量对比（Table 2）；
  - 闭环记忆机制评估（Table 3）；
  - 场景投影视频与参考帧的消融（Table 4，4 种组合）；
  - 参考帧数量消融（Table 5，\(K=1,3,5,7\)）；
  - 长时生成对比（Table 6，2/4/6 个片段）；
  - 点云密度消融（Table 7，4 种体素边长）。
- **充分性评价**：
  - 覆盖了视觉质量、空间记忆、长时生成、相机控制、参考帧数量和点云密度等关键维度，实验设计较系统；
  - 闭环记忆评估和长时自回归评估较有针对性；
  - 但部分评估仅基于 100 个样本的子集，统计显著性未报告；
  - 缺少动态实体分割消融、SLAM 更新与不更新对比、ControlNet 结构消融、不同动态复杂度/室外大规模场景测试、失败案例和用户研究；
  - 对比公平性需谨慎：静态场景模型不能生成动态实体，基础视频模型通常无持久记忆；部分 baseline 无法接受 WorldScore 控制信号，故改用 RealEstate 测试集。Spatia 使用了较强 Wan2.2 5B 骨干和额外几何条件，比较并非完全同条件。

## 6. 主要结论与发现

- Spatia 在 WorldScore 上取得最高 Average Score：69.73；Static Score 72.63，Dynamic Score 66.82。动态分数优于基础视频生成模型，Average 也优于静态场景模型和基础视频模型。
- 在 RealEstate 上，Spatia 的 PSNR 18.58、SSIM 0.646、LPIPS 0.254，优于 SEVA、VMem、ViewCrafter、FlexWorld、Voyager。
- 闭环记忆评估中，Spatia 的 PSNR\(_C\) 19.38、SSIM\(_C\) 0.579、LPIPS\(_C\) 0.213、Match Accuracy 0.698，均优于 ViewCrafter、FlexWorld、Voyager，说明空间记忆能提升回到原视角时的一致性。
- 消融显示：同时使用场景投影视频和参考帧效果最好；仅用参考帧提升有限，场景投影视频对相机控制和记忆一致性贡献明显。
- 参考帧数量从 1 增加到 7 时性能持续提升，超过 7 后无明显收益。
- 长时生成中，Spatia 在 2/4/6 个片段下均显著优于 Wan2.2，空间一致性和相机控制指标下降更慢。
- 点云密度越高，视觉质量越好；增大体素边长可降低存储，但会损失细粒度空间引导并导致质量下降。
- 总体结论：显式、可更新的 3D 点云空间记忆能有效增强长时空间一致性，同时保留动态生成能力，并支持显式相机控制和 3D 编辑。

## 7. 优点

- **动态–静态解耦清晰**：静态场景由点云记忆锚定，动态实体由生成模型产生，避免传统静态场景生成方法无法生成动态内容的问题。
- **几何基础明确**：相机控制通过点云投影视频显式实现，比将相机轨迹编码为隐特征更直观、更可解释。
- **记忆可更新**：利用视觉 SLAM/MapAnything 迭代更新场景点云，支持长时生成和重访场景。
- **支持 3D 感知交互编辑**：可在生成前删除或修改点云物体，编辑直接反映到视频中。
- **架构设计合理**：ControlNet 并行分支注入空间条件，LoRA 微调主网络，兼顾条件控制与生成质量。
- **实验较系统**：包含视觉质量、记忆闭环、长时生成、参考帧数量和点云密度等多维消融，指标较全面。
- **结果有竞争力**：在 WorldScore Average、RealEstate 和闭环记忆指标上均取得较好结果，长时生成优势明显。

## 8. 不足与局限

- **依赖外部几何与分割模型**：点云估计依赖 MapAnything，动态实体移除依赖 Keye-VL-1.5 和 ReferDINO；这些模块的误差会传播到空间记忆，影响后续生成。
- **空间记忆仍可能漂移**：迭代更新依赖视觉 SLAM/几何估计，长序列中累积误差、遮挡和视角变化可能导致点云不一致。
- **动态实体不进入记忆**：虽然实现动态–静态解耦，但动态物体的长期身份、交互和重访一致性可能受限；方法主要针对静态场景记忆。
- **需要用户指定相机轨迹**：推理不是完全自动，依赖用户交互输入；相机路径质量会影响生成结果。
- **计算与存储成本**：高密度点云质量更好但存储更大；训练需 64 张 AMD MI250，推理多轮迭代成本未充分报告。
- **评估覆盖有限**：记忆和长时评估使用 100 个样本子集；缺少大规模场景、复杂动态、失败案例、用户研究和统计显著性分析。
- **公平性风险**：与静态场景模型、基础视频模型及不同控制能力的 baseline 比较时，条件设置不完全一致；Spatia 使用 5B Wan2.2 骨干和额外几何条件，优势部分可能来自更强骨干。
- **部分指标并非全面领先**：例如 WorldScore 的 Object Ctrl 指标上 Spatia 低于部分静态场景方法，说明对象级控制/编辑能力仍有提升空间。
- **应用限制**：需要初始图像和点云估计；对动态物体、反光/透明材质、大视角变化和长时闭环场景的鲁棒性仍需进一步验证。

（完）
