---
title: "EarlyTom: Early Token Compression Completes Fast Video Understanding"
title_zh: EarlyTom：早期token压缩实现快速视频理解
authors: "Wang, Hesong, Jin, Xin, Lu, Lu, Li, Chenhaowen, Chen, Jian, Liu, Qiang, Wang, Huan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_EarlyTom_Early_Token_Compression_Completes_Fast_Video_Understanding_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 8.0
evidence: 在视觉编码器内部压缩token以降低首token延迟并保持精度
tldr: 视频大模型处理大量视觉token导致推理低效，现有方法多在预填充后期才做压缩，视觉编码器耗时未被优化。本文指出视觉编码占首token延迟的主要部分，因此提出EarlyTom，在编码器内部即进行早期token压缩，而非仅在编码后压缩。实验显示该方法在极低token保留率下仍保持与全token基线相当的精度，同时显著降低首token延迟，为视频理解的高效部署提供了新的压缩时机选择。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-earlytom-early-token-compression-completes-fast-video-understanding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1024, \"height\": 729}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-earlytom-early-token-compression-completes-fast-video-understanding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 502, \"height\": 376}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-earlytom-early-token-compression-completes-fast-video-understanding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 503, \"height\": 374}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-earlytom-early-token-compression-completes-fast-video-understanding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 503, \"height\": 376}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-earlytom-early-token-compression-completes-fast-video-understanding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 2158, \"height\": 1368}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-earlytom-early-token-compression-completes-fast-video-understanding-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 726, \"height\": 433}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-earlytom-early-token-compression-completes-fast-video-understanding-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 726, \"height\": 433}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-earlytom-early-token-compression-completes-fast-video-understanding-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 727, \"height\": 434}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-earlytom-early-token-compression-completes-fast-video-understanding-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-earlytom-early-token-compression-completes-fast-video-understanding-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-earlytom-early-token-compression-completes-fast-video-understanding-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 4, \"index\": 11, \"width\": 1370, \"height\": 620}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-earlytom-early-token-compression-completes-fast-video-understanding-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 4, \"index\": 12, \"width\": 823, \"height\": 297}]"
motivation: 视频大模型视觉token数量庞大，现有压缩多在预填充后期，编码器效率未优化。
method: 将token压缩前移至视觉编码器内部执行早期压缩，减少冗余视觉token。
result: 在极低保留率下保持接近全token精度并大幅降低首token延迟。
conclusion: 表明压缩时机前移是提升视频大模型推理效率的有效途径。
---

## Abstract
Video large language models (Video-LLMs) have demonstrated strong capabilities in video understanding tasks. However, their practical deployment is still hindered by the inefficiency introduced by processing massive amounts of visual tokens. Although recent approaches achieve extremely low token retention ratios while maintaining accuracy comparable to full-token baselines, most of them perform compression only at the late stage of prefilling, leaving the efficiency of the vision encoder unoptimized. In this paper, we first show that vision encoding contributes a large portion to the time-to-first-token (TTFT). Therefore, instead of compressing visual tokens only after the vision encoder, performing compression inside the encoder still leaves substantial room for exploration. Based on this insight, we propose EarlyTom, a training-free token compression framework that performs early-stage visual token compression inside the vision encoder, enabling significantly better TTFT reduction and higher throughput. In addition, we introduce a decoupled spatial token selection strategy that improves the overall compression effectiveness. EarlyTom reduces TTFT by up to 2.65x and FLOPs by up to 61% on a single NVIDIA A100 GPU for the LLaVA-OneVision-7B model, while maintaining accuracy comparable to the full-token baseline. These improvements substantially enhance the practicality of deploying Video-LLMs in real-world production scenarios.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：Video-LLM 需要处理大量视觉 token，推理成本高，实际部署受限于首 token 延迟（TTFT）。作者通过延迟剖析发现，**视觉编码阶段**是 TTFT 的主要瓶颈之一：基线中视觉编码占 TTFT 的 36.3%；在 HoliTom、VisionZip 等已优化 LLM prefill 的方法中，该比例分别升至 55.8% 和 68.4%。
- **现有方法不足**：多数 training-free token 压缩方法在视觉编码器之后或 LLM 内部压缩，主要优化 prefill 后期，未充分优化视觉编码器本身；部分方法还引入额外 token 处理开销。例如 HoliTom 的 token 处理开销相对基线增加 121.9%（+78 ms）。
- **整体含义**：论文主张把 token 压缩时机**前移到视觉编码器内部**，并辅以编码后的空间 token 选择，从而同时降低视觉编码与 LLM prefill 成本，显著改善 TTFT、FLOPs 和吞吐，同时保持接近全 token 基线的精度。其核心信息是：**压缩时机本身是 Video-LLM 推理加速的关键维度**。

