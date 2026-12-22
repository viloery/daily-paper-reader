---
title: "When Token Compression Breaks: Structural Pruning vs. Token Reduction for Robust ViT Segmentation under High Compression"
title_zh: 当token压缩失效：高压缩下ViT分割的结构剪枝与token缩减对比
authors: "Tien-Phat Nguyen, Ngai-Man Cheung"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/12685.pdf"
tags: ["query:token-accel"]
score: 6.0
evidence: 在激进压缩下对比token压缩与结构剪枝的鲁棒性
tldr: 视觉Transformer用于语义分割时计算开销大，token压缩方法可减少token数量，但现有评估多集中于中低压缩率，激进压缩与输入损坏下的行为尚不清晰。本文在统一协议下系统对比代表性token压缩与结构剪枝方法，考察高压缩率与噪声输入下的鲁棒性。分析揭示了token压缩在强压缩下的失效模式，并指出两类效率手段的适用边界，为高效分割模型在压缩与精度之间取舍提供了实证依据。
source: ECCV-2026-Accepted-Program
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-29a6f627c72c5aa23c1cfca5/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 461, \"height\": 325}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-29a6f627c72c5aa23c1cfca5/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 473, \"height\": 381}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-29a6f627c72c5aa23c1cfca5/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 442, \"height\": 313}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-29a6f627c72c5aa23c1cfca5/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 461, \"height\": 325}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-29a6f627c72c5aa23c1cfca5/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 473, \"height\": 382}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-29a6f627c72c5aa23c1cfca5/fig-006.webp\", \"caption\": \"\", \"page\": 2, \"index\": 6, \"width\": 442, \"height\": 313}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-29a6f627c72c5aa23c1cfca5/fig-007.webp\", \"caption\": \"\", \"page\": 2, \"index\": 7, \"width\": 461, \"height\": 326}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-29a6f627c72c5aa23c1cfca5/fig-008.webp\", \"caption\": \"\", \"page\": 2, \"index\": 8, \"width\": 473, \"height\": 382}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-29a6f627c72c5aa23c1cfca5/fig-009.webp\", \"caption\": \"\", \"page\": 2, \"index\": 9, \"width\": 442, \"height\": 313}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-29a6f627c72c5aa23c1cfca5/fig-010.webp\", \"caption\": \"\", \"page\": 11, \"index\": 10, \"width\": 2146, \"height\": 540}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-29a6f627c72c5aa23c1cfca5/fig-011.webp\", \"caption\": \"\", \"page\": 11, \"index\": 11, \"width\": 2146, \"height\": 515}]"
motivation: token压缩评估多集中在低中压缩率，激进压缩和输入损坏下的鲁棒性尚不清楚。
method: 在统一协议下基准测试代表性token压缩与结构剪枝方法，覆盖高压缩率与损坏输入。
result: 揭示了token压缩在高压缩下的失效模式，并给出两类效率方法的适用边界。
conclusion: 为高效ViT分割在压缩率与精度之间做取舍提供了系统性实证参考。
---

## Abstract
Vision Transformers (ViTs) are strong backbones for seman-tic segmentation, but their computational cost limits deployment. Recenttoken compression methods for efficient transformer-based segmentationreduce this cost by decreasing the number of tokens. However, exist-ing evaluations primarily focus on low-to-moderate compression, leavingtheir behavior under aggressive compression and corrupted inputs un-clear. Meanwhile, structural pruning provides an orthogonal route toefficiency by removing redundant components in the ViT architecture,but is rarely compared to token compression under a unified protocol.To bridge this gap, we benchmark representative token compression andstructural pruning methods for ViT-based semantic segmentation un-der matched FLOPs on ADE20K and Cityscapes, together with theircommon-corruption variants ADE20K-C and Cityscapes-C. Our resultsreveal a consistent trend on both clean and corrupted inputs: token com-pression is highly effective at mild reductions but degrades sharply whencompression becomes severe, consistent with substantial information lossfrom overly aggressive token reduction. In contrast, structural prun-ing exhibits a smoother degradation curve and is more stable at highcompression. Motivated by these findings, we study a prune-then-mergepipeline that applies moderate token compression on top of a moder-ately pruned backbone. At comparable FLOPs, this combined strategyconsistently achieves a better accuracy-robustness trade-off at high com-pression, offering a practical recipe for deployment-oriented ViT segmen-tation. Code is available at https://github.com/phatnguyencs/vit-seg-compression.

