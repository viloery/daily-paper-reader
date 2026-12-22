---
title: "Sparse-dLLM: Accelerating Diffusion LLMs with Dynamic Cache Eviction"
title_zh: Sparse-dLLM：通过动态缓存驱逐加速扩散大语言模型
authors: "Yuerong Song, Xiaoran Liu, Ruixiao Li, Zhigeng Liu, Zengfeng Huang, Qipeng Guo, Ziwei He, Xipeng Qiu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40586/44547"
tags: ["query:token-accel"]
score: 9.0
evidence: 面向扩散大语言模型的动态缓存驱逐与稀疏注意力加速
tldr: 扩散大语言模型虽支持并行解码，但推理时注意力计算呈二次复杂度且全层缓存占用巨大内存，限制了长上下文应用。本文发现dLLM注意力存在跨层持久稀疏性，关键token在多步解码中始终显著，据此提出免训练的Sparse-dLLM框架，将动态缓存驱逐与延迟双向稀疏缓存相结合，只保留高相关token参与计算。实验表明该方法在保持生成质量的同时显著降低内存与计算开销，使长上下文扩散解码更具实用性。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 扩散大语言模型推理存在二次复杂度与全层缓存内存开销，长上下文应用受限。
method: 利用注意力跨层稀疏性，提出免训练的延迟双向稀疏缓存与动态缓存驱逐机制。
result: 在保持生成质量的同时显著降低缓存内存占用与解码计算量。
conclusion: 为扩散大语言模型提供可扩展的免训练稀疏推理加速方案。
---

## Abstract
Diffusion Large Language Models (dLLMs) enable breakthroughs in reasoning and parallel decoding but suffer from prohibitive quadratic computational complexity and memory overhead during inference. Current caching techniques accelerate decoding by storing full-layer states, yet impose substantial memory usage that limit long-context applications. Our analysis of attention patterns in dLLMs reveals persistent cross-layer sparsity, with pivotal tokens remaining salient across decoding steps and low-relevance tokens staying unimportant, motivating selective cache eviction. We propose Sparse-dLLM, the first training-free framework integrating dynamic cache eviction with sparse attention via delayed bidirectional sparse caching. By leveraging the stability of token saliency over steps, it retains critical tokens and dynamically evicts unimportant prefix/suffix entries using an attention-guided strategy. Extensive experiments on LLaDA and Dream series demonstrate Sparse-dLLM achieves up to 10 times higher throughput than vanilla dLLMs, with comparable performance and similar peak memory costs, outperforming previous methods in efficiency and effectiveness.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：扩散大语言模型（dLLM）通过迭代去掩码和并行解码生成文本，在推理、并行解码等方面具有潜力，但推理时需对完整序列反复计算 QKV/注意力，计算复杂度为 \(O(L^2)\)，显著高于自回归 LLM 的 \(O(L)\)。
- **核心瓶颈**：现有 dLLM 缓存方法通过复用相邻解码步近似不变的 KV 状态来加速，但通常存储全层、全序列 KV，带来较大内存开销，限制长上下文部署。
- **关键观察**：论文分析 LLaDA 注意力图发现 dLLM 注意力具有：
  - **跨层稀疏性**：局部注意力与“垂直注意力”模式稳定存在，多数位置权重很低；
  - **跨步稳定性**：关键 token 在多个解码步中持续显著，低相关 token 持续不重要；
  - 与自回归模型不同，dLLM 双向注意力未表现出对初始 token 的异常聚焦。
- **整体含义**：基于上述稀疏性和时间稳定性，论文提出 **Sparse-dLLM**，首个面向 dLLM 的免训练框架，将动态缓存驱逐与稀疏注意力结合，在保持生成质量的同时提升吞吐、控制峰值内存，增强长上下文实用性。

## 2. 方法论

