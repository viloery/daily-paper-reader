---
title: "HiTVideo: Hierarchical Tokenizers for Enhancing Text-to-Video Generation with Autoregressive Large Language Models"
title_zh: HiTVideo：用分层分词器增强自回归大模型的文本到视频生成
authors: "Ziqin Zhou, Yifan Yang, Yuqing Yang, Tianyu He, Houwen Peng, Kai Qiu, Qi Dai, Lili Qiu, Chong Luo, Lingqiao Liu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/38399/42361"
tags: ["query:token-accel"]
score: 8.0
evidence: 面向自回归大模型文本到视频生成的分层视频分词器
tldr: 文本到视频生成面临时空冗余、突变以及语言与视觉token之间的域差异等挑战，需要高效编码且保留语义信息的视频分词器。本文受VQ-VAE-2启发提出HiTVideo，采用三维因果VAE与多层离散token的分层分词框架，把视频编码为层次化的离散表示以作为文本与视觉之间的桥梁。实验显示该分词器能更有效地保留时空与语义信息，提升自回归大模型驱动的视频生成质量。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 视频数据存在时空冗余与语言视觉域差异，需要能高效编码并保留语义的视频分词器。
method: 提出HiTVideo，基于三维因果VAE与多层离散token的分层分词框架，实现视频的层次化编码。
result: 该分层分词器有效保留时空与语义信息，改善了自回归大模型的文本到视频生成效果。
conclusion: 说明分层视频分词是连接语言与视觉、缓解生成冗余的有效途径。
---

## Abstract
Text-to-video generation poses significant challenges due to the inherent complexity of video data, which spans both temporal and spatial dimensions. It introduces additional redundancy, abrupt variations, and a domain gap between language and vision tokens while generation. Addressing these challenges requires an effective video tokenizer that can efficiently encode video data while preserving essential semantic and spatiotemporal information, serving as a critical bridge between text and vision. Inspired by the observation in VQ-VAE-2, we propose HiTVideo, a novel approach for text-to-video generation with hierarchical tokenizers. It utilizes a 3D causal VAE with a multi-layer discrete token framework, encoding video content into hierarchically structured codebooks. Higher layers capture semantic information with higher compression, while lower layers focus on fine-grained spatiotemporal details, striking a balance between compression efficiency and reconstruction quality. Our approach efficiently encodes longer video sequences (e.g., 8 seconds, 64 frames), reducing bits per pixel (bpp) by approximately 70% compared to previous tokenizers, while maintaining competitive reconstruction quality. We explore the trade-offs between compression and reconstruction, while emphasizing the advantages of high-compressed semantic tokens in text-to-video tasks. HiTVideo aims to address the potential limitations of existing video tokenizers in text-to-video generation tasks, striving for higher compression ratios, improved token quality, and simplify LLMs modeling under language guidance, offering a scalable and promising framework for advancing text to video generation.

---

## 论文详细总结（自动生成）

## 1. 核心问题与研究动机

- **核心问题**：自回归大语言模型（LLM）直接生成视频时，视频 token 数量极易爆炸，且文本是高层抽象、视觉 token 偏底层重建，二者存在明显语义鸿沟；逐帧光栅扫描式预测效率低且效果差。
- **背景**：扩散模型在视觉保真度上表现强，但 LLM 路线具有显式时间因果建模、统一多模态生成、指令跟随和高效采样等潜力。限制在于：长视频 token 成本过高、语言—视觉 token 对齐困难、视频时空冗余大。
- **整体含义**：论文提出 **HiTVideo**，用分层视频 tokenizer 作为文本与视觉之间的桥梁：高层 token 高压缩、偏语义，低层 token 补充细粒度时空细节；生成时先出“故事板”式语义 token，再逐步补细节，从而降低 LLM 建模难度和 token 预算。
- **目标**：在保持有竞争力的重建质量下，显著提高压缩率，支持更长视频序列（如 8 秒、64 帧），并验证分层 token 对文本到视频生成的作用。

## 2. 方法论

### 2.1 核心思想

- 受 VQ-VAE-2 分层量化和传统动画“先草稿、后细化”流程启发，将视频编码为**多层离散 codebook**。
- 高层：更高压缩率，捕捉全局语义和场景结构；低层：更低压缩率，补充高频时空细节。
- 解码时先重建高压缩语义概览，再逐层注入残差 latent，实现由粗到细重建。
- 生成时按“高层语义 token → 低层细节 token”的顺序自回归预测，使 LLM 先对齐文本语义，再补视觉细节。

### 2.2 视频 tokenizer 结构

