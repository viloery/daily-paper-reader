---
title: "DiT as Real-Time Rerenderer: Streaming Video Stylization with Autoregressive Diffusion Transformer"
title_zh: DiT作为实时重渲染器：基于自回归扩散Transformer的流式视频风格化
authors: "Hengye Lyu, Zisu Li, Yue Hong, Yueting Weng, Jiaxin Shi, Hanwang Zhang, Chen Liang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/10496.pdf"
tags: ["query:token-accel"]
score: 8.0
evidence: 蒸馏双向教师模型的实时流式视频风格化扩散Transformer
tldr: 扩散式视频风格化在长视频上难以保持稳定性与一致性，且多步去噪计算成本高昂难以实用。本文提出RTR-DiT，在扩散Transformer上构建流式风格化框架，先在精选视频数据上微调双向教师模型，再蒸馏为自回归学生模型以支持实时逐帧渲染。实验表明该方法在长视频流式场景下兼顾风格一致性与推理效率，为实时视频风格化提供了可落地的蒸馏加速方案。
source: ECCV-2026-Accepted-Program
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-65ab29d6523f7bc038f4bf3b/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 3126, \"height\": 2426}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-65ab29d6523f7bc038f4bf3b/fig-002.webp\", \"caption\": \"\", \"page\": 5, \"index\": 2, \"width\": 6259, \"height\": 3087}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-65ab29d6523f7bc038f4bf3b/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 4415, \"height\": 1982}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-65ab29d6523f7bc038f4bf3b/fig-004.webp\", \"caption\": \"\", \"page\": 10, \"index\": 4, \"width\": 3003, \"height\": 2243}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-65ab29d6523f7bc038f4bf3b/fig-005.webp\", \"caption\": \"\", \"page\": 12, \"index\": 5, \"width\": 2964, \"height\": 2475}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-65ab29d6523f7bc038f4bf3b/fig-006.webp\", \"caption\": \"\", \"page\": 13, \"index\": 6, \"width\": 2649, \"height\": 2220}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-65ab29d6523f7bc038f4bf3b/fig-007.webp\", \"caption\": \"\", \"page\": 13, \"index\": 7, \"width\": 2653, \"height\": 2197}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-65ab29d6523f7bc038f4bf3b/fig-008.webp\", \"caption\": \"\", \"page\": 14, \"index\": 8, \"width\": 3223, \"height\": 1585}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-65ab29d6523f7bc038f4bf3b/fig-009.webp\", \"caption\": \"\", \"page\": 15, \"index\": 9, \"width\": 4466, \"height\": 2342}]"
motivation: 扩散视频风格化处理长视频时稳定性差且多步去噪开销大，难以实时应用。
method: 先微调双向教师扩散Transformer，再蒸馏为自回归学生模型实现流式逐帧渲染。
result: 在长视频上实现稳定一致的实时流式风格化效果。
conclusion: 验证了蒸馏式自回归扩散Transformer在实时视频生成加速上的有效性。
---

## Abstract
Recent advances in video generation models have signifi-cantly accelerated video generation and related downstream tasks. Amongthese, video stylization holds important research value in areas suchas immersive applications and artistic creation, attracting widespreadattention. However, existing diffusion-based video stylization methodsstruggle to maintain stability and consistency when processing long videos,and their high computational cost and multi-step denoising make themdifficult to apply in practical scenarios. In this work, we propose RTR-DiT (DiT as Real-Time Rerenderer), a streaming video stylization frame-work built upon a Diffusion Transformer. We first fine-tune a bidirec-tional teacher model on a curated video stylization dataset, supportingboth text-guided and reference-guided video stylization tasks, and sub-sequently distill it into a few-step autoregressive model via post-trainingwith Self Forcing and Distribution Matching Distillation. Furthermore,we propose a reference-preserving KV cache update strategy that notonly enables stable and consistent processing of long videos, but alsosupports real-time switching between text prompts and reference images.Experimental results show that RTR-DiT outperforms existing meth-ods in both text-guided and reference-guided video stylization tasks, interms of quantitative metrics and visual quality, and demonstrates ex-cellent performance in real-time long video stylization and interactivestyle-switching applications.

---

## 论文详细总结（自动生成）

# 论文总结：RTR-DiT — DiT 作为实时重渲染器

## 1. 核心问题与研究背景

