---
title: "TV2TV: A Unified Framework for Interleaved Language and Video Generation"
title_zh: TV2TV：面向交错语言与视频生成的统一框架
authors: "Han, Xiaochuang, Emad, Youssef, Hall, Melissa, Nguyen, John, Padthe, Karthik, Robbins, Liam, Bar, Amir, Chen, Delong, Drozdzal, Michal, Elbayad, Maha, Hu, Yushi, Li, Shang-Wen, Verbeek, Jakob, Wang, XuDong, Ghazvininejad, Marjan, Zettlemoyer, Luke, Dinan, Emily"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Han_TV2TV_A_Unified_Framework_for_Interleaved_Language_and_Video_Generation_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 6.0
evidence: 统一文本语言建模与视频流匹配的交错生成框架
tldr: 现有视频生成模型在需要大量语义分支或反复高层推理的复杂场景下表现仍不稳定。本文提出TV2TV，一种把视频生成拆解为文本与视频交错生成过程的统一生成建模框架，采用Mixture-of-Transformers架构联合学习语言建模的下一词预测与视频流匹配的下一帧预测，并在推理时自主决定何时在文本与视频之间切换。该工作将语言模型的推理进展引入视频生成，拓展了全能视频-文本模型的设计空间。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
motivation: 视频生成在需要语义分支与高层推理的复杂输出上仍力不从心，缺乏语言推理能力。
method: 提出TV2TV，将视频生成分解为交错文本与视频生成，用Mixture-of-Transformers联合学习下一词与下一帧预测。
result: 推理时可自主决定文本与视频的交替时机，在复杂视频输出上体现语义推理优势。
conclusion: 把语言模型推理引入视频生成，开辟了统一的视频-文本生成建模新范式。
---

## Abstract
Video generation models are rapidly advancing, but can still struggle with complex video outputs that require significant semantic branching or repeated high-level reasoning about what should happen next. In this paper, we introduce a new class of omni video-text models that integrate ideas from recent LM reasoning advances to address this challenge. More specifically, we present TV2TV, a unified generative modeling framework which decomposes video generation into an interleaved text and video generation process. TV2TV jointly learns language modeling (next-token prediction) and video flow matching (next-frame prediction) using a Mixture-of-Transformers architecture. At inference time, TV2TV decides when to alternate between generating text and video frames, allowing the model to "think in words" about subsequent content before "acting in pixels" to produce frames. This design offloads much of the responsibility for deciding what should happen next to the language modeling tower, enabling improved visual quality and prompt alignment of generated videos. It also enables fine-grained controllability, allowing users to modify the video generation trajectory through text interventions at any point in the process. In controlled experiments on video game data, TV2TV demonstrates substantial improvements in both visual quality (preferred 91% of the time in human evaluations vs. a comparable text-to-video model) and controllability (19 point improvement in fine-grained instruction following accuracy vs. a "think-then-act" approach). TV2TV also scales to natural videos, as we show by augmenting sports videos with interleaved natural language action descriptions using VLMs. Training TV2TV on this corpus yields strong visual quality and prompt alignment, showcasing the model's ability to reason about and generate complex real-world action sequences. Together, these results highlight TV2TV as a promising step toward video generation with open-ended textual reasoning and control.

---

## 论文详细总结（自动生成）

以下总结基于所给论文文本，按要点展开。

## 1. 核心问题与整体含义

- **研究动机**：当前视频生成模型视觉质量进步明显，但在需要**大量语义分支、反复高层推理“下一步该发生什么”**的复杂视频输出上仍不稳定。
- **整体含义**：论文提出一类“全能视频-文本模型”思路，把视频生成分解为**交错的语言生成与视频生成**过程，让模型先“用文字思考”后续内容，再“用像素行动”生成帧。
- **核心主张**：语言不应只作为输入条件，而应成为视频生成中的**主动推理与规划机制**；这既能降低视频生成组件的语义负担，也能提供细粒度、可解释、可干预的控制。

## 2. 方法论

### 2.1 核心思想

- 提出 **TV2TV**：一个统一的生成建模框架，联合学习：
  - 语言建模：下一 token 预测；
  - 视频流匹配：下一帧/帧块预测。