## 2. 方法论

- **核心思想**：提出 **EarlyTom**，一个 training-free 的两阶段视频 token 压缩框架：
  1. **Stage I：视觉编码器内部帧合并**，在视觉编码过程中压缩时间冗余；
  2. **Stage II：解耦空间 token 选择**，在视觉编码后进一步压缩空间 token，并避免 attention sink 带来的选择偏差。
- **关键观察：视频 sink token**：作者可视化 SigLIP 注意力图，发现某些空间位置在跨帧中持续获得异常高注意力，形成“竖向条纹”。这些 sink token 的 query/key 范数异常大，会吸收大量注意力，导致原始注意力分数不能直接代表 token 重要性。因此，简单全局 Top-K 可能忽略其他帧/区域的语义信息。
- **Stage I：Inner Vision Encoder Frame Compression**
  - **流式帧分割**：对相邻帧对应空间位置的 token 计算余弦相似度，并用 EMA 平滑；当平滑相似度低于阈值 `ε_seg` 时切分视频段。
  - **中间帧合并**：对每段首尾之外的中间帧，仅当相邻帧相似度高于 `ε_merge`，且大于下一对帧的相似度时，才合并，采用局部最优策略。
  - **加权帧合并**：按相似度对两帧特征加权融合，使合并表示更集中于语义重要内容，减少时间变化不均造成的歧义。
  - 合并发生在视觉编码器的若干选定层；实验表明从 **Layer 6** 开始合并能在精度与吞吐之间取得最佳平衡。
- **Stage II：Decoupled Spatial Token Selection**
  - **动态/静态帧解耦**：将合并后的帧分为动态帧和静态帧；每段的首帧和尾帧视为动态帧，中间帧视为静态帧，因为首尾帧通常更具判别力。
  - **动态帧全局 Top-K**：对动态帧按 per-token attention score 做全局 Top-K 选择，并结合 Stage I 的压缩率重新缩放选择比例，以保留运动敏感 token。
  - **静态帧局部窗口 Top-K**：将静态帧划分为若干等大小局部窗口，在每个窗口内选择注意力最高的 token，以尽量保持原始空间分布，缓解 sink token 造成的全局选择偏差。
  - 最后按原始顺序重组动态帧与静态帧的保留 token，送入 LLM。
- **系统协同设计**：将部分静态 token 选择卸载到 CPU，GPU 负责动态 token 选择；并开发自定义 Triton kernel 提升执行效率。实现中还集成了 HoliTom 的 inner-LLM merging 技术。
- **算法流程概括**：视频帧 → 视觉编码器内按相似度分段与中间帧加权合并 → 编码后按动态/静态帧解耦 → 动态帧全局 Top-K、静态帧局部窗口 Top-K → 按原顺序重组 → 输入 LLM。

## 3. 实验设计

- **数据集/ benchmark**：四个主流视频理解基准：
  - MVBench
  - EgoSchema
  - LongVideoBench
  - VideoMME
- **评价指标**：
  - 精度：各 benchmark 准确率及平均分；
  - 效率：TTFT、throughput（tokens/s）、prefilling FLOPs、FLOPs ratio。
- **模型与实现**：
  - 基于 **LLaVA-OneVision-0.5B/7B**；
  - 视觉编码器为预训练 **SigLIP**；
  - 按官方配置均匀采样 32 帧；
  - 使用 LMMs-Eval 框架评测；
  - TTFT 用 NVIDIA Nsight Systems profiler 测量；
  - throughput 为 warm-up 后多次推理的平均结果。