- 基于 **3D 因果 VAE**：因果 3D 编码器做时空下采样，对称因果 3D 解码器做上采样，配合量化器/LFQ 类查找机制。
- 编码器和解码器各含 4 个 ResNet block，带因果 3D CNN；空间处理在 4 个 block 层进行，时间处理主要在前 3 个 block 层进行。
- 输入示例：`64 × 256 × 256` 视频，编码到 `8 × 16 × 16` latent；相比部分已有方法在时空维度上额外约 8 倍压缩。
- 多层配置示例：4 层 codebook，压缩率依次约为 `8×8×8`、`16×32×32`、`32×32×32`、`64×64×64`；对应 latent 尺寸约为 `8×16×16`、`4×8×8`、`2×8×8`、`1×4×4`；token 数约为 `2048、256、128、16`，总计约 **2448 tokens**。
- 随着 latent 进一步压缩，LFQ 的量化维度相应降低；解码端采用对称结构逐层恢复。
- 训练损失：`L1 + LPIPS 感知损失 + 对抗损失`，并加入熵惩罚以鼓励各层词表有效使用；采用**渐进式训练**，先训练高压缩 codebook 重建粗粒度视频，再逐步细化密集层。

### 2.3 自回归 LLM 生成流程

- 文本编码：冻结的 **Flan-T5-XL** 提取文本嵌入作为条件。
- 生成模型：**Llama-3B**，预测下一个视频 token；视频 token 追加在文本 token 后，并按“最压缩高层 → 更密集低层”的顺序排列。
- 生成概率形式可写为：对每个 tokenizer 层 \(m\) 和该层 token 序号 \(n\)，在文本条件 \(t\) 及此前所有层/层内 token 条件下预测当前 token，即
  \[
  p(v|t)=\prod_{m=1}^{M}\prod_{n=1}^{N_m} p(v_n^m \mid t, v_{<n}^{\le m})
  \]
  直观上：先生成高层语义 token，再生成低层细节 token。
- 位置编码：将 2D RoPE 扩展到 **3D RoPE**，分别编码层、时间、空间位置；每层 codebook 独立位置编码，并加入层特定位置编码。
- 训练：shifted supervision 预测下一 token，对多层词表分类 logits 分别计算交叉熵，并给不同层设置不同损失权重。
- 推理：文本嵌入预填首个 token，使用 KV-cache；引入可学习的无条件嵌入和 **classifier-free guidance（CFG）** 平衡多样性与保真度。
- 论文强调不进行美学数据微调、超分辨率等后训练，以突出分层 tokenizer 本身的作用。

## 3. 实验设计

### 3.1 数据集与场景

- 视频 tokenizer 训练与评估使用 **Pexels 数据集**，分辨率 `256×256`，帧率 **8 FPS**，序列长度 **64 帧/约 8 秒**。
- 文本到视频生成实验同样在 Pexels 数据集上训练 Llama-3B，并使用 Pexels prompts 评估。
- 未使用多个大规模公开视频数据集，也未报告标准 T2V benchmark（如 VBench 等）。

### 3.2 评价指标与 benchmark

- Tokenizer 重建：**bpp、LPIPS、PSNR、SSIM、MS-SSIM**。
- 生成质量：**FVD、CLIPSIM**。
- 压缩效率对比：bpp、压缩比、token 数。
- 论文将自身 tokenizer 与 **HEVC、VVC、MAGVIT、MAGVIT-v2、EMU3** 等进行重建/压缩对比。
- 生成实验主要对比**单层 tokenizer vs 多层 tokenizer**，并展示单层 tokenizer 在文本条件下生成失败、多层可生成的结果。

### 3.3 主要实验组

- 主重建与压缩对比：HiTVideo vs HEVC/VVC/MAGVIT/MAGVIT-v2/EMU3。
- 单层 vs 多层 tokenizer：保持总 token 数接近，比较重建质量和生成质量。
- 分辨率消融：`64×128×128` vs `64×256×256`，在相同 token 数下比较高压缩/高分辨率效果。
- 动态编码/掩码解码消融：无掩码、重复上一帧 token、零填充、可学习 mask token；并比较单层与多层在掩码下的重建表现。
- 生成实验：Llama-3B 自回归生成，报告 FVD/CLIPSIM，并给出定性样例。
- 定性展示：tokenizer 重建帧对比、文本到视频生成样例、单层失败案例。

## 4. 资源与算力

- 论文**未明确报告** GPU 型号、数量、训练时长、总计算量或能耗。
- 仅给出模型配置：自回归模型约 **3.1B 参数**、24 层、32 头、隐藏维度 3200、文本长度 120、dropout 0.1 等；tokenizer 为 3D 因果 VAE 结构。
- 因此无法从文中准确评估训练成本、可复现算力门槛或推理吞吐。