---

## 论文详细总结（自动生成）

# 论文总结：When Token Compression Breaks: Structural Pruning vs. Token Reduction for Robust ViT Segmentation under High Compression

## 1. 核心问题与整体含义

- **研究背景**：ViT 已成为语义分割的强主干，但自注意力随 token 数量二次增长，高分辨率分割需要处理大规模空间 token 网格，计算开销限制部署。
- **两条效率路线**：
  - **Token 压缩**：数据自适应地减少 token 数量（剪枝或合并），如 ToMe、ALGM、CTS。
  - **结构剪枝**：移除注意力头、嵌入维度、FFN 通道等冗余结构，得到永久紧凑的主干，如 NViT。
- **研究空白**：
  - 现有 token 压缩评估多集中于**低到中等压缩率**，对**激进压缩**及**损坏输入**下的行为缺乏系统分析。
  - token 压缩与结构剪枝很少在**统一分割管线、匹配 FLOPs** 的条件下直接比较。
  - 真实部署不仅需要干净精度和 FLOPs，还需要对噪声、模糊、天气等分布偏移保持鲁棒性。
- **整体含义**：论文旨在回答两个问题：（Q1）两类压缩策略在干净精度与损坏鲁棒性之间如何随计算预算权衡；（Q2）在高压缩区间，哪种策略退化更平缓。核心发现是：**token 压缩在温和压缩下有效，但在高压缩下会急剧失效；结构剪枝退化更平滑；将二者结合的 prune-then-merge 在高压缩下取得更好的精度-鲁棒性权衡**。

## 2. 方法论

### 2.1 统一基准框架

- 采用统一的 **Segmenter 式 ViT 分割管线**：ViT 编码器 + 轻量 Transformer 解码器；编码器使用 **DeiT-B**，解码器结构在所有实验中保持不变。
- **压缩仅作用于编码器**：
  - token 压缩方法减少编码器 token 序列，压缩后的 token 传入解码器后再恢复原始空间网格进行密集预测。
  - 剪枝方法保持完整空间 token 网格，仅降低编码器架构容量。
- 所有模型均从 ImageNet 预训练的 DeiT-B 或 NViT checkpoint 初始化，并在目标分割数据集上微调；压缩在微调和评估阶段均启用，而非仅在推理时后处理。

### 2.2 对比方法

- **Token 压缩**：
  - **ToMe**：通用 token 合并方法，基于特征空间相似度，在编码器各层应用。
  - **ALGM**：面向分割的自适应 local-to-global token 合并，在编码器第 1 和第 5 层应用。
  - **CTS**：面向分割的语义一致性局部 token 合并，在编码器第一层应用。
- **结构剪枝**：
  - **NViT**：基于 Hessian 显著性和延迟感知的全局 ViT 剪枝，使用延迟目标 `p` 控制剪枝强度，包含官方 NViT-B/H/S 配置及额外扫描 `p ∈ {0.80, 0.70, 0.25}`。
- **Prune-then-Merge（PtM）**：
  - 两阶段组合：先选取**中等剪枝的 NViT** 作为紧凑主干，再在其上应用**适度 ToMe token 合并**，并扫描少量合并率以匹配目标 FLOPs 预算。
  - 核心思想：先通过剪枝降低模型容量但保留密集预测所需的空间布局，再通过适度 token 合并进一步降低计算，避免单独激进 token 压缩带来的严重信息损失。

