---
title: "RhymeFlow: Training Free Acceleration for Video Generation with Asynchronous Denoising Flow Scheduling"
title_zh: RhymeFlow：基于异步去噪流调度的视频生成免训练加速
authors: "Chensheng Dai, Shengjun Zhang, Yifan Li, Zhang Zhang, Zheng Zhu, Yueqi Duan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/10001.pdf"
tags: ["query:token-accel"]
score: 8.0
evidence: 面向扩散Transformer视频生成的免训练异步去噪调度加速
tldr: 基于DiT的视频生成因3D注意力二次复杂度而推理代价高昂，现有稀疏注意力与KV缓存加速仍要求每帧在所有时间步完成完整去噪。论文提出RhymeFlow，利用相邻帧内容与运动的相关性，异步调度关键帧与非关键帧的去噪流。实验表明该方法在免训练条件下显著降低推理延迟并保持生成质量，为视频生成实时化提供了新的调度视角。
source: ECCV-2026-Accepted-Program
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-cf1d9206df7402c39f7f0bb4/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 372, \"height\": 348}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-cf1d9206df7402c39f7f0bb4/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 513, \"height\": 388}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-cf1d9206df7402c39f7f0bb4/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 420, \"height\": 387}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-cf1d9206df7402c39f7f0bb4/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 421, \"height\": 397}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-cf1d9206df7402c39f7f0bb4/fig-005.webp\", \"caption\": \"\", \"page\": 10, \"index\": 5, \"width\": 2166, \"height\": 242}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-cf1d9206df7402c39f7f0bb4/fig-006.webp\", \"caption\": \"\", \"page\": 10, \"index\": 6, \"width\": 2166, \"height\": 242}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-cf1d9206df7402c39f7f0bb4/fig-007.webp\", \"caption\": \"\", \"page\": 10, \"index\": 7, \"width\": 2166, \"height\": 242}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-cf1d9206df7402c39f7f0bb4/fig-008.webp\", \"caption\": \"\", \"page\": 10, \"index\": 8, \"width\": 2166, \"height\": 242}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-cf1d9206df7402c39f7f0bb4/fig-009.webp\", \"caption\": \"\", \"page\": 10, \"index\": 9, \"width\": 2166, \"height\": 242}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-cf1d9206df7402c39f7f0bb4/fig-010.webp\", \"caption\": \"\", \"page\": 10, \"index\": 10, \"width\": 2166, \"height\": 242}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-cf1d9206df7402c39f7f0bb4/fig-011.webp\", \"caption\": \"\", \"page\": 10, \"index\": 11, \"width\": 2608, \"height\": 291}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-cf1d9206df7402c39f7f0bb4/fig-012.webp\", \"caption\": \"\", \"page\": 10, \"index\": 12, \"width\": 2611, \"height\": 291}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-cf1d9206df7402c39f7f0bb4/fig-013.webp\", \"caption\": \"\", \"page\": 14, \"index\": 13, \"width\": 2934, \"height\": 934}]"
motivation: 现有视频生成加速方法仍受限于每帧在每个去噪时间步都需完整密集计算的流程约束。
method: 提出免训练框架RhymeFlow，利用帧间内容与运动相关性异步调度各帧的去噪流与关键帧传播。
result: 在保持视频生成质量的前提下显著降低推理延迟与计算开销。
conclusion: 跨帧异步去噪调度为扩散Transformer视频生成的免训练加速提供了有效方案。
---