- **核心思想**：只保留当前解码块之外的高重要性 KV 条目，动态驱逐前缀和后缀中的低重要性 token；利用 token 显著性跨步稳定的性质，以注意力分数指导稀疏化。
- **动态双向缓存驱逐**：
  - 设块长为 \(b\)，prompt 长度为 \(p\)，当前块首 token 偏移为 \(o\in[p,L)\)。当前块之外的候选 KV 为前缀与后缀拼接：
    - \(K_f=\mathrm{Concat}[K_{:o},K_{o+b:}]\)
    - \(V_f=\mathrm{Concat}[V_{:o},V_{o+b:}]\)
  - 用当前块 query \(Q_b\) 计算与候选 key 的注意力分数：
    - \(A=Q_bK_f^T/\sqrt{d_k}\)
  - 借鉴 SnapKV，对 \(A\) 做 max pooling 聚合局部信息，避免稀疏化后局部细节缺失。
  - 设保留比例 \(r\in[0,1]\)，池化核大小 \(s\)，保留数量 \(k=(L-b)\times r\)，通过 top-k 选出重要 token 索引：
    - \(\mathrm{Indices}=\mathrm{top\text{-}k}(\mathrm{MaxPool}(A))\)
  - 最终缓存为 \(K_c=K_f[\mathrm{Indices}]\)，\(V_c=V_f[\mathrm{Indices}]\)。
  - 与仅稀疏化前缀的自回归方法不同，Sparse-dLLM 同时稀疏化当前块前后的 prefix/suffix 条目。
- **延迟缓存更新**：
  - 观察相邻步 KV 状态 L2 变化发现，块内第 0 步到第 1 步变化较大，缓存状态尚未稳定。
  - 因此将每个块的缓存更新延迟一步，以缓解早期不稳定；跨块时清空并全量刷新缓存。
- **流程概括**：块内早期缓存当前块外 KV → 延迟一步更新 → 用注意力指导的 top-k 动态保留关键 prefix/suffix 条目 → 块切换时刷新。方法免训练、可插拔。
- **默认超参**：块长 32，保留比例 \(r=0.5\)，池化核大小 \(s=3\)，随机种子 2025。

## 3. 实验设计

- **模型**：LLaDA-8B-Instruct、LLaDA-1.5、Dream-v0-7B-Base、Dream-v0-7B-Instruct。
- **Benchmark/数据集**：
  - 通用、科学、数学、代码任务：MMLU（5-shot）、ARC-c（0-shot）、PIQA（0-shot）、GPQA（5-shot）、GSM8K（4-shot）、MATH（4-shot）、HumanEval（0-shot）。
  - 长上下文：LongBench；并考察不同上下文长度下的吞吐和峰值内存。
  - 使用 OpenCompass 评测。
- **对比方法**：vanilla dLLM、dLLM-Cache、dKV-Cache、Fast-dLLM、Sparse-dLLM。
- **指标**：准确率、吞吐（TPS）、峰值内存（GB），以及相对 baseline 的加速/内存倍率。
- **实验设置**：保持官方去掩码策略；性能为 3 次独立试验平均；效率为 10 个随机采样实例平均，且各方法使用相同实例。

## 4. 资源与算力

- 文中说明所有实验在 **NVIDIA 4090（48GB）GPU** 上运行。
- **未明确说明 GPU 数量、总 GPU 时长、batch size、总推理步数或具体训练/推理耗时**。
- 方法为 **training-free**，不涉及模型训练，因此无训练时长；但论文未给出完整推理实验的算力消耗统计。
- 实现基于原生 dLLM 代码库，未使用 vLLM，因为 vLLM 主要面向自回归模型，需较大适配。

## 5. 实验数量与充分性

- **实验规模**：
  - 主表覆盖 4 个模型 × 7 个数据集 × 5 种方法，约 140 个“模型-数据集-方法”配置，每组报告准确率、TPS、峰值内存。
  - LongBench：4 个模型 × 5 种方法，共 20 组。
  - 长上下文效率：LLaDA 与 Dream 两个模型，比较不同上下文长度下的吞吐和峰值内存，并观察 OOM。
  - 消融实验：
    - 延迟步数 0–5，共 6 组；
    - 稀疏策略（Sparse-dLLM vs. prefix-sparse）在 2 个模型、3 个数据集上比较；
    - 保留比例 \(r\) 与池化核大小 \(s\) 的参数扫描，覆盖 LLaDA 和 Dream。
