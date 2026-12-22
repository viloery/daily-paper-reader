---
title: "Filter, Correlate, Compress: Training-Free Token Reduction for MLLM Acceleration"
title_zh: 过滤、关联、压缩：面向MLLM加速的免训练Token削减
authors: "Yuhang Han, Xuyang Liu, Zihan Zhang, Pengxiang Ding, Junjie Chen, Honggang Chen, Donglin Wang, Qingsen Yan, Siteng Huang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/42460/46421"
tags: ["query:token-accel"]
score: 9.0
evidence: 免训练视觉token削减，压缩多模态上下文以加速MLLM推理
tldr: 多模态大模型上下文长度带来二次复杂度开销，制约实际部署。论文提出filter-correlate-compress框架，在视觉编码器内以冗余度量筛选丢弃视觉token，并通过关联机制回收被丢弃token的信息以减少损失。实验表明该免训练方法在加速预填充的同时保持多模态任务精度，为MLLM高效推理提供了可复用方案。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态大模型对上下文长度的二次复杂度带来计算与显存挑战，限制实际部署。
method: 提出免训练filter-correlate-compress框架，基于冗余度量过滤视觉token并用关联机制回收信息。
result: 在预填充阶段显著缩短多模态上下文长度，同时较好保持下游任务精度。
conclusion: 过滤与信息回收结合的token削减策略可有效加速多模态大模型推理。
---

## Abstract
The quadratic complexity of Multimodal Large Language Models (MLLMs) with respect to context length poses significant computational and memory challenges, hindering their real-world deployment. In the paper, we devise a ''filter-correlate-compress'' framework to accelerate the MLLM by systematically optimizing multimodal context length during prefilling. The framework first implements FiCoCo-V, a training-free method operating within the vision encoder. It employs a redundancy-based token discard mechanism that uses a novel integrated metric to accurately filter out redundant visual tokens. To mitigate information loss, the framework introduces a correlation-based information recycling mechanism that allows preserved tokens to selectively recycle information from correlated discarded tokens with a self-preserving compression, thereby preventing the dilution of their own core content. The framework's FiCoCo-L variant further leverages task-aware textual priors to perform token reduction directly within the LLM decoder. Extensive experiments demonstrate that the FiCoCo series effectively accelerates a range of MLLMs, achieves up to 14.7× FLOPs reduction with 93.6% performance retention. Our methods consistently outperform state-of-the-art training-free approaches, showcasing effectiveness and generalizability across model architectures, sizes, and tasks without requiring retraining.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：多模态大模型（MLLM）将大量视觉 token 与文本 token 拼接后送入 LLM 解码器，上下文长度显著增加，而自注意力对上下文长度呈二次复杂度，导致预填充（prefilling）阶段的计算与显存开销成为部署瓶颈。论文举例称，Qwen2-VL 在高分辨率视觉问答中预填充时间可占总延迟的约 80%。
- **关键矛盾**：自然图像/视频信号冗余度高，视觉 token 数量通常远多于文本 token；但简单丢弃视觉 token 又会造成任务相关信息损失。
- **整体含义**：论文提出一个免训练（training-free）的“**过滤—关联—压缩**”（filter-correlate-compress）框架，在预填充阶段系统性地缩短多模态上下文长度。该框架包含两个变体：
  - **FiCoCo-V**：在视觉编码器内执行 token 削减，主要处理视觉冗余；
  - **FiCoCo-L**：在 LLM 解码器内利用任务感知的文本先验执行 token 削减。
- **目标**：在不重新训练模型的前提下，尽可能保持下游任务性能，同时显著降低 FLOPs、提升吞吐量，并展示跨模型架构、规模与图像/视频任务的泛化性。

## 2. 方法论：核心思想、关键技术与流程

### 2.1 整体框架

- 三阶段流水线：
  1. **Filter（过滤）**：基于冗余度量识别并丢弃冗余视觉 token；
  2. **Correlate（关联）**：为每个被丢弃 token 寻找与之相关的保留 token，建立信息回收路径；
  3. **Compress（压缩）**：将丢弃 token 的信息有选择地回收到保留 token，同时避免保留 token 自身信息被过度稀释。