## Abstract
Video generation models based on Diffusion Transformers (DiTs) have achieved remarkable performance in video synthesis, yet they suffer from high inference latency and computational costs due to the quadratic complexity of 3D attention. Existing acceleration methods primarily reduce computational complexity within each individual denoising steps through techniques such as sparse attention and KVcaching. However, they rigidly adhere to the inherent constraint of the standard diffusion pipeline: every frame in the target video sequence must be subjected to a complete, dense denoising process across all diffusion timesteps. We observe that due to the corresponding contents and motions among adjacent frames, when keyframes with critical semantic transitions are anchored, the intermediate states of others often follow more predictable trajectories, which indicates that such uniform, dense denoising process is inherently redundant for natural video data. To this end, we introduce RhymeFlow, a training-free framework that decouples the denoising trajectories of different frames. Specifically, we first identify a sparse set of pivotal key frames that dominate the latent semantic evolution. Then, only these keyframes undergo dense, step-by-step denoising to ensure structural integrity, while non-keyframes progressively skip denoising steps to minimize computational cost. Since skipped intermediate states of non-keyframes break the temporal coherence in keyframe denoising steps, leading to visual degradation, we further introduce a latent trajectory projection module, which enables keyframes to interact with a complete and temporally consistent sequence representation. Extensive experiments on current DiT-based video generation models demonstrate our method outperforms existing acceleration baselines with higher inference speed and better visual quality.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：基于 Diffusion Transformer（DiT）的视频生成模型在高质量视频合成上表现突出，但 3D 时空注意力的二次复杂度叠加数十个去噪时间步，导致推理延迟和计算成本极高。
- **现有加速的局限**：稀疏注意力、KV-cache、量化/Token 剪枝等方法主要降低**单个去噪步内部**的计算复杂度，但仍默认一个刚性约束：目标视频的**每一帧都必须在所有扩散时间步上完成完整、密集的去噪**。
- **核心观察**：自然视频相邻帧在内容和运动上高度相关；当少数承载关键语义/结构变化的关键帧被锚定后，非关键帧的中间潜状态往往沿可预测轨迹演化。因此，对所有帧统一分配完整去噪计算存在内在冗余。
- **整体含义**：论文提出 **RhymeFlow**，一种免训练框架，把加速维度从“步内稀疏”扩展到“跨帧、跨时间步的异步去噪调度”：关键帧完整去噪，非关键帧渐进跳步，并通过潜轨迹投影维持时间一致性。其目标是提供一种与现有稀疏注意力等方法正交的通用加速范式。

## 2. 方法论

### 2.1 核心思想

- 将不同帧的去噪轨迹解耦，为关键帧与非关键帧分配**异构去噪日程**。
- 关键帧：执行完整、逐步的密集去噪，保证结构完整性和高保真度。
- 非关键帧：在部分时间步跳过完整网络前向，直接前推多个去噪步，以降低计算成本。
- 为弥补跳步造成的时序上下文缺失，引入轻量级**潜轨迹投影模块**，在关键帧更新时估计非关键帧被跳过的中间潜状态。

### 2.2 顺序关键帧选择

- 设扩散潜空间中有 \(N\) 个潜帧，第 \(i\) 帧在时间步 \(t\) 的噪声潜变量为 \(z_t^{(i)}\)。
- 由于原始噪声潜变量结构信息弱，先做一次单步去噪预测，得到估计的干净潜变量 \(\hat z_0^{(i)}\)，作为帧间相关性评估代理。
- 以视频首帧作为初始关键帧集合 \(K\)，随后沿时间轴顺序遍历候选帧。
- 对候选帧 \(\hat z_0^{(j)}\) 与其最近的前序关键帧 \(\hat z_0^{(k)}\) 计算余弦相似度 \(\psi_{\text{sim}}\)；若相似度低于阈值 \(\tau\)，则将该候选帧加入关键帧集合：
  - 即 \(K \leftarrow K \cup \{\hat z_0^{(j)}\}\)，否则保持 \(K\) 不变。
- 该策略使关键帧优先落在潜语义发生显著变化的位置，而非随机或均匀采样。

### 2.3 异步去噪流调度

- **初始同步 Warm-up**：前 \(T_w\) 个去噪步对所有帧执行标准全注意力更新。早期步主要负责全局构图、运动先验和色彩基调，跳过计算容易造成不可恢复伪影。
- **渐进异步调度**：根据时间步分段设置非关键帧跳步跨度：
  - 在较高噪声阶段 \(T_{\text{mid}} < t \le T-T_w\)，使用较小跳步 \(n_{\text{small}}\)；
  - 在较低噪声阶段 \(t \le T_{\text{mid}}\)，使用较大跳步 \(n_{\text{large}}\)；
  - 满足 \(n_{\text{small}} < n_{\text{large}}\)，例如 \(n_{\text{small}}=2\)、\(n_{\text{large}}=3\)。