### 2.3 评估指标与诊断方法

- **统一效率指标**：使用 **FLOPs** 而非原生压缩率，因为 token 压缩改变序列长度，结构剪枝改变架构宽度，二者原生压缩率不可直接比较。
- **精度指标**：报告 `mIoU_clean / mIoU_noise`，即干净验证集 mIoU 与损坏验证集 mIoU。
- **有效秩分析**：
  - 对每张图像重建编码器特征矩阵 `X ∈ R^{N×C}`，其中 `N` 为 token 数，`C` 为特征维度。
  - 计算熵-based effective rank，并归一化为 `eRank(X) / min(N, C)`，衡量特征在可用秩空间中的利用比例。
  - 数值越低表示特征集中在少数主导方向，存在更强的维度坍塌；用于解释激进 token 压缩下的表示退化。
- **定性分析**：可视化细结构和局部边界处的分割预测。
- **FPS 验证**：作为部署导向的补充检查，测量实际推理吞吐。

## 3. 实验设计

### 3.1 数据集与场景

- **干净数据集**：ADE20K、Cityscapes。
- **损坏鲁棒性数据集**：ADE20K-C、Cityscapes-C。
- **损坏协议**：沿用标准语义分割鲁棒性协议，包含 4 类共 16 种损坏（Noise、Blur、Digital、Weather），每种 5 个 severity level，每张图像生成 80 个损坏变体；聚合所有损坏类型和 severity 的 mIoU 作为 `mIoU_noise`。
- **压缩区间**：每个数据集划分为 mild、moderate、aggressive 三个压缩区间，覆盖约 1.4× 到 3.8× FLOPs 缩减。

### 3.2 训练与压缩配置

- 训练配方统一：SGD，momentum 0.9，多项式学习率调度（power 0.9），drop-path 0.1，无 weight decay 和 warmup。
- **ADE20K**：64 epochs，batch size 8，学习率 `10^-3`，crop size `512×512`。
- **Cityscapes**：216 epochs，batch size 8，学习率 `10^-2`，crop size `768×768`。
- token 压缩配置示例：
  - ADE20K：ALGM `T={0.94, 0.75, 0.65}`，CTS `R={0.3, 0.6, 0.7}`，ToMe `R={40, 95, 140}`。
  - Cityscapes：ALGM `T={0.94, 0.88, 0.70}`，CTS `R={0.4, 0.5, 0.65}`，ToMe `R={145, 190, 280}`。
- NViT 使用官方 B/H/S 配置或扫描延迟目标 `p` 以匹配目标 FLOPs/FPS 工作点。

### 3.3 对比方法与实验组织

- 对比对象：Baseline（未压缩 DeiT-B Segmenter）、ALGM、CTS、ToMe、NViT、PtM（NViT + ToMe）。
- 主实验：表 1 给出 ADE20K 和 Cityscapes 在 mild/moderate/aggressive 三个压缩区间下的 GFLOPs、FLOPs 缩减倍数、`mIoU_clean`、`mIoU_noise`。
- 补充实验：
  - 图 2：精度-计算权衡曲线。
  - 图 3：激进压缩下的定性分割对比。
  - 图 4：ADE20K-val 上的归一化有效秩随 GFLOPs 变化。
  - 表 2：ADE20K 上的 FPS 匹配验证，按实际速度提升分组比较。

## 4. 资源与算力

- **文中明确提到的**：
  - FPS 在**单张 NVIDIA RTX A6000 GPU** 上测量，batch size 32，启用混合精度。
  - 训练 epoch、batch size、学习率、crop size 等训练配置有报告。
- **未明确说明的**：
  - 训练所使用的 GPU 型号、GPU 数量、总训练时长、总 GPU 小时数或能耗均未报告。
  - 因此无法从文中准确估算完整基准测试的总算力成本；只能确认推理速度测量使用了单张 RTX A6000。