- **研究动机**：视频风格化在沉浸式应用（VR/AR）、影视制作、动画与个性化内容生成中价值显著，但现有基于扩散模型的方法在**长视频**上难以保持**稳定性与时间一致性**，且**多步去噪的高计算成本**使其难以真正落地到实时场景。
- **现有方法的瓶颈**：
  - 基于 LDM（Latent Diffusion Model）的方法（如 Rerender-A-Video、FRESCO、TokenWarping）通常风格化关键帧再做帧传播，存在**帧间不一致**问题，且传播式流程**无法实时化**。
  - 基于 DiT 的方法（如 StyleMaster、VACE）虽在生成质量与一致性上显著优于 LDM，但其 3D 全注意力是**双向时间建模**（每帧依赖过去与未来帧），**无法流式扩展**到实时/长视频场景。
  - 现有实时视频扩散模型多面向**生成**而非**视频到视频（V2V）翻译**，在长时程流式输入下难以维持参考一致性与稳定性。
- **整体含义**：论文将视频风格化重构为**流式、因果、少步**的重渲染问题，提出 RTR-DiT（DiT as Real-Time Rerenderer），实现**文本引导（TV2V）**与**参考图引导（RV2V）**双模式下的实时、稳定、长视频风格化，并支持**实时风格切换**的交互应用。

## 2. 方法论

### 2.1 核心思想
- 先训练一个**双向、多步的 DiT 教师模型**（继承预训练视频扩散模型 Wan 的强生成先验），再通过**自回归化 + 后训练蒸馏**转化为**少步、因果、可流式推理的学生生成器**，配合**参考图保留的 KV Cache 更新策略**实现长视频稳定输出。

### 2.2 数据集构建
- 从互联网收集 **5,000 段视频**（人物、动物、自然场景等）。
- 用 **Qwen3-VL** 生成多组风格化文本提示，用 **Kling** 生成对应的风格化目标视频。
- **TV2V 模式**：以 Qwen3-VL 生成的提示作为文本条件。
- **RV2V 模式**：从目标视频中**随机选一帧**作为参考图，引导文本固定为模板句（"Transfer the video style to match the reference image style..."）。

### 2.3 基座模型与教师训练
- 基座为 DiT 架构的 **Wan** 视频模型；源视频 $V_s$、目标视频 $V_t$ 经 VAE 编码为 $N$ 帧 latent $x_{1:N}$、$z^0_{1:N}$；参考图编码为 $c_{ref}$；文本经 T5 类文本编码器得到 $c_{text}$。
- 噪声化目标 latent $z_t$ 与**源视频 latent 沿通道维拼接**，提供结构/运动/布局先验；RV2V 下参考 latent 经轻量 adapter 后**前置**到 token 序列。
- 采用 **Flow Matching** 目标训练教师（式 1-2）：$\mathcal{L}_{FM}=\mathbb{E}\|v_\theta(z_t,x,c,t)-(z_1-z_0)\|_2^2$，其中 $z_t=(1-t)z_0+t z_1$，条件 $c=\{\varnothing,c_{text}\}$（TV2V）或 $\{c_{ref},c_{text}\}$（RV2V）。

### 2.4 自回归 DiT 与流式改造
- 在 3D 注意力上施加**时间因果掩码**（式 3）：$M_{ij}=0$ 当 $\lfloor j/k\rfloor \le \lfloor i/k\rfloor$，否则 $-\infty$（$k$ 为每 latent 帧的空间 token 数），使每帧仅关注当前与过去帧。
- 采用**固定时间步序列** $\{s_1,\dots,s_K\}$（$K=2$）做少步去噪，得到少步自回归生成器 $G_\phi$。

### 2.5 后训练蒸馏（三件套）
- **Self Forcing / 自 rollout**：训练时以模型**自己生成的历史帧**为条件（式 4），而非 ground-truth 历史，缓解 Teacher Forcing 带来的训练-测试失配与误差累积。
- **分布匹配蒸馏（DMD）**：初始化两个 score 网络（$N_{data}$ 冻结、$N_{gen}$ 可训练），最小化真实分布与生成分布的**反向 KL**（式 5），每次更新 $G_\phi$ 后更新 $N_{gen}$ 5 次。
- **对抗后训练**：在 $N_{gen}$ 上附加分类分支作为判别器 $D$，用标准 GAN 目标（式 6）进一步提升生成质量。