- 这样在高噪声、结构敏感阶段保守跳步，在低噪声、细节平滑阶段更激进跳步。
- **关键帧更新**：每次推进一个标准去噪步，从 \(z_t^{(k)}\) 到 \(z_{t-1}^{(k)}\)。
- **非关键帧更新**：一次计算直接前推 \(n_{\text{skip}}\) 步，从 \(z_t^{(k)}\) 跳到 \(z_{t-n_{\text{skip}}}^{(k)}\)，跳过中间时间步。
- **Rhythmic Points**：关键帧与非关键帧的步长周期性重合时，执行全帧同步更新和全局 3D 注意力，重新校准非关键帧轨迹并限制误差累积。

### 2.4 潜轨迹投影

- 当关键帧在中间时间步 \(\tau \in [t-n_{\text{skip}}+1, t-1]\) 需要更新时，非关键帧在 \(\tau\) 的潜状态并未显式计算。
- 利用 Rectified Flow 中 ODE 轨迹近似线性的性质，对非关键帧进行线性插值：
  - \(\hat z_\tau^{(j)} = (1-\alpha) z_{t_{\text{start}}}^{(j)} + \alpha z_{t_{\text{end}}}^{(j)}\)
  - 其中 \(\alpha = (t_{\text{start}}-\tau)/(t_{\text{start}}-t_{\text{end}})\)。
- 基于投影状态即时计算 Key/Value，使关键帧能够关注到完整且时间一致的序列表示；投影表示仅作为临时上下文使用，随后丢弃。

### 2.5 KV-Cache 管理

- 为每个 DiT 层维护逐层滚动缓存，保存每个非关键帧最近两次注意力输出及时间索引。
- 缓存的是**注意力后隐藏状态**，而非原始输入 Key-Value，因为这些表示已整合全帧上下文信息。
- 对跳过时间步的中间状态采用插值投影临时提供 KV，避免持久存储大量中间状态，从而控制显存峰值。

### 2.6 与步内稀疏注意力的正交性

- RhymeFlow 作用于**跨时间步的帧级调度**，决定哪些帧参与当前步计算；SVG/SAP 等作用于**单步内的 Token 级稀疏注意力**。
- 可将 RhymeFlow 的帧级掩码 \(M_{\text{Rhyme}}\) 与 SAP 的 Token 级掩码 \(M_{\text{SAP}}\) 逐元素相乘，形成组合掩码：
  - \(M_{\text{combined}} = M_{\text{Rhyme}} \odot M_{\text{SAP}}\)。
- 从而先剪枝被跳过的非关键帧计算，再对剩余活跃帧进行 Token 级稀疏化，实现复合加速。

## 3. 实验设计

- **模型与场景**：
  - Wan2.1-T2V-v1.3B-Diffusers：81 帧、720p，潜空间 21 帧，每帧 3600 个 Token。
  - CogVideoX-v1.5-T2V：81 帧、720p，3D 全注意力，11 个潜帧，每帧 4080 个 Token。
  - HunyuanVideo：用于高动态视频片段的质量与效率评估。
- **Prompt / Benchmark**：
  - 文本到视频提示来自 Penguin Benchmark，并使用 VBench 的提示优化流程处理。
  - 质量评估使用 VBench 的 Subject Consistency、Imaging Quality 等指标。
  - 保真度指标包括 PSNR、SSIM、LPIPS；效率指标为扩散过程平均推理延迟和加速比。
- **对比方法**：
  - Wan2.1：SpargeAttn、SVG、SAP，以及 Ours+SAP 组合。
  - CogVideoX-v1.5：MInference、PAB、SVG，以及 Ours+SAP 组合。
  - HunyuanVideo：SVG、SAP、EasyCache、DiCache、VGDFR，以及 Ours+SAP。