- 核心思想：不是简单剪枝，而是“**先丢弃、再回收**”；通过 token 自适应关联数量与自保持压缩，在压缩率与信息保真之间取得平衡。
- 两个变体分别部署在视觉编码器和 LLM 解码器；压缩模块相同，但冗余度与关联矩阵的计算方式不同。

### 2.2 FiCoCo-V：视觉编码器内的 token 削减

- **Filter 阶段：冗余度度量**
  - **视觉感知冗余**：用视觉 token 从其他视觉 token 接收到的平均注意力衡量冗余；接收注意力越多，说明自身信息越不独特、越可被替代。形式为对自注意力矩阵按行平均。
  - **语义感知冗余**：利用视觉编码器的 `[CLS]` token 注意力作为全局语义线索，并对该注意力取负号，表示语义重要性越高越不应丢弃。对无 `[CLS]` 的模型（如 SigLIP），用所有视觉 token 的 key 平均值与各 token 的余弦相似度替代。
  - **综合冗余分数**：`s_i = λ·(平均视觉注意力) − (1−λ)·CLS注意力`，其中 λ 平衡两类因素；分数越高越倾向丢弃，通过 topK 筛选。
  - **局部惩罚策略**：将冗余分数还原到 2D 网格并划分窗口，对窗口内最高分进行缩放，抑制空间上过度集中的丢弃，鼓励丢弃 token 在空间上更均匀分布。
- **Correlate 阶段：关联矩阵与自适应 K**
  - 对每个被丢弃 token 与所有保留 token 构造关联矩阵；FiCoCo-V 直接使用视觉自注意力权重作为“直接关联”。
  - 不采用固定 K，而是对关联矩阵每一行计算 ε 分位数阈值 τ_i；若关联分数 ≥ τ_i，则对应保留 token 被视为相关 token。每个被丢弃 token 可关联数量可变的保留 token，形成“稠密”信息通路。
  - 论文通过“Pairwise Token Correlation Gap”（top-1 与 top-2 关联分数差）分析说明固定 K 不足：不同层差异很大，有的层集中在单一强关联，有的层多个候选关联接近。
  - 当 K=0 等价于剪枝，K>0 等价于 token 合并；方法可视为逐 token 自适应地在剪枝与合并之间切换。
- **Compress 阶段：自保持压缩**
  - 设丢弃 token 集合为源集合 S，保留 token 集合为目标集合 T；对每个保留 token j，聚合与其相关的丢弃 token 信息。
  - 更新形式为：保留 token 原特征加上按关联权重分配的丢弃 token 特征，再除以 `1 + 聚合权重和`。权重 α_ij 表示第 i 个丢弃 token 的信息分配给第 j 个相关保留 token 的比例，按该丢弃 token 对所有相关保留 token 的关联分数归一化。
  - 设计目的：保留 token 始终以自身信息为主导，避免像简单平均那样随丢弃 token 增多而被稀释；同时强关联的丢弃 token 可贡献更多信息。论文称该策略保证保留 token 至少保留 50% 的原始信息。
  - 与“收敛式”关联（把所有丢弃 token 合并到一个额外 token）相比，本文“稠密”关联把信息分散到多个保留 token，实验效果更好。

### 2.3 FiCoCo-L：LLM 解码器内的任务感知 token 削减

- **动机**：FiCoCo-V 在视觉编码器内仅依据视觉内容判断冗余，任务无关，可能无法保留与问题相关的视觉信息；FiCoCo-L 利用文本指令作为任务先验。
- **任务感知冗余度**：
  - 在 LLM 解码器中，视觉 token 从文本 token 接收的注意力可反映任务相关性；接收文本注意力越多，任务相关性越高，冗余度应越低。
  - 综合分数为 `s_i = β·(平均视觉注意力) − (1−β)·(平均文本注意力)`，β 平衡视觉冗余与任务相关性。
  - 论文发现局部惩罚策略在 FiCoCo-L 中略降性能，因此移除；原因是其可能削弱任务先验。