- **充分性评价**：
  - 覆盖面较广：包含多个模型家族、通用/科学/数学/代码任务、长上下文、效率与内存、关键超参消融。
  - 对比基线较完整，包含主流 dLLM 缓存加速方法；固定随机种子并统一随机实例，基本公平。
  - **不足**：未报告标准差/置信区间或显著性检验；未系统比较不同 block length、batch size、硬件平台；对基线方法的超参是否统一调优说明不足；长上下文实验主要展示至约 4k，更长序列覆盖有限。

## 6. 主要结论与发现

- Sparse-dLLM 在四个模型上均取得最高吞吐：主表平均约 **3.4×–3.6×** 加速，单任务最高约 **5.8×**（LLaDA-8B-Instruct/GSM8K）和 **5.2×**（Dream/GPQA）。
- 在 4k 长上下文场景下，吞吐最高可达 vanilla dLLM 的 **约 10×**，且峰值内存增长近乎平坦；Fast-dLLM 等基线在更长序列下出现 OOM。
- 峰值内存与 vanilla 基本相当：LLaDA 上差异小于约 0.5GB；Dream 上因块式解码仅使用当前块 logits，Sparse-dLLM 内存甚至约为基线的 **0.9×**。
- 性能总体保持或略优：LLaDA 上平均准确率与基线接近或略升；LongBench 上 LLaDA-8B-Instruct 为 34.46% vs. 34.55%，基本保持。
- **例外**：Dream 系列在 HumanEval 上出现明显下降（如 Dream-v0-7B-Instruct 57.93→50.00），作者归因于通用驱逐策略可能移除变量类型、数值字面量等语法关键 token，损害代码生成。
- 消融表明：双向稀疏优于仅前缀稀疏；1-step 延迟是吞吐与准确率的较优折中；\(r=0.5\)、\(s=3\) 是较好的参数选择。

## 7. 优点

- **问题定位清晰**：从 dLLM 注意力稀疏性和跨步稳定性出发，动机与算法设计衔接紧密。
- **首个免训练动态双向缓存驱逐框架**：同时处理 prefix 和 suffix，突破自回归 KV 驱逐只关注前缀的思路。
- **方法简洁可插拔**：基于注意力分数、max pooling 和 top-k，易于接入现有 dLLM 推理流程；延迟一步更新针对实际不稳定性。
- **效率与内存兼顾**：相比现有缓存方法，吞吐提升明显且不显著增加峰值内存，长上下文优势突出。
- **实验较全面**：多模型、多任务、长上下文、消融和参数敏感性均有覆盖，并报告性能、吞吐、内存三类指标。
- **发现具有启发性**：dLLM 注意力无初始 token 异常聚焦、关键 token 跨步稳定等观察对后续 dLLM 推理优化有参考价值。

## 8. 不足与局限

- **代码任务退化**：Dream 模型 HumanEval 明显下降，说明通用 token 驱逐可能误删语法/语义关键 token；缺少针对代码、数学符号等任务的自适应保护机制。
- **超参固定**：默认 \(r=0.5\)、\(s=3\)、块长 32，未验证按层、按任务或按解码阶段自适应调整；不同模型/上下文长度下最优值可能变化。
- **假设依赖**：方法依赖“低显著 token 持续不重要”的跨步稳定性；在分布外任务、不同解码策略或更长上下文中可能不成立。
- **实验覆盖限制**：主要针对文本 dLLM（LLaDA、Dream），未涉及多模态 dLLM；长上下文主要展示到约 4k，更长序列和真实服务场景验证不足。
- **统计与公平性细节不足**：未报告多次试验方差、显著性检验；未明确 baseline 是否经过同等超参搜索；batch size、硬件数量和总耗时未说明。
- **工程集成有限**：未与 vLLM 等高性能推理框架结合，实际部署中的端到端收益仍需验证；top-k/max pooling 本身也有额外开销，论文未单独量化。
- **潜在偏差风险**：对比方法实现细节和默认配置可能影响加速比；效率结果依赖特定 GPU 与原生代码路径，跨硬件泛化性未知。

（完）