- 采用 **Transfusion 风格**的联合建模与 **Mixture-of-Transformers（MoT）** 架构：文本和视频各有专用塔，但在全局自注意力中交互。
- 推理时模型**动态决定何时从文本切换到视频、再切回文本**，形成“文本规划—视频生成—文本规划—视频生成”的交错 rollout。

### 2.2 数据表示与序列构造

- **文本**：使用 BPE tokenizer（tiktoken 风格，Llama 系列）。
- **视频**：使用因果 3D CNN VAE tokenizer（Cosmos-Tokenize1-CV4x8x8-360p），时间压缩因子为 4；16 FPS 下每个 latent frame 对应约 **0.25 秒**。
- 每 4 帧组成一个原子视频块；长视频按 49 帧倍数切分/填充后编码。
- 交错序列按时间戳排列；同一时间戳下**文本放在视频帧块之前**，使视频生成可条件于对应文本。
- 引入 **BOF（beginning-of-frame）** 与 **EOF（end-of-frame）** 特殊 token，用于界定视频块并控制文本/视频模式切换。
- 训练序列中每个视频帧块维护两份表示：
  - `x_noisy-vid`：加噪视频 latent；
  - `x_clean-vid`：干净视频 latent。
  
  序列形式为 `[x_txt1, x_noisy-vid1, x_clean-vid1, ..., x_txtN, x_noisy-vidN, x_clean-vidN]`。这样既能让模型在历史干净上下文上条件化，又能学习当前帧块去噪。

### 2.3 架构与训练

- **MoT 架构**：文本塔与视频塔具有模态专用的 QKV、FFN 等参数，但注意力在完整交错序列上全局计算；文本塔由预训练语言模型初始化（受控实验用 Llama-3.2-3B，真实体育实验用 Llama-3.1-8B）。
- **注意力与因果性**：全局保持时间因果；每个视频帧块内部使用双向注意力，跨块与文本之间为因果注意力。
- **输入/输出投影**：文本经线性嵌入；视频 latent 经 U-Net downsampler，并加入时间嵌入和 2D 位置嵌入；输出端文本投影为 logits，视频经 U-Net upsampler 预测 flow。
- **流匹配加噪**：使用 rectified flow，形式为  
  `x_noisy-vid = t * x_clean-vid + (1 - t) * ω`，  
  其中 `t` 从 logit-normal 分布采样（μ=0，σ=1.4），`ω ~ N(0, I)`。
- **训练技巧**：
  - 对文本 token 做随机 dropout，以支持推理时文本 CFG；
  - 对干净视频 latent 做 soft dropout：以较小概率将 `x_clean-vid` 翻转为 `x_noisy-vid`，缓解 teacher-forcing 暴露偏差。
- **损失函数**：`L = ε_txt * L_txt + ε_vid * L_vid`，联合优化文本交叉熵与视频 flow loss。

### 2.4 推理与任务形式

- 默认处于**文本自回归模式**；若采样到 BOF：
  1. 扩展一个视频帧块的 noisy latent，初始化为 `N(0, I)`；
  2. 用 ODE solver（如 Euler）跑 `m` 步，使用历史 KV cache，可选 CFG；
  3. 用最终 clean latent 前向更新 KV cache；
  4. 恢复文本自回归生成。
- 遇到 EOS 或最大上下文长度则结束。
- 任务定位：**视频生成是主目标，文本生成是辅助语义引导**；文本交错分解带来两个优势：卸载语义复杂度、支持任意时间点的文本干预控制。

## 3. 实验设计

### 3.1 数据与场景

- **受控实验：CS:GO 视频游戏数据**
  - 使用 Pearce 与 Zhu 开源整理的 CS:GO 数据，约 **95 小时**；
  - 视频分辨率 280×150、16 FPS，上采样至 320×192；
  - 每 4 帧对应一个 latent 块，将 4 个 controller action 拼接为文本动作；
  - 训练上下文约 6.1 秒 / 98 帧。
- **真实世界扩展：体育视频**
  - 从 YT-Temporal-1B 筛选体育内容，场景切分为 6–16 秒，再细分为片段；
  - 用 VLM 生成 scene 级 meta-caption 与片段级交错动作描述；
  - 过滤后得到约 **8K 小时**交错文本-视频数据。