## 5. 实验数量与充分性

- **实验规模**：
  - 主表覆盖 **2 个数据集 × 3 个压缩区间 × 5 类方法/基线**，包含数十个 FLOPs 匹配配置点。
  - 另有 FPS 匹配表、有效秩分析、定性案例和精度-计算曲线。
- **充分性**：
  - 在“统一管线 + 匹配 FLOPs + 干净与损坏输入”的设定下，主对比较为系统，能够支撑“token 压缩高压缩失效、结构剪枝更稳定、PtM 更优”的主要结论。
  - 覆盖了通用 token 压缩（ToMe）、分割专用 token 压缩（ALGM、CTS）、结构剪枝（NViT）和组合策略（PtM），方法代表性较好。
  - 使用有效秩和定性结果对失效模式进行了解释，而不仅是报告精度数字。
- **公平性**：
  - 所有方法在同一 Segmenter 管线、同一训练配方下微调，压缩在微调阶段启用，避免“仅推理后处理”的不公平比较。
  - 使用 FLOPs 作为共同效率指标，避免不同压缩维度的原生压缩率不可比问题。
  - 但仍存在若干不完全对称之处：NViT 使用官方配置并额外扫描延迟目标，而 token 压缩方法按各自原始压缩位置和超参扫描；PtM 仅采用 ToMe + NViT 组合，未系统比较其他组合；表 1 主结果未报告多次随机运行的均值和方差。
- **客观性**：
  - 结论总体由数据支撑，且作者也指出 FLOPs 缩减与 FPS 加速并不完全成比例，避免仅以 FLOPs 夸大收益。
  - 但损坏鲁棒性仅以聚合 mIoU 报告，未细分损坏类型或 severity，可能掩盖不同损坏下的差异。

## 6. 主要结论与发现

- **Finding 1：温和 token 压缩可保持接近基线的性能。**
  - 在约 1.4×–1.9× 计算缩减下，分割感知方法（CTS、ALGM）在干净和损坏输入上均能保持接近基线。
  - 例：ADE20K 上 CTS 从 129.70 降至 88.57 GFLOPs（1.5×），`mIoU_clean/mIoU_noise` 从 47.22/35.58 降至 46.03/34.76；Cityscapes 上 CTS 实现 1.9× 缩减，性能为 78.15/63.07，接近基线 78.25/63.26。
  - 说明 ViT 分割器中存在可观的 token 冗余，在保留空间结构的前提下可温和压缩。

- **Finding 2：高压缩下 token 压缩急剧退化。**
  - 在 3.4×–3.8× FLOPs 缩减下，token 压缩在干净精度和损坏鲁棒性上均显著下降。
  - 通用 token 合并 ToMe 退化最严重：ADE20K 上从 47.22/35.58 降至 23.94/16.86；Cityscapes 上降至 64.50/50.56。
  - 分割感知方法 ALGM、CTS 退化更平缓，但在极端压缩下仍明显低于基线。例如 Cityscapes 上 CTS 在 100.18 GFLOPs 下为 73.81/60.99，仍低于基线 78.25/63.26。

- **Finding 3：结构剪枝在高压缩下更稳定。**
  - NViT 通过降低模型容量但保留完整空间 token 网格，退化曲线更平滑。
  - ADE20K 上 NViT 在 96.40、49.37、33.82 GFLOPs 下分别达到 47.93/36.25、45.40/34.20、45.30/32.86；Cityscapes 上激进 NViT-S 在 95.05 GFLOPs 下仍达到 76.76/58.75。