- **任务感知关联**：
  - 除直接注意力关联外，引入以文本 token 为桥的间接语义关联：若两个视觉 token 的注意力峰值集中在相同文本 token 上，则关联更强。
  - 关联矩阵为直接关联与间接关联的加权组合：`C = γ·直接注意力 + (1−γ)·文本桥接关联`。
  - 同样使用 token 自适应阈值选择相关保留 token，并进行自保持压缩。
- **实现特点**：作者称核心实现可插拔、可张量化批量推理，额外代码量少于 10 行（指核心公式实现）。

## 3. 实验设计：数据集、模型、基准与对比方法

- **模型覆盖**：
  - 图像理解：LLaVA-1.5-7B、LLaVA-1.5-13B、LLaVA-NeXT-7B、Qwen2-VL-7B；
  - 视频理解：Video-LLaVA。
- **图像任务数据集/基准**：
  - LLaVA-1.5：SQA、VQAT/TextVQA、POPE、GQA、MMB、VQAv2；
  - LLaVA-NeXT：MMB、SQA、VQAT、MMMU；
  - Qwen2-VL：MMB、POPE、VQAT，并在 600/500/400 token 预算下比较。
- **视频任务数据集**：
  - TGIF、MSVD、MSRVTT、ActivityNet。
- **对比方法**：
  - ToMe、FastV、SparseVLM、PDrop、PruMerge；部分模型/数据集上只比较其中部分方法。
- **评价指标**：
  - 任务准确率/平均准确率、平均性能保留率（Avg%）、TFLOPs、吞吐量（img/s）；视频任务使用平均准确率与保留率。
- **实验类型**：
  - 主实验：LLaVA-1.5-7B/13B、LLaVA-NeXT-7B、Qwen2-VL-7B、Video-LLaVA；
  - 消融实验：FiCoCo-V 与 FiCoCo-L 的 Filter/Correlate/Compress 各阶段；
  - 效率分析：TFLOPs 与吞吐量；
  - 定性分析：可视化丢弃 token、信息回收路径与相关保留 token。

## 4. 资源与算力

- 论文**未明确说明**使用的 GPU 型号、GPU 数量、训练时长或具体推理硬件环境。
- 方法本身是**免训练**的，不需要额外训练 MLLM；但实验中的推理/评测硬件、显存占用、能耗、实际延迟测量环境均未在文中给出。
- 文中提供了 TFLOPs 与吞吐量数据，但没有报告具体测量平台和实现细节；代码已开源（GitHub 链接）。

## 5. 实验数量与充分性

- **实验数量**：论文包含约 7 个主要表格（主对比、跨模型对比、Qwen token 预算、视频、两组消融、效率分析）以及定性可视化，覆盖：
  - 4 类图像 MLLM 与 1 类视频 MLLM；
  - 多个图像/视频基准；
  - 多组计算预算/ token 预算；
  - 三阶段消融；
  - 效率与定性分析。
- **充分性**：
  - 覆盖模型架构、规模、图像/视频任务和压缩预算，主实验较丰富；
  - 消融实验对 Filter、Correlate、Compress 的关键设计均有验证；
  - 但消融主要在 SQA/TextVQA、固定 1.5 TFLOPs 下进行，未在所有模型和数据集上重复，超参数敏感性分析（λ、β、γ、ε、窗口大小 W 等）展示较少。
- **公平性/客观性**：
  - 多数对比在相近 TFLOPs 或 token 预算下进行，且使用公开基准；
  - 但部分对比的预算并不完全一致：例如 LLaVA-NeXT 上 PDrop 为 5.0 TFLOPs，而 FiCoCo 为 2.9 TFLOPs；部分表格中基线 TFLOPs 与本文方法有约 0.1 的取整差异；
  - 不同模型上对比方法覆盖不完全一致（如 13B 上部分基线缺少 VQAv2，Qwen2-VL 仅对比 SparseVLM，视频仅对比 FastV/SparseVLM）；
  - 未报告多次运行的方差/置信区间，统计显著性未讨论。

## 6. 主要结论与发现