- **对比方法**：FastV、PyramidDrop、DyCoke、VisionZip、PruneVid、FastVID、HoliTom。
- **实验类型**：
  - 7B 模型主实验：25%、20%、15%、10% 四档 token 保留率；
  - 0.5B 模型跨 backbone 实验：同样四档保留率；
  - 消融实验：不同帧合并起始层（Layer 4/6/8/10）、不同 token 采样方式（Random/Top-K/EarlyTom）、Stage I/Stage II 模块贡献。

## 4. 资源与算力

- 论文为 **training-free** 方法，**无需训练**，因此没有训练时长或训练算力消耗。
- 推理效率实验在 **单张 NVIDIA A100 GPU** 上测量；文中也提到实验在 **NVIDIA A100 和 RTX 4090** 上进行。
- 未明确说明：
  - 使用的 GPU 总数量；
  - 全部实验的总运行时长；
  - CPU 型号及 CPU-GPU 异构配置细节；
  - 能耗、成本或生产环境部署资源。
- 使用了自定义 Triton kernel，并以 Nsight Systems 进行 TTFT 剖析。

## 5. 实验数量与充分性

- **实验规模**：主要有 5 张结果表：
  - 2 张主表：7B 与 0.5B，各覆盖 4 档保留率、4 个 benchmark、7 个对比方法；
  - 3 张消融表：帧合并层数、采样策略、压缩模块组合。
- **覆盖范围**：覆盖主流视频理解 benchmark、两个模型规模、多个压缩率、多个 SOTA training-free 基线，并做了模块级消融，整体较充分。
- **客观性与公平性**：
  - 效率指标在同一硬件、同一输入设置下测量，使用统一评测框架，具有一定可比性；
  - 但文中说明部分对比方法的精度结果“来自 HoliTom”，并非全部在同一实验环境下重新复现，可能存在实现与评测差异；
  - EarlyTom 使用自定义 Triton kernel、CPU-GPU 协同和 HoliTom 的 inner-LLM merging，系统级实现差异可能影响效率对比的公平性；
  - 未报告多次实验的方差、置信区间或统计显著性。
- **充分性不足**：缺少更多 Video-LLM 家族、更多视觉编码器、不同帧数/分辨率、真实长视频或流式视频场景、阈值敏感性完整分析、CPU 配置影响、解码阶段质量和生成内容评估等。

## 6. 主要结论与发现

- 视觉编码是 Video-LLM TTFT 的重要瓶颈，把压缩前移到视觉编码器内部可显著提升效率。
- 在 LLaVA-OneVision-7B、10% token 保留率下：
  - TTFT 从基线 889.9 ms 降至 336.2 ms，约 **2.65× 降低**；
  - FLOPs 从 82.6T 降至 32.2T，约 **61% 降低**；
  - throughput 从 24.4 提升至 31.6 tokens/s，约 **1.3× 提升**；
  - 四个 benchmark 平均分 56.2，对比全 token 基线 58.4，保持约 **96.2%** 相对精度。
- 在 25% 保留率下，EarlyTom 平均分 58.2，达到基线 99.7%，TTFT 426.3 ms，throughput 32.9 tokens/s；HoliTom 精度略高（58.8）但 TTFT 661.3 ms、吞吐 29.9 tokens/s，效率明显更低。
- 0.5B 模型上同样有效：10% 保留率下 TTFT 280.1 ms，FLOPs 29.6T，平均分 39.4，约为基线 40.5 的 97.3%。
- 消融显示：
  - Stage I 单独使用保留约 73.9% token，平均分 58.4；Stage II 单独使用 20% token，平均分 58.4；二者结合在 20% token 下平均分 58.8，优于任一单独模块；
  - 从 Layer 6 开始帧合并取得最佳精度-吞吐平衡；
  - 局部窗口采样在效率和精度之间优于全局 Top-K 与随机采样。
- 结论：早期 token 压缩可在不牺牲过多精度的前提下显著降低 TTFT 和 FLOPs，并提升吞吐，具有实际部署潜力。

## 7. 优点