### 2.6 推理：长视频一致性与交互切换
- 采用**滚动 KV Cache**（3D 注意力 + 交叉注意力各设固定长度缓存），新帧追加、超长则移除最旧帧。
- **参考图保留（Reference-Preserving, RP）KV Cache 更新策略**：缓存填满后，**参考图 token 永久锚定在缓存最前端**，其余位置继续滚动，保证后续所有帧持续关注参考图，避免缓存淘汰参考图导致的风格漂移。
- **实时风格切换**：更换文本提示或参考图时，**重新初始化交叉注意力 KV Cache**；3D 注意力缓存**保留最近一帧**以保证过渡平滑；若新条件为参考图则同样锚定于缓存前端。

## 3. 实验设计

### 3.1 数据集与 Benchmark
- **训练**：自建 5,000 视频风格化数据集（Qwen3-VL 提示 + Kling 生成目标视频）。
- **评估**：从 **Pexels** 收集 **50 段视频**构建评测集；统一为 **5 秒、832×640、24 fps**。
- **TV2V**：准备 10 个多样风格提示（如水墨、Minecraft 等），随机文本-视频配对评测。
- **RV2V**：取每段视频**首帧**经 Kling 随机风格变换作为参考图，便于与现有参考引导方法标准化比较。

### 3.2 对比方法
- **TV2V**：Rerender-A-Video、FRESCO、TokenWarping（均为描述性提示，用 Qwen3-VL 生成对应描述提示）。
- **RV2V**：VACE、StyleMaster、商业模型 **Gen-4 Aleph**。

### 3.3 评估指标
- **CLIP-T**（文本-视频相似度；RV2V 中替换为 **CSD-Score** 衡量参考图-帧风格相似度）、**CLIP-F**（帧间时间一致性）、VBench 的 **Aesthetic Quality (AQ)** 与 **Imaging Quality (IQ)**，以及**生成耗时**。

### 3.4 消融与用户研究
- **训练阶段消融**（表 2）：双向教师 vs. 未后训练的因果模型 vs. 完整 RTR-DiT，覆盖 TV2V/RV2V。
- **RP KV Cache 策略消融**（图 6b，定性）。
- **用户研究**（表 3）：12 名参与者、16 组随机比较（每个设置 8 组），按条件/风格对齐、视觉质量、整体偏好三项排序。

### 3.5 应用演示
- 约 **1 分钟长视频**的稳定流式风格化（图 7）。
- **实时风格切换**：动画参考图 → 文本"水墨" → 文本"印象派"（图 8）。
- 基于 RTR-DiT 开发了**手机端 + 服务器实时流式风格化应用**。

## 4. 资源与算力

- **GPU**：文中明确说明——除商业模型外，**所有测试均在单张 H20 GPU 上完成**。
- **训练阶段与步数**：
  - 双向教师微调：**10,000 步**
  - 少步学生初始化：**10,000 步**
  - 后训练蒸馏：**5,000 步**
  - $K=2$（少步数）
- **未明确说明**：训练总 GPU 时长/小时数、训练所用的 GPU 数量（从表述看为单卡）、显存占用、能耗等均**未报告**。

## 5. 实验数量与充分性

- **定量对比**：2 组主表（TV2V 3 个基线、RV2V 3 个基线），共 8 个指标 × 7 个对比条目。
- **消融**：1 组定量（训练阶段 × 2 模式）+ 1 组定性（RP 策略）。
- **用户研究**：1 组（12 人、16 组比较）。
- **定性/可视化**：Fig. 4/5 方法对比、Fig. 6 消融、Fig. 7 长视频、Fig. 8 风格切换。
- **充分性评价**：
  - ✅ 覆盖双模式、多指标、用户主观评测、长视频与交互应用，整体较完整。
  - ⚠️ **对比基线数量偏少**（TV2V 仅 3 个、RV2V 仅 3 个，TV2V 未纳入商业模型或最新 DiT 风格化方法）。
  - ⚠️ **缺少组件级量化消融**：Self Forcing、DMD、对抗训练各自的独立贡献没有拆分定量验证；$K=2$ 的选择仅以一句"最佳权衡"带过，缺少不同 $K$ 值的对比。
  - ⚠️ 评估集仅 **50 段视频**，规模较小；RV2V 参考图仅取目标视频首帧，可能对参考图多样性覆盖不足。
  - ⚠️ 缺乏失败案例分析与鲁棒性/跨域测试。
  - ⚠️ 商业模型对比中"排队时间"以定性描述而非受控测量，公平性略有折扣。