### 3.2 Benchmark 与评测方式

- 主要采用**人工盲评 pairwise 比较**，非标准自动指标 benchmark。
- 受控实验：
  - **整体视频质量**：短视频约 6 秒、长视频 64 秒；生成 100 个短视频和 40 个长视频，共 **280 个 pairwise 标注任务**；所有模型共享相同条件帧和固定 meta-prompt。
  - **细粒度可控性**：在约 1 秒和 3 秒处插入文本干预，四类干预为后退、左键射击、换弹、跳跃，并设 no-op 对照；每个模型 150 个带干预视频，共 **300 个标注任务**；指标为 Intervention Correctness 与 Visual Quality。
- 真实体育实验：
  - 外部标注平台 pairwise 评测；
  - 指标包括 prompt alignment、visual quality、real-world fidelity、overall preference；
  - 30 组条件图像与 prompt，每模型生成 5 个视频，共 **300 个 pairwise 任务**。

### 3.3 对比方法

- **受控基线**：
  - **T2V**：无交错文本，仅条件于 meta-prompt 和起始帧；
  - **Think2V**：先完整生成所有后续文本动作计划，再生成视频，即“先想后做”的非交错方案。
- **真实体育外部基线**：
  - Cosmos-Predict2-Video2World 2B / 14B；
  - MAGI-1 4.5B / 24B；
  - WAN-2.2 TI2V 5B；
  - 以及同数据训练的 T2V、Think2V 内部基线。

## 4. 资源与算力

- 论文正文**未明确报告 GPU 型号、GPU 数量、训练总时长或总 GPU 小时数**，因此无法从所给文本核算实际算力成本。
- 文中给出的训练配置包括：
  - 受控 CS:GO 实验：**3B-MoT**，文本塔初始化自 Llama-3.2-3B；训练 **50K steps**，batch size 128，cosine 调度，最大学习率 3e-4；
  - 真实体育实验：**8B-MoT**，文本塔初始化自 Llama-3.1-8B；训练 **250K steps**，batch size 512，cosine 调度，最大学习率 3e-4；
  - 视频训练片段约 6.1 秒 / 98 帧，分辨率 320×192、16 FPS。
- 由于缺少硬件与时长信息，复现与算力公平性评估受限。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 受控域：整体质量比较覆盖 2 个基线 × 短/长视频；可控性覆盖 4 类干预 × 2 个时间点，并与 Think2V 和 no-op 对照；正文给出的主要人工 pairwise 任务约 280 + 300。
  - 真实域：与 5 个外部模型变体及 2 个内部基线比较，覆盖多指标；正文给出约 300 个外部 pairwise 任务。
  - 另有定性 rollout 示例与用户文本干预示例。
- **充分性评价**：
  - 优点是有**受控变量设计**：同一视频数据、不同文本组织方式，能较清晰隔离“交错文本规划”的作用；人工盲评和多指标较客观，并报告 95% 置信区间。
  - 但**系统消融不足**：缺少对 MoT vs 单塔、noisy-clean 双副本、BOF/EOF 机制、文本 dropout、损失权重、帧块长度、VLM caption 质量等的逐项消融。
  - 外部模型未针对体育域微调，属于 OOD 基线；论文也承认这一点。将外部模型统一降采样到 320×192、16 FPS 虽为平衡比较，但可能影响其原生质量表现。
  - 人工评测规模为数百级 pairwise 任务，能支持主要结论，但缺少自动指标、多次训练方差和更广泛随机种子分析。

## 6. 主要结论与发现

- **交错文本规划显著提升视频质量**：在 CS:GO 受控实验中，TV2TV 相对 T2V 在人工偏好中约 **91% 胜出**；相对 Think2V 也占优（约 48% vs 38%），且长视频收益更明显。
- **交错

## 6. 主要结论与发现（续）