- **总体效果**：FiCoCo 系列在多种 MLLM 上一致优于现有免训练 token 削减方法，在显著降低 FLOPs 的同时保持较高性能。
- **极端压缩表现**：
  - LLaVA-1.5-7B：TFLOPs 从 8.5 降至 1.5（↓82.4%），FiCoCo-V/L 平均性能保留约 92.7%/92.8%；论文称相对基线最高约 5.7× FLOPs 降低并保留 92.8% 性能。
  - LLaVA-NeXT-7B：TFLOPs 从 42.7 降至 2.9（↓93.2%，约 14.7× 降低），FiCoCo-L 保留 93.6% 平均性能，FiCoCo-V 保留 93.0%。
  - LLaVA-1.5-13B：TFLOPs 从 24.9 降至 15.4（↓47.6%），FiCoCo-V/L 平均保留 95.5%/96.9%，优于 SparseVLM。
  - Qwen2-VL：在 600 token 预算下保持约 98.6%/98.7% 性能；继续压缩每 100 token 平均仅下降约 0.8%。
  - Video-LLaVA：TFLOPs 从 29.7 降至 2.6（↓91.2%），FiCoCo-V/L 保留约 92.8%/91.4%，FiCoCo-V 显著优于 FastV 与 SparseVLM。
- **FiCoCo-V 与 FiCoCo-L 的差异**：
  - 计算预算较宽松时，FiCoCo-L 通常更好，因其利用任务文本先验聚焦问题相关区域；
  - 极端压缩下两者性能接近，因为都只能保留最核心视觉元素；
  - 视频任务中 FiCoCo-V 更强，作者认为视频视觉冗余更高，压缩有助于关注显著内容。
- **消融发现**：
  - FiCoCo-V 中语义感知冗余影响最大，视觉感知冗余与局部惩罚均有贡献；
  - 固定 K=0/1/2 均不如 token 自适应 K；固定小 K 可能导致过度稀释与噪声；
  - “稠密”关联优于“收敛”关联；
  - 自保持压缩优于简单平均压缩；
  - FiCoCo-L 中视觉感知与任务感知冗余均有用但无单一主导；间接文本桥接关联有帮助；局部惩罚反而略降性能。
- **效率**：LLaVA-NeXT 上 FiCoCo-V/L 吞吐量分别提升约 107.9%/71.1%；LLaVA-1.5 上分别提升约 43.5%/29.1%。

## 7. 优点

- **免训练、可插拔**：无需重训练即可用于现成 MLLM，工程部署门槛较低；作者称核心实现改动少。
- **三阶段设计完整**：不仅“丢弃”，还显式考虑“信息回收到哪里、如何回收”，比单纯剪枝更细致。
- **冗余度量更全面**：FiCoCo-V 融合视觉感知与语义感知冗余；FiCoCo-L 进一步引入任务感知文本先验，避免仅凭视觉显著性判断。
- **token 自适应关联**：通过分位数阈值动态决定每个丢弃 token 关联多少保留 token，避免固定 K 的偏差；并用相关性分析支撑设计。
- **自保持压缩**：在回收信息时保护保留 token 自身语义，缓解渐进式信息稀释。
- **实验覆盖面较广**：跨 LLaVA-1.5、LLaVA-NeXT、Qwen2-VL、Video-LLaVA，涵盖图像与视频、多种规模与预算，并包含消融、效率与定性分析。
- **效率收益显著**：在多个设置下实现大幅 FLOPs 降低与吞吐提升，且性能保留率较高。

## 8. 不足与局限

- **算力与实现细节缺失**：未报告 GPU 型号/数量、推理硬件、显存占用、实际端到端延迟与能耗；TFLOPs/吞吐量数据的测量环境不明确。
- **超参数与敏感性**：λ、β、γ、ε、窗口大小 W、压缩率等超参数未系统展示敏感性分析；不同

不同模型、数据集与压缩预算下的最优超参数配置可能不一致，论文未给出统一的选择规则或自动调参策略；实际部署时需针对模型和任务重新校准 λ、β、γ、ε、窗口大小等，增加使用成本。