## 6. 主要结论与发现

- **TV2V**：RTR-DiT 取得 **CLIP-T 最优（0.2585）**、**CLIP-F 最优（0.9914）**、**AQ 最优（0.6302）**、IQ 次优（0.7279），生成耗时 **0.12 分钟**，远优于对比方法的 3.2–7.3 分钟。
- **RV2V**：**AQ 最优（0.6714）**，CLIP-F/CSD-Score/IQ 均列第二，仅略低于商业模型 Gen-4 Aleph（CSD 0.7958 vs 0.8312），显著优于 VACE（0.4046）与 StyleMaster（0.4275）；耗时 0.12 分钟，对比 VACE 27.6 分钟、StyleMaster 28.5 分钟。
- **后训练有效性**：未后训练的因果模型指标大幅下降（如 RV2V CSD 从 0.8050 降至 0.6002、AQ 从 0.6583 降至 0.5897），且推理越长质量退化越明显；后训练后恢复到与双向教师相当甚至部分反超（如 RV2V AQ 0.6714 vs 0.6583）。
- **RP KV Cache 策略**：无参考锚定时，后续帧逐渐偏离参考风格；锚定后长视频风格保持稳定。
- **用户研究**：TV2V 三项指标均排名第一（1.14/1.32/1.25）；RV2V 在对齐与整体偏好上第一（1.29/1.44），视觉质量与 Gen-4 Aleph 相当（1.61 vs 1.60）。
- **应用结论**：可实现约 1 分钟长视频稳定风格化与实时条件切换，验证了蒸馏式自回归 DiT 在实时视频生成加速上的有效性。

## 7. 优点

- **首个基于 DiT 的实时视频风格化框架**，将"流式重渲染"作为显式问题形式化，兼顾 TV2V 与 RV2V 双模式。
- **训练范式设计清晰**：双向教师 → 因果学生初始化 → Self Forcing + DMD + 对抗后训练的三阶段流水线，有效弥合训练-推理失配，把多步双向模型压缩为 $K=2$ 少步因果模型。
- **RP KV Cache 策略简单而有效**：仅通过"参考 token 永久锚定"即可解决长视频参考漂移问题，工程实用性强。
- **实时风格切换机制**：交叉注意力缓存重置 + 3D 缓存保留最近帧 + 参考图重新锚定，支持流畅的在线风格切换，具备 VR/AR 等交互应用潜力。
- **推理效率优势显著**：0.12 分钟 vs 基线 3.2–28.5 分钟，量级上的加速。
- **实验维度较全**：定量 + 定性 + 消融 + 用户研究 + 长视频 + 实际应用演示，结论支撑度较好。
- **数据构建可复现**：明确了 Qwen3-VL 生成提示 + Kling 生成目标视频的流程，并公开了数据集规模。

## 8. 不足与局限

- **训练数据为合成数据**：目标视频由 Kling 生成，存在**教师模型风格偏置与分布偏差**风险，真实艺术风格/手绘风格的覆盖可能受限。
- **基线对比不充分**：TV2V 未与 DiT 类最新风格化方法（如 StyleMaster、DreamStyle）或商业模型对比；RV2V 基线仅 3 个。
- **缺少组件级消融**：Self Forcing、DMD、对抗训练各自的贡献缺乏量化拆分；$K$ 的选择（$K=2$）无系统性对比数据。
- **评估集规模小且单一**：仅 50 段 Pexels 视频、单一分辨率（832×640）、5 秒片段；RV2V 参考图仅取自目标视频首帧，泛化性验证不足。
- **用户研究规模有限**：12 人、16 组比较，样本量偏小，统计显著性未报告。
- **长视频验证时长有限**：仅演示约 1 分钟；更长时程（数分钟以上）的漂移与误差累积未量化评估。
- **算力与训练开销披露不足**：未报告总训练时长、GPU 数量、显存、推理延迟的细粒度测量（如每帧毫秒数、端到端延迟）。
- **应用限制**：依赖服务器端部署（手机仅作前端），商业模型对比中的"排队时间"为定性描述；缺少失败案例分析、对快速运动/大幅场景变化的鲁棒性讨论。
- **潜在伦理风险**：实时视频风格化可用于深度伪造类应用，文中未讨论相关滥用防护。

（完）
