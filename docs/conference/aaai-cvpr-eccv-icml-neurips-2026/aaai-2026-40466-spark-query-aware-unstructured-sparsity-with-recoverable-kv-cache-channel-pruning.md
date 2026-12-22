---
title: "SparK: Query-Aware Unstructured Sparsity with Recoverable KV Cache Channel Pruning"
title_zh: SparK：查询感知的非结构化稀疏与可恢复KV缓存通道剪枝
authors: "Huanxuan Liao, Yixing Xu, Shizhu He, Guanchen Li, Xuanwu Yin, Dong Li, Emad Barsoum, Jun Zhao, Kang Liu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40466/44427"
tags: ["query:token-accel"]
score: 9.0
evidence: 查询感知的KV缓存通道剪枝，降低缓存开销并保持精度
tldr: 长上下文推理中KV缓存随序列增长成为瓶颈，现有token驱逐或合并方法忽视了通道维度的细粒度重要性差异。论文提出SparK，基于查询感知的非结构化稀疏对KV缓存通道进行剪枝，并设计可恢复机制以保留关键信息。实验表明该方法在显著降低缓存开销的同时更好保持模型精度，为高效长文本推理提供了新的压缩视角。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有KV缓存压缩方法多沿时间轴做token驱逐或合并，忽略了特征通道间的重要性差异，难以兼顾效率与精度。
method: 提出SparK，基于查询感知评估通道显著性，对KV缓存执行非结构化通道剪枝并支持信息恢复。
result: 在长上下文推理中有效压缩KV缓存，较现有方法在相同压缩率下取得更好的精度保持。
conclusion: 通道维度的细粒度剪枝为高效LLM推理提供了兼顾内存与准确性的新路径。
---