## 5. 实验数量与充分性

- 大致包含 **5—7 组核心实验/消融**：主重建对比、单/多层对比、分辨率对比、动态掩码策略对比、生成定量对比、定性展示及单层失败案例。
- **充分之处**：指标较全面，既看压缩率也看重建和生成；单/多层对比尽量控制 token 总数；分辨率对比使用相同初始化；掩码策略覆盖多种设计；既有定量也有定性。
- **不够充分之处**：
  - 数据集单一，仅 Pexels，缺少跨数据集泛化验证。
  - 生成实验规模较小，LLM 为 3B，未与主流 T2V 模型或更强 LLM 生成系统直接比较。
  - 缺少标准 T2V benchmark、人类评测和更细粒度生成质量分析。
  - 动态掩码主要在重建中验证，未充分证明其在实际自回归生成中带来收益。
  - 单层失败案例虽能说明问题，但单层基线配置、训练预算和调参公平性仍需更多细节支撑。
  - 论文称“state-of-the-art reconstruction quality”，但 LPIPS 上 MAGVIT-v2 略优（0.104 vs 0.108），更准确说是高压缩下综合重建质量有竞争力。

## 6. 主要结论与发现

- HiTVideo 可高效编码 **64 帧、8 秒**长视频，总 token 约 **2448**，压缩比约 **1713.4**。
- bpp 约 **0.012**，相比此前 tokenizer 的约 **0.038** 降低约 **70%**；同时 PSNR 达 **27.53**，LPIPS **0.108**，重建质量有竞争力。
- 多层 codebook 重建优于单层；在生成任务中，单层密集 tokenizer 在纯文本条件下难以生成连贯视频，多层 tokenizer 可生成更 coherent 的结果。
- 生成定量：单层 vs 多层，PSNR 26.98→27.53、MS-SSIM 0.882→0.907、FVD 3020→1140、CLIPSIM 0.16→0.29，说明分层 token 对语言—视觉对齐和生成质量有明显帮助。
- 在固定 token 数下，更高输入分辨率配合更高压缩率收敛更快、细节更好。
- 连续帧 token 存在高冗余；动态掩码可在较高掩码比例下重建，且多层 tokenizer 对掩码更鲁棒，单层在掩码下重建显著退化。
- 总体结论：分层高压缩语义 token 是连接文本与视觉、降低 LLM 视频建模难度的有效中间表示。

## 7. 优点

- **问题定位清晰**：抓住 LLM 视频生成的两个核心瓶颈——token 爆炸和语义鸿沟。
- **方法有结构性创新**：将 VQ-VAE-2 式分层量化与 3D 因果 VAE、LFQ、自回归 LLM 结合，形成“语义先行、细节后补”的生成顺序。
- **压缩效率突出**：在 64 帧长视频上实现约 70% bpp 降低，token 预算更可控。
- **生成顺序与动画工作流类比自然**：高层语义 token 先对齐文本，低层 token 再补细节，便于 LLM 建模。
- **工程细节较完整**：3D RoPE、层特定位置编码、CFG、KV-cache、分层损失权重、渐进训练等均有说明。
- **消融设计有针对性**：单/多层、分辨率、掩码策略均围绕核心假设展开，并给出单层失败案例。
- **强调不依赖后训练技巧**：尽量隔离 tokenizer 本身对生成的影响。

## 8. 不足与局限

- **数据与评测覆盖有限**：仅 Pexels 单一数据集，缺少多数据集、多分辨率、多帧率验证；未使用 VBench 等标准 T2V benchmark。
- **生成对比不够强**：主要对比单层与多层 tokenizer，未与 SOTA 自回归/扩散 T2V 系统做全面比较；FVD 1140、CLIPSIM 0.29 仍显示生成质量有限。
- **模型规模有限**：生成实验使用 Llama-3B，结论能否扩展到更大 LLM 和更大规模预训练尚不明确。
- **动态编码验证不完整**：掩码解码主要在重建阶段验证，未充分展示其在端到端生成中的实际加速和画质收益。
- **算力与训练细节缺失**：未报告 GPU 型号、数量、训练时长、数据规模细节，复现和成本评估困难。
- **表格细节存在疑点**：多层配置表中最后一层量化维度在提取文本中显示为“3”，与 codebook 大小 \(2^{12}\) 不完全一致，可能是排版或 OCR 问题，需查原文确认。
- **应用限制**：当前仅处理 8 秒、256×256、8 FPS 视频，未涉及音频、更高分辨率、更长时序和复杂运动；与扩散模型结合仍是未来工作。
- **偏差风险**：Pexels 数据分布和提示词风格可能影响结论外推；定性样例选择也可能带来展示偏差。

（完）