- **压缩位置与层级策略不够透明**：FiCoCo-V 在视觉编码器的哪一层执行压缩、FiCoCo-L 在解码器的哪些层执行压缩、是否逐层递归压缩、压缩后 token 位置编码如何调整等实现细节展示有限；这些因素可能显著影响不同架构上的表现，但论文未系统讨论。
- **理论保证有限**：自保持压缩声称保留 token 至少保留 50% 的原始信息，但这主要是加权形式上的性质，并不等价于任务相关信息保留；论文缺少信息论误差界、任务损失上界或压缩后表示偏差的理论分析。
- **注意力作为重要性代理的局限**：冗余度与关联矩阵高度依赖注意力权重，而注意力可能受位置偏差、注意力汇聚（attention sink）、层归一化、因果掩码、文本长度和提示格式影响。在长文本、多轮对话、系统提示较长或任务文本稀疏时，文本注意力可能被非任务 token 稀释，FiCoCo-L 的任务感知冗余判断可能偏移。
- **跨架构泛化验证仍有限**：对无 `[CLS]` 模型采用 key 均值余弦相似度替代语义冗余，但其有效性验证较少；Qwen2-VL 的动态分辨率、Video-LLaVA 的时序 token、未来任意分辨率或早融合架构上的适用性仍需进一步检验。
- **任务覆盖不够全面**：实验主要覆盖通用视觉问答、OCR/TextVQA、POPE、GQA、MMB、MMMU 和若干视频问答基准，尚未覆盖文档理解、图表推理、细粒度定位、多图推理、长视频理解、多轮对话、幻觉检测与安全性等场景；平均性能保留率也可能掩盖个别任务上的明显下降。
- **未与训练式压缩方法对比**：论文主要与 ToMe、FastV、SparseVLM、PDrop、PruMerge 等免训练方法比较，未与需要训练或微调的 token 压缩、蒸馏、剪枝方法在同等压缩率下比较，因此难以判断该框架相对训练式方案的上限差距。
- **额外开销分解不足**：FiCoCo-L 需要计算文本注意力并构造文本桥接关联，FiCoCo-V 需要构造关联矩阵与分位数阈值；虽然整体 TFLOPs 和吞吐量有收益，但论文未分解过滤、关联、压缩各阶段的额外计算与显存开销，也未报告峰值显存、KV cache 变化和端到端实际延迟。
- **视频评估覆盖较窄**：视频任务仅基于 Video-LLaVA，未说明帧采样策略、时序冗余建模和长视频场景下的表现；FiCoCo-V 在视频上更强这一结论是否适用于其他视频 MLLM 仍需验证。
- **复现与实现细节**：虽然代码已开源，但论文未详细说明依赖版本、实验脚本、批处理设置和推理框架；不同实现可能影响吞吐量与 TFLOPs 数据的可比性。
- **鲁棒性与安全性未评估**：未讨论对抗扰动、分布偏移、偏见或噪声输入下冗余度量是否稳定，也未分析压缩是否可能放大幻觉或遗漏关键安全信息。

## 9. 总体评价与适用场景

- 总体而言，论文提出的 FiCoCo 框架在“免训练多模态 token 压缩”方向上设计完整、工程可插拔性较强，核心贡献在于把 token 削减从单纯剪枝扩展为“过滤—关联—压缩”的信息回收流程，并通过视觉感知、语义感知和任务感知冗余度量提升压缩选择的合理性。
- 实验表明，该方法在多种 MLLM、图像与视频任务以及较高压缩率下具有较强竞争力，FLOPs 降低和吞吐提升明显，适合作为现成 MLLM 部署加速的候选方案。
- 但其结论仍应谨慎看待：实际收益依赖具体模型、任务、压缩预算和超参数配置；对任务敏感型场景、长文本提示、细粒度视觉任务和长视频场景，需要额外验证压缩后性能与额外开销。
- 未来工作可关注：自动超参数选择、层级自适应压缩、注意力偏差校正、理论误差分析、与训练式压缩方法结合，以及在真实硬件上报告端到端延迟、显存和能耗。

（完）