- **消融与专项分析**：
  - 调度参数：不同 warm-up 步数 \(T_w\) 与关键帧数量 \(M\) 的 9 组配置。
  - 关键帧选择策略：Random、First、Uniform 与本文内容感知策略。
  - 架构组件：去掉渐进调度、去掉潜轨迹投影。
  - KV-Cache 管理：无 KV-Cache 与本文滚动缓存的延迟、平均显存和峰值显存对比。
  - 潜状态误差分析：关键帧、非关键帧、投影非关键帧的 MSE 及 PSNR。
  - 用户研究：82 名参与者、双盲偏好测试，比较 Ours 与 SVG、SAP、Dense。

## 4. 资源与算力

- 文中明确说明所有实验在**单张 NVIDIA A800 GPU** 上执行。
- 方法是**免训练**的，不需要额外训练或微调，因此没有训练时长。
- 文中未报告总实验推理时长、总 GPU 小时数、CPU 配置或多次运行统计；仅报告了部分实验的延迟和显存峰值，例如 Wan2.1 上 Ours 峰值显存 42.6 GB、无 KV-Cache 时 49.9 GB、原模型 44.3 GB。
- 因此，算力信息只能确认硬件型号与单卡环境，无法从论文中精确核算总计算成本。

## 5. 实验数量与充分性

- 论文包含约 **8 组表格实验/分析**，外加定性视觉对比、潜状态误差曲线和用户研究：
  - 调度参数权衡表 1 组，含 9 种配置；
  - 两个主要模型上的 SOTA 对比表 2 组；
  - HunyuanVideo 对比表 1 组；
  - 关键帧选择、架构组件、KV-Cache、潜状态分析等消融表约 4 组；
  - 用户研究表 1 组，覆盖 3 类比较和 3 个维度。
- **充分性**：
  - 覆盖多个主流 DiT 视频模型、多个训练无关加速基线、多种质量与效率指标。
  - 消融覆盖关键帧选择、渐进调度、潜轨迹投影、KV-Cache 和误差分析，能支撑核心设计。
  - 用户研究采用双盲和统计检验，增强了主观质量结论的可信度。
- **公平性与客观性**：
  - 使用统一单卡 A800 环境，基线尽量采用官方配置和架构兼容设置。
  - 但并非所有基线都在所有模型上比较；Ours+SAP 中将 SAP 稀疏率从 0.3 放宽到 0.5，属于为组合加速做的调整。
  - PSNR/SSIM/LPIPS 是相对于未加速 Dense 基线输出计算的，衡量的是“保真度”而非绝对生成质量；VBench 仅报告部分维度。
  - Prompt 数量、随机种子、多次运行方差和置信区间未充分报告；除用户研究外，缺少统计显著性分析。
  - 部分表格配置存在不一致之处，例如默认配置 \(M=4\)，但关键帧选择消融写为 \(M=7\)；不同表格中 Ours 的 PSNR/加速比也有差异，论文未完全解释。

## 6. 主要结论与发现

- RhymeFlow 在免训练条件下实现了较好的效率—质量权衡：
  - Wan2.1 上默认配置 \(T_w=8, M=4\)：延迟从 993.5 s 降至 650.4 s，约 **1.53×** 加速；PSNR 26.291、SSIM 0.783、LPIPS 0.168、SubConsistency 0.8831、ImgQual 0.6706。
  - CogVideoX-v1.5 上达到 **1.78×** 加速，PSNR 26.890、SSIM 0.852、LPIPS 0.142、SubConsistency 0.986。
  - HunyuanVideo 高动态片段上达到 **2.26×** 加速，PSNR 26.34、SSIM 0.918、LPIPS 0.060。