- **PtM 在高压缩下取得更好的精度-鲁棒性权衡。**
  - ADE20K 激进压缩：PtM 在 34.84 GFLOPs（3.7× 缩减）下达到 45.71/34.33，优于 ALGM 的 42.85/30.20、CTS 的 42.16/32.69、ToMe 的 23.94/16.86 和 NViT-S 的 45.30/32.86。
  - Cityscapes 激进压缩：PtM 在 95.87 GFLOPs（3.6× 缩减）下达到 77.52/60.71，取得该组最佳干净 mIoU，并具有竞争力的鲁棒性。
  - FPS 匹配验证中，PtM 在约 3.72× 实际加速下保持 45.17/33.92，优于同速度组其他单轴压缩方法。

- **失效机制解释**：
  - 归一化有效秩随压缩增加而下降，ToMe 下降最严重，ALGM/CTS 次之，NViT 基本稳定。
  - 说明激进 token 合并会将重建后的编码器表示集中到少数主导特征方向，导致特征多样性下降和维度坍塌；结构剪枝因保留空间 token 网格，较好维持了特征多样性。
  - 定性结果显示，激进 token 压缩在细长结构、局部边界处产生碎片化和类别混淆；NViT 和 PtM 的空间预测更连贯。

- **FLOPs 与 FPS 不完全一致**：
  - 剪枝模型需要更大的 FLOPs 缩减才能达到与 token 压缩相近的实际 FPS 加速。例如 NViT-S 实现 3.84× FLOPs 缩减，但 FPS 加速仅 2.43×。
  - 作者认为这与两类方法影响运行时计算的方式不同有关：token 压缩减少编码器 token 并传入解码器，剪枝保持全空间网格；此外 FLOPs 缩减不一定转化为成比例延迟收益，还受内存访问、张量形状和 kernel 效率影响。

## 7. 优点

- **问题定位清晰**：聚焦“高压缩 + 损坏输入”这一现有评估较少覆盖的区间，补足了 token 压缩鲁棒性分析的空白。
- **统一基准设计**：在同一 Segmenter 管线、同一训练配方、匹配 FLOPs 条件下比较 token 压缩与结构剪枝，避免不同论文设置不可比的问题。
- **双轴对比视角**：将 token 缩减与结构剪枝视为正交压缩维度，并进一步验证组合策略，结论具有部署指导意义。
- **诊断与解释结合**：不仅报告 mIoU，还使用归一化有效秩和定性分割图解释“为什么激进 token 压缩会失效”，增强了结论的可解释性。
- **补充 FPS 验证**：没有停留在 FLOPs，而是给出实际推理吞吐，并指出 FLOPs 与 FPS 的差异，较为务实。
- **PtM 简单实用**： prune-then-merge 流程不引入复杂新模块，易于在现有预训练 ViT 分割管线上实现。
- **代码开源**：提供代码链接，有利于复现和后续扩展。

## 8. 不足与局限

- **主干与管线覆盖有限**：仅评估 flat-token ViT（DeiT-B + Segmenter 式解码器），未覆盖分层 ViT、Swin、SegFormer 等更常见的高分辨率分割主干；结论向其他架构的外推需谨慎。
- **剪枝方法单一**：结构剪枝只使用 NViT，未与 DepGraph、Isomorphic Pruning、SAViT 等方法比较；PtM 也只采用 NViT + ToMe 组合，未系统探索 NViT + ALGM/CTS 或其他剪枝-合并组合。
- **组合策略调参有限**：PtM 仅扫描少量 ToMe 合并率以匹配 FLOPs，未进行端到端联合优化或更系统的超参搜索，可能未达到该组合的最优工作点。
- **损坏评估粒度不足**：鲁棒性以 16 种损坏 × 5 个 severity 的聚合 mIoU 报告，未细分不同损坏类别或 severity 下的表现，可能掩盖特定损坏类型上的脆弱性。
-