- **问题洞察清晰**：通过 TTFT 组成剖析明确指出视觉编码器是常被忽视的瓶颈，而不是只优化 LLM prefill。
- **压缩时机创新**：将 token 压缩前移到视觉编码器内部，直接优化最昂贵的阶段，区别于大多数 post-encoder 或 inner-LLM 压缩方法。
- **两阶段互补设计**：时间维度的帧合并与空间维度的解耦选择结合，兼顾时间冗余和空间分布。
- **关注 attention sink 偏差**：通过动态/静态帧解耦和局部窗口 Top-K，缓解全局注意力选择偏向 sink token 的问题。
- **系统级协同**：CPU-GPU 异构卸载和 Triton kernel 降低额外开销，体现算法与系统协同优化。
- **training-free、plug-and-play**：无需训练，易于集成到现有 Video-LLM。
- **实验较全面**：覆盖 4 个主流 benchmark、2 个模型规模、4 档压缩率、多个 SOTA 基线和多组消融。

## 8. 不足与局限

- **模型覆盖有限**：仅在 LLaVA-OneVision-0.5B/7B + SigLIP 上验证，未覆盖 Qwen2.5-VL、InternVL、VideoLLaMA 等其他 Video-LLM 或视觉编码器，泛化性仍需验证。
- **压缩率非严格固定**：Stage I 的保留率随输入样本冗余度变化，Table 5 中平均约 73.9%，实际部署时压缩率和延迟可能具有样本依赖性。
- **超参数与阈值依赖**：帧分割阈值、合并阈值、合并起始层、局部窗口大小等需要调参；主文未给出完整敏感性分析，附录超参未在给定

- **超参数与阈值依赖（续）**：附录超参未在给定的正文中完整呈现，复现时需依赖附录或开源代码；此外，分割阈值 `ε_seg`、合并阈值 `ε_merge`、局部窗口大小、CPU 卸载比例等对精度—延迟权衡的影响仍缺少系统敏感性分析。
- **低保留率下精度损失不可忽略**：10% token 保留率时平均分 56.2 对基线 58.4，虽保持约 96.2% 相对精度，但已出现可感知下降；不同 benchmark 的敏感度可能不同，论文未逐任务讨论最坏情况。
- **评测任务类型有限**：主要覆盖多选题式视频理解基准，未评估生成式视频问答、时序定位、细粒度动作识别、长视频推理链等任务，因而对生成质量和细粒度时序信息的保持能力仍不明确。
- **效率评估边界有限**：TTFT、FLOPs 和吞吐是核心指标，但未充分报告端到端延迟、解码阶段开销、CPU 侧开销、峰值显存、批处理/多请求服务场景下的表现，也未给出能耗或成本分析。
- **对比公平性仍有隐忧**：部分基线精度结果来自 HoliTom，并非全部在同一环境下重新复现；EarlyTom 还结合了自定义 Triton kernel、CPU-GPU 协同和 HoliTom 的 inner-LLM merging，系统实现差异可能放大效率优势。
- **鲁棒性风险**：动态/静态帧划分依赖“段首尾帧更具判别力”的假设，对镜头切换、运动突变、静态长镜头等场景可能不稳健；帧合并也可能在相似度阈值附近引入时序细节丢失。
- **统计报告不足**：未报告多次运行的方差、置信区间或显著性检验，效率与精度差异的稳定性缺少量化支撑。
- **系统可移植性**：Triton kernel 与 CPU-GPU 异构卸载依赖具体硬件和实现栈，迁移到其他 GPU、边缘设备或不同推理框架时的收益仍需验证。

## 9. 总体评价

总体而言，论文的核心贡献在于把视频 token 压缩的时机前移到视觉编码器内部，并通过“帧合并 + 解耦空间选择”的两阶段设计，在 training-free 条件下同时降低视觉编码与 LLM prefill 成本。其问题洞察、方法设计和系统协同较完整，实验覆盖了主流 benchmark、两个模型规模和多个 SOTA 基线，结论具有较强说服力。主要局限在于模型与任务覆盖仍偏窄、低保留率下精度损失和超参数敏感性未充分量化、效率对比受系统实现差异影响，且缺少统计显著性与真实部署场景验证。若用于实际部署，建议结合目标硬件和任务分布重新校准阈值，并补充端到端延迟、显存与生成质量评估。

（完）