- 与 SVG、SAP、SpargeAttn、MInference、PAB、EasyCache、DiCache 等相比，RhymeFlow 在多个模型上取得更优或更有竞争力的质量—效率折中。
- 与 SAP 组合后可进一步加速：Wan2.1 约 **1.66×**、CogVideoX-v1.5 约 **1.93×**、HunyuanVideo 约 **2.60×**，验证了跨步调度与步内稀疏注意力的正交性。
- 消融表明：
  - 内容感知关键帧选择显著优于随机、首帧和均匀策略；
  - 去掉潜轨迹投影会导致严重质量崩塌，PSNR 降至 20.630；
  - 去掉渐进调度会同时降低加速比和 PSNR；
  - 滚动 KV-Cache 能在保持加速的同时将峰值显存从 49.9 GB 降至 42.6 GB。
- 用户研究表明：RhymeFlow 在视觉质量、时间一致性和感知偏好上优于 SVG/SAP；与 Dense 的差异在统计上不显著，说明主观上未明显损失质量。

## 7. 优点

- **新加速维度**：从“步内 Token 稀疏”转向“跨帧、跨时间步的异步去噪调度”，与现有稀疏注意力方法正交，可组合使用。
- **免训练、即插即用**：不需要重新训练或微调大规模视频 DiT，工程兼容性较好。
- **内容感知关键帧选择**：基于潜语义变化而非固定位置选择关键帧，比均匀/随机策略更合理。
- **渐进跳步策略**：考虑扩散过程高噪声与低噪声阶段的不同敏感性，在高噪声阶段保守、低噪声阶段激进，符合视频扩散的层级生成特性。
- **轻量级轨迹投影**：利用 Rectified Flow 轨迹近似线性，以低成本线性插值恢复被跳过的上下文，设计简洁且有效。
- **显存管理细致**：滚动缓存只保留最近注意力输出，并即时丢弃临时投影状态，避免跳步带来的显存膨胀。
- **实验覆盖较广**：在 Wan2.1、CogVideoX-v1.5、HunyuanVideo 上验证，包含质量、效率、显存、误差和用户研究等多维评估。
- **定性结果与用户研究结合**：不仅报告 PSNR/SSIM，还通过 VBench 和双盲用户偏好补充感知质量证据。

## 8. 不足与局限

- **加速幅度仍有限**：主要结果为 1.5×—2.6×，距离实时视频生成仍有差距；且加速收益依赖关键帧比例、跳步跨度和 warm-up 设置。
- **线性轨迹假设的适用边界**：潜轨迹投影假设中间状态可线性插值；在剧烈运动、场景切换、遮挡或复杂动态下可能误差增大，论文仅在 HunyuanVideo 高动态片段上做了有限验证。
- **关键帧选择超参数敏感性**：阈值 \(\tau\)、关键帧数量 \(M\)、warm-up 步数 \(T_w\)、\(T_{\text{mid}}\)、\(n_{\text{small}}\)、\(n_{\text{large}}\) 等均影响效果；论文对阈值 \(\tau\) 的具体设置和敏感性分析不充分。
- **额外开销未完全量化**：关键帧选择需要单步去噪预测和相似度计算，投影与缓存也有开销；论文报告的是端到端扩散延迟，但未拆分这些模块的额外成本。
- **实验覆盖有限**：
  - 仅验证文本到视频（T2V），未覆盖图像到视频、视频到视频、长视频生成、更高分辨率或更多帧数。
  - Prompt 集合规模和多样性未明确说明；缺少不同随机种子、多次运行的方差和置信区间。
  - VBench 仅报告部分维度，未给出完整 VBench 排名或绝对质量对比。
- **公平比较存在细节差异**：不同基线并非在所有模型上均有结果；Ours+SAP 调整了 SAP 稀疏率；部分表格配置不一致，可能影响复现和横向比较。
- **应用限制**：方法依赖扩散模型内部潜空间和 3D 注意力结构，对非 DiT 架构或不同采样器/ODE 形式的泛化性尚未验证；在极端动态或语义突变视频上，关键帧稀疏化可能漏检重要变化。
- **资源报告不完整**：仅说明单张 A800，未报告总实验时长、GPU 小时和完整硬件环境，复现成本不易精确估算。

（完）