- **细粒度文本干预有效**：在约 1 秒与 3 秒处插入“后退、射击、换弹、跳跃”等动作文本后，TV2TV 的干预正确性优于 T2V 与 Think2V；no-op 对照表明模型并非只靠视觉惯性延续，而能响应中途文本指令。
- **交错优于“先想后做”**：Think2V 先一次性生成完整文本计划再生成视频，虽优于无文本的 T2V，但仍不如边生成边规划、边规划边生成的交错方案。说明文本规划的价值不仅在“有文本”，更在**规划与视频状态的闭环同步**。
- **长视频收益更明显**：随着生成时长增加，纯视频模型更易出现语义漂移和动作重复；交错文本提供阶段性语义锚点，使长时程生成更稳定。论文定性示例也显示 TV2TV 在长 rollout 中保持更好的事件连贯性。
- **真实体育域具备竞争力**：与 Cosmos-Predict2、MAGI-1、WAN-2.2 等外部模型相比，TV2TV 在 prompt alignment、real-world fidelity 与 overall preference 等人工指标上表现有竞争力，说明该方法不局限于游戏受控域。
- **文本是“引导”而非“替代”**：论文定位视频生成为主目标、文本生成为辅助语义引导；交错文本主要承担语义分解、时间规划和可干预控制，而非追求独立的高质量文本生成。
- **可解释与可干预性提升**：由于文本计划显式暴露在 rollout 中，用户可以观察模型“下一步打算做什么”，并在任意时间点插入或修改文本，从而对视频生成施加细粒度控制；这是纯视频扩散模型较难提供的交互能力。

## 7. 局限与待解问题

- **评测以人工 pairwise 为主**：缺少统一的自动指标与标准 benchmark，主观评测虽能反映偏好，但成本高、规模有限，且不同标注平台之间的一致性需要更多验证。
- **消融实验不充分**：未系统拆分 MoT 双塔、noisy/clean 双副本、BOF/EOF 切换机制、文本 dropout、损失权重、视频块长度、VLM caption 质量等因素的独立贡献，因而难以判断性能提升主要来自哪一设计。
- **算力与复现信息不完整**：正文未报告 GPU 型号、数量、训练总时长与总 GPU 小时数，复现成本与公平算力比较受限。
- **真实域数据依赖 VLM 标注**：体育数据中的 meta-caption 与交错动作描述由 VLM 生成，标注噪声、粒度和风格偏差可能影响训练与评测；论文未充分量化 caption 质量的影响。
- **外部基线存在域偏移**：外部模型未针对体育域微调，且统一降采样到 320×192、16 FPS，可能低估其原生质量，也使比较更偏向“同条件下可用性”而非绝对最优。
- **长时程误差累积与文本错误传播**：交错规划虽能缓解漂移，但若某一步文本规划错误，可能通过后续视频状态继续放大；长视频的 KV cache 增长、推理延迟与 ODE 步数成本也需进一步评估。
- **控制粒度仍受帧块限制**：视频以 4 帧块为原子单位，文本干预的时间精度受块大小与时间戳对齐方式约束；更细粒度、连续时间的控制仍是开放问题。
- **安全与版权风险**：视频-文本交错生成增强了可控性，也带来滥用、深度伪造与训练数据版权等风险；论文未展开讨论相应的安全约束与内容溯源机制。

## 8. 总体评价与启示

- **核心贡献**：TV2TV 将视频生成重新表述为“语言推理—视频生成”的交错 rollout，把语言从静态条件变量提升为动态规划与控制接口；这一视角对长视频、复杂事件和多步语义分支尤其有意义。
- **方法设计较完整**：Transfusion 风格联合建模、MoT 模态专用塔、noisy/clean 双副本、BOF/EOF 切换与流匹配训练相互配合，形成了可训练的工程闭环；推理时通过 KV cache 与 ODE solver 实现文本/视频模式切换，思路清晰。
- **实验证据方向明确但强度中等**：受控 CS:GO 实验较好隔离了“交错文本规划”的因果作用，真实体育域扩展增强了外部有效性；但人工评测规模、消融完整性与算力透明度仍不足以支撑更强断言。
- **对后续研究的启示**：可进一步探索更细粒度的文本-视频对齐、自动评测指标、规划错误纠正、层次化文本计划、与更强视频 backbone 的结合，以及推理效率优化；也可将“交错规划”推广到音频、动作、3D 等多模态序列生成。
- **总体判断**：论文提出的“用语言思考、用像素行动”范式具有较强概念价值与工程可行性，主要结论得到受控实验和真实域人工评测支持；但其优势的边界、组件贡献与规模化成本仍需更系统的消融和复现研究确认。

（完）