- **统计显著性报告不足**：主结果以单次运行的 mIoU 报告，未提供多随机种子均值、标准差或置信区间；在部分方法差距较小的工作点上（如 NViT 与 PtM 的干净 mIoU），缺少方差信息会影响结论稳健性的判断。
- **效率指标仍以 FLOPs 为主**：虽然补充了 FPS，但 FPS 仅在单张 RTX A6000、batch size 32、混合精度条件下测量，未覆盖边缘设备、不同 batch size 或不同精度设置；对于部署场景，显存占用、峰值内存、延迟分布（P50/P99）等指标缺失。
- **压缩区间与配置按方法分别设定**：token 压缩方法的合并层位置与超参沿用各自原始设计（如 ALGM 在特定层、CTS 在第一层），而 NViT 使用官方配置加延迟目标扫描；这种"各用其原生最佳实践"的设定虽合理，但使不同方法在超参搜索预算上并不完全对等。
- **有效秩分析的因果解释有限**：有效秩下降与精度退化呈相关关系，但论文未提供干预性证据（如强制正则化秩、或在不同层施加压缩的消融）来确立"维度坍塌导致失效"的因果链；此外有效秩仅基于编码器特征，未分析解码器侧表示。
- **缺少对损坏类型的训练/适应讨论**：鲁棒性评估为纯测试时分布偏移，未探讨是否可通过损坏感知训练、数据增强或测试时适应缓解高压缩下的鲁棒性下降，因此结论更偏向"诊断"而非"解决方案"。
- **PtM 的适用边界未刻画**：论文未给出在何种压缩率、何种数据集规模或何种主干下 PtM 相对单轴压缩的优势会消失，也缺少对剪枝强度与合并率之间最优配比的经验规律总结。
- **方法命名与实现细节可复现性**：PtM 作为组合策略，其剪枝强度与合并率的具体配对表、以及匹配 FLOPs 的搜索流程在正文中描述较简，复现时可能需要依赖代码仓库。

## 9. 总体评价与可复用要点

- **总体评价**：这是一篇以"诊断 + 基准"为导向的实证研究，核心贡献不在于提出全新的压缩算子，而在于**在统一管线与匹配 FLOPs 的条件下，系统揭示了 token 压缩与结构剪枝在高压缩区间、干净与损坏输入上的行为差异**。其最有价值的结论是：token 压缩的收益具有明显的"预算阈值"特征，超过阈值后鲁棒性与干净精度同步崩塌；而结构剪枝通过保留空间 token 网格维持特征多样性，退化更平滑；二者组合（PtM）在高压缩下提供了实用的折中方案。
- **可复用要点**：
  - **评估协议**：以 FLOPs（而非原生压缩率）作为跨范式共同效率轴，并同时报告干净与损坏 mIoU，是跨方法比较压缩策略的合理范式。
  - **诊断工具**：归一化有效秩 `eRank(X)/min(N,C)` 是一种低成本、易实现的表示退化指标，可用于快速筛查激进压缩是否引发维度坍塌。
  - **工程建议**：在需要 3× 以上计算缩减的分割部署中，优先考虑结构剪枝或"中等剪枝 + 适度合并"的组合，而非单纯提高 token 合并率；同时应关注 FLOPs 与实际 FPS 的非线性关系，避免以 FLOPs 缩减倍数直接推断延迟收益。
  - **鲁棒性视角**：压缩策略的选择不应只看干净验证集 mIoU，损坏输入下的退化幅度可能改变方法排序，尤其在高压缩区间。
- **后续研究方向**（基于论文局限的自然延伸）：
  - 将统一基准扩展到分层 ViT（Swin、SegFormer 等）与更多结构剪枝方法，检验结论的架构普适性。
  - 系统搜索剪枝强度与 token 合并率的联合配置空间，给出面向目标 FLOPs/FPS 的配置选择准则。
  - 细分损坏类型与 severity 的鲁棒性分析，识别高压缩下最脆弱的损坏模式。
  - 探索在压缩训练中引入秩正则化或损坏感知增强，以缓解高压缩下的表示坍塌与鲁棒性下降。
  - 在边缘设备与不同精度/批大小下补充延迟与内存测量，完善部署导向的效率评估。

（完）