## Abstract
Long-context inference in large language models (LLMs) is increasingly constrained by the KV cache bottleneck: memory usage grows linearly with sequence length, while attention computation scales quadratically. Existing approaches address this issue by compressing the KV cache along the temporal axis through strategies such as token eviction or merging to reduce memory and computational overhead. However, these methods often neglect fine-grained importance variations across feature dimensions (i.e., the channel axis), thereby limiting their ability to effectively balance efficiency and model accuracy. In reality, we observe that channel saliency varies dramatically across both queries and positions: certain feature channels carry near-zero information for a given query, while others spike in relevance. To address this oversight, we propose SPARK, a training-free plug-and-play method that applies unstructured sparsity by pruning KV at the channel level, while dynamically restoring the pruned entries during attention score computation. Notably, our approach is orthogonal to existing KV compression and quantization techniques, making it compatible for integration with them to achieve further acceleration. By reducing channel-level redundancy, SPARK enables processing of longer sequences within the same memory budget. For sequences of equal length, SPARK not only preserves or improves model accuracy but also reduces KV cache storage by over 30% compared to eviction-based methods. Furthermore, even in an aggressive pruning ratio of 80%, SPARK maintains performance with less degradation than 5% compared to the based eviction method, demonstrating robustness and effectiveness. Our code will be available at \url{https://github.com/AMD-AIG-AIMA/AMD-Spark}.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **核心问题**：长上下文 LLM 推理中，KV cache 随序列长度线性增长，注意力计算随长度二次增长，成为内存与延迟瓶颈。现有 KV 压缩主要沿**时间轴**做 token 驱逐/合并，或沿**空间轴**共享层/头、沿**通道轴**做低秩或结构化剪枝，但普遍忽视特征通道维度上细粒度、token 相关的重要性差异。
- **整体含义**：论文观察到通道显著性在不同 query 和不同 token 位置间差异巨大：某些通道对给定 query 近乎零信息，另一些通道相关性突增。因此，静态、结构化的通道剪枝难以兼顾压缩率与精度。作者提出 **SPARK**，一种**训练-free、即插即用、模型无关**的 KV cache 通道级非结构化剪枝与可恢复方法，作为现有 token 驱逐、层/头压缩和量化技术的**正交补充**。
- **目标**：在相同内存预算下支持更长序列；在相同序列长度下保持或提升精度，并相对驱逐式方法减少 KV 存储（摘要称超过 30%，在 80% key 通道剪枝下总 KV 约减 40%）。

## 2. 方法论

- **核心思想**：将 KV cache 通道剪枝视为**关键通道集合选择问题**：对每个 head、每个 token 选择保留最具显著性的通道子集；被剪通道不直接丢弃为零，而是在注意力计算时通过轻量统计恢复函数近似重建，以减轻注意力分数失真。
- **动机观察**：
  - 通道重要性具有**token-wise 非结构化稀疏性**：不同 token 依赖不同通道子集；通道跨 token 的变异系数平均超过 1.1。
  - **保留维度结构**很重要：用极小常量替代被剪通道比直接移除/置零显著更好；进一步用 query-aware 恢复可进一步降低损失。
- **问题形式化**：
  - 对 head \(i\)、token \(t\)，原始通道集合为 \(C_{i,t}=\{c_1,\dots,c_D\}\)，选择子集 \(\hat C_{i,t}\)，保留 \(T\ll D\) 个通道；二值掩码 \(S_{i,t}\in\{0,1\}^D\)。
  - 目标是最小化剪枝前后注意力权重差异的 Frobenius 范数：
    \[
    \min_{S_{i,t}} \left\| q_{i,t}k_{i,t}^\top - (q_{i,t}S_{i,t})(k_{i,t}S_{i,t})^\top \right\|_F
    \]
  - 展开平方误差后包含单个被剪通道贡献项和通道间冗余项；论文假设不同通道近似不相关，忽略第二项，得到代理显著性分数：
    \[
    w_{i,t}^j=\|q_{i,t}^j\|_2\|k_{i,t}^j\|_2
    \]
  - 在固定保留通道数 \(T=\lfloor(1-\lambda)D\rfloor\) 下，最大化保留通道的显著性分数之和，等价于贪心选择 top-\(T\) 通道。
- **SPARK 流程**：
  1. **Prefill 阶段显著性测量与剪枝**：为降低计算成本，使用最后观察窗口内的平均 query 向量近似 query 交互；计算每个 token、每个通道的显著性分数 \(w^{j,t}\)，排序并保留 top-\(T\)，构造二值掩码 \(S_i\)，得到剪枝后的 key 矩阵 \(\hat K_i=K_i[S_i]\)。
  2. **统计量缓存**：缓存显著性分布统计量（均值 \(\mu_i\)、标准差 \(\sigma_i\)）或被剪通道均值 \(\mu_{i,\text{pruned}}\)，用于 decode 恢复。
  3. **Decode 阶段通道恢复**：通过恢复函数 \(F\) 从缓存分布采样分数 \(\tilde w_{i,t}^j\)，再反算 key 条目：
     \[
     \tilde k_{i,t}^j=\frac{\tilde w_{i,t}^j}{\|q_i^j\|_2}
     \]
     使内积 \(\langle q_i^j,\tilde k_{i,t}^j\rangle\approx \tilde w_{i,t}^j\)；最后按掩码组合缓存 key 与恢复 key，重建完整 key 矩阵并执行标准注意力。
  - 恢复分布可选：高斯分布 \(N(\mu_i,\sigma_i^2)\)、指数分布 \(Exp(1/\mu_i)\)、退化分布（仅用 \(\mu_{i,\text{pruned}}\)）。默认使用退化分布。
- **扩展与变体**：
  - 支持 value cache 通道剪枝：采用简单的范数启发式，初步验证 key+value 联合剪枝。
  - **SPARK-p**：动态阈值，保留累计重要性达到 99% 的通道，免手工比例。
  - **SPARK-g**：将通道按重要性分成 \(g\) 组，对低显著性组渐进激进剪枝，免固定比例。
- **兼容性**：可与 SnapKV、PyramidKV 等 token 驱逐方法结合；论文称与量化、其他 KV 压缩正交，但正文未充分展示量化联合实验。

## 3. 实验设计

- **数据集/场景**：
  - **LongBench**：覆盖单文档 QA、多文档 QA、摘要、少样本学习、合成任务、代码等 16 个子任务，如 NrtvQA、Qasper、HotpotQA、2WikiMQA、GovReport、QMSum、TREC、TriviaQA、SAMSum、PCount、PRe、Lcc、RB-P 等。
  - **RULER**：长上下文检索与推理基准，含 Niah1/2/3、MKey1/2/3、MValue、MQuery、VT、CWE、FWE、QA1、QA2 等任务；正文主表在 20% KV cache budget、16K 输入长度下评估。
- **模型**：
  - 正文主要展示 **LLaMA-3-8B-Instruct**（LongBench）和 **LLaMA3.1-8B-Instruct**（RULER）。
  - 论文称还在 **LLaMA-3/3.1-8/70B-Instruct、Qwen3-8B/32B** 上评估，更多结果在附录。
- **对比方法**：
  - 全量 KV（Vanilla）。
  - 驱逐/压缩基线：StreamingLLM、ExpectedAttention、TOVA、SnapKV、PyramidKV。
  - 通道剪枝对比：THINK（结构化 query-guided 剪枝），以及 THINK 与 SnapKV/PyramidKV 的组合。
  - 与 SPARK 组合：SnapKV+SPARK、PyramidKV+SPARK，比较 \(\lambda=0.5\) 和 \(\lambda=0.8\)。
- **评价指标**：各 LongBench/RULER 子任务分数及平均分；KV 预算（如 128、512 token）、剪枝比例 \(\lambda\)、输入长度、吞吐量、cache size–performance 权衡。
- **消融实验**：
  - 恢复分布：Norm./Exp./Degenerate，在 \(\lambda=0.5/0.8\)、KV 预算 128/512/1024/2048 下比较。
  - 自适应变体：SPARK-p、SPARK-g（\(g=4,5\)）。
  - 剪枝比例、输入长度、cache size 分析。
  - key+value 联合剪枝（附录 D）。

## 4. 资源与算力

- 论文**未明确说明**使用的 GPU 型号、数量、训练时长或推理硬件配置。
- 方法本身是**training-free**，不需要训练模型；实验主要是推理阶段评估。
- 文中报告了吞吐量和 OOM 现象（如 full-cache 在 64k 以上内存溢出），但未给出具体算力平台细节。
- 作者单位包含 AMD，代码已开源；但正文没有给出可复现实验所需的完整硬件/运行时资源信息。

## 5. 实验数量与充分性

- **实验规模**：
  - 正文表 1：LongBench 上 LLaMA-3-8B-Instruct，两个 KV 预算（128/512），多基线及 THINK/SPARK 组合，覆盖 16 个子任务。
  - 正文表 2：RULER 上 LLaMA3.1-8B-Instruct，20% KV budget、16K 输入，覆盖 13 个子任务。
  - 图 4：三组效率/性能分析（剪枝比例、输入长度吞吐、cache size–performance）。
  - 表 3：恢复分布消融，2 个剪枝比例 × 4 个 KV 预算 × 3 种分布。
  - 表 4：SPARK-p/SPARK-g 自适应变体消融。
  - 附录还包含更多预算、模型、输入长度及 key+value 联合剪枝结果。
- **充分性判断**：
  - 覆盖多个长上下文任务、多个基线、多个预算、多个剪枝比例和恢复策略，消融较完整；与 token 驱逐方法组合验证了正交性。
  - 主表正文模型以 8B LLaMA 为主，70B/Qwen 等更多结果在附录；正文未展示所有模型。
  - 未报告多次运行的方差/置信区间；恢复机制含采样，随机性影响未系统量化。
  - 比较总体公平：统一超参数、相同 KV 预算、与相同 eviction 基线组合；但需注意“相同 KV-size”与“相同总内存”不完全等价，统计量、掩码和恢复计算可能带来额外开销。

## 6. 主要结论与发现

- **非结构化通道稀疏有效**：通道显著性高度 token 相关；非结构化剪枝显著优于结构化剪枝。80% 剪枝下，非结构化与结构化性能差距可达 27.4 个百分点。
- **恢复机制关键**：保留维度结构并用统计恢复近似被剪通道，可显著缓解高剪枝率下的注意力失真；80% 剪枝时 SPARK 平均性能退化控制在约 5% 以内，而 THINK 出现灾难性下降（LongBench 平均下降约 65%，RULER 部分设置低于 3%）。
- **与驱逐方法兼容且互补**：SPARK 与 SnapKV/PyramidKV 结合后，在 \(\lambda=0.8\) 下仍保持约 95% 的基线精度，同时进一步减少 KV 存储；摘要称相对驱逐方法减少超过 30% KV 存储，\(\lambda=0.8\) 时总 KV 约减 40%（仅剪 key 通道）。
- **效率表现**：SPARK 在长输入下维持稳定吞吐，full-cache 在 64k 以上 OOM，而 SPARK 可扩展到 128k；恢复步骤带来的解码延迟开销较小。
- **恢复分布不敏感**：高斯、指数、退化分布性能接近；退化分布在长输入和激进剪枝下更稳定。
- **自适应变体可行**：SPARK-p 和 SPARK-g 可免手工比例并匹配固定比例基线；\(g=4\) 分组在平均剪枝率 0.44 时取得最佳性能之一。
- **可扩展到 value cache**：key+value 联合剪枝在中等设置下性能下降很小，极端设置下恢复机制仍将额外损失限制在约 5% 内。

## 7. 优点

- **视角新颖**：从通道维度做 query-aware、token-wise 非结构化稀疏，补充了以 token 驱逐/合并为主的主流路线。
- **训练-free、即插即用、模型无关**：无需重训练，易于与现有 KV 压缩、量化、token 驱逐方法组合。
- **恢复机制轻量且有效**：用缓存统计量近似被剪通道贡献，避免直接丢弃导致的结构破坏；额外内存和计算开销较小。
- **高压缩率鲁棒性突出**：80% key 通道剪枝下仍能保持接近基线的精度，明显优于结构化 THINK。
- **实验设计较系统**：覆盖 LongBench/RULER、多预算、多剪枝率、恢复分布、自适应变体、吞吐和 cache size 分析，并初步扩展到 value cache。
- **工程可用性**：提供开源代码，方法可直接嵌入现有推理框架思路。

## 8. 不足与局限

- **理论近似较强**：忽略通道间冗余项依赖“通道近似不相关”假设，实际模型中可能不总成立；显著性分数是代理指标，未必完全等价于注意力贡献。
- **恢复是统计采样近似**：可能引入噪声和随机性；论文未系统报告多次运行方差，极端压缩下仍有性能下降。
- **主要针对 key cache**：正文主实验以 key 通道剪枝为主，value cache 剪枝仅用简单范数启发式并放在附录，尚不充分。
- **非结构化稀疏的实际硬件加速需验证**：非结构化掩码/恢复可能不如结构化剪枝便于硬件 kernel 优化；论文主要报告存储和吞吐，未深入底层实现与端到端延迟分解。
- **评估覆盖有限**：正文主表主要展示 8B LLaMA 模型；更长上下文、更多模型家族、推理/代码/多模态等场景的正文证据有限，更多结果依赖附录。
- **超参数与实现复杂度**：固定剪枝比例 \(\lambda\)、观察窗口大小、恢复分布等需配置；SPARK-p/g 可缓解但未完全消除调参需求。缓存统计量、掩码和恢复步骤会带来额外实现与内存开销。
- **与量化联合未充分实证**：论文声称与量化正交兼容，但正文未展示系统的量化+SPARK 联合实验。
- **资源信息缺失**：未明确 GPU 型号、数量、推理硬件和能耗，影响复现与部署成本评估。
- **公平性细节**：相同 KV-size 比较下，SPARK 的总内存可能还包含统计量和掩码开销；与 eviction 方法的“总存储减少”需结合实现细节理解。

（完）
