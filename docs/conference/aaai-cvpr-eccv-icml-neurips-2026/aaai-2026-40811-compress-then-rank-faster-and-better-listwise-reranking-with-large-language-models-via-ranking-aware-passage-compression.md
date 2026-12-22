---
title: "Compress-then-Rank: Faster and Better Listwise Reranking with Large Language Models via Ranking-Aware Passage Compression"
title_zh: 先压缩后重排：基于排序感知段落压缩的高效大模型列表式重排
authors: "Zhewei Zhi, Yingyi Zhang, Yizhen Jing, Xianneng Li, Jianing Liu, Huajie Liu, Yongliang Ding"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40811/44772"
tags: ["query:token-accel"]
score: 6.0
evidence: 排序感知的段落压缩缩短长token序列以加速LLM列表式重排
tldr: 大模型列表式重排虽性能领先，但处理长token序列带来高昂计算与延迟，并受长上下文信息丢失问题影响。Compress-then-Rank先在段落级别构建可预先计算和缓存的紧凑多向量替代表示，再在这些压缩表示上进行列表式重排。该框架在降低输入长度与推理开销的同时缓解了性能退化，实验显示其速度更快且排序质量更好，说明面向任务的压缩可为高效LLM推理提供有效支撑。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 大模型列表式重排处理长token序列开销大且延迟高，长上下文还会导致性能退化。
method: 提出C2R框架，先把段落压缩为可预计算缓存的多向量替代表示，再在其上执行列表式重排。
result: 实验表明该框架在降低计算开销与延迟的同时取得了优于原始长文本输入的重排效果。
conclusion: 该工作说明面向任务的压缩表示能同时提升LLM重排的效率与准确度。
---

## Abstract
Listwise reranking with Large Language Models (LLMs) has emerged as the state-of-the-art approach, consistently establishing new performance benchmarks in passage reranking. However, their practical application faces two critical hurdles: the prohibitive computational overhead and high latency of processing long token sequences, and the performance degradation caused by phenomena like "lost in the middle" in long contexts. To address these challenges, we introduce Compress-then-Rank (C2R), an efficient framework that performs listwise reranking not on original passages, but on their compact multi-vector surrogates. These surrogates can be pre-computed and cached for all passages in the corpus. The effectiveness of C2R hinges on three key innovations. First, the compressor model is pre-trained on a combination of text restoration and continuation objectives, enabling high-fidelity compressed vector sequences that mitigate the semantic loss common in single-vector methods. Second, a novel input scheme prepends embeddings of each ordinal index (e.g., [1]:) to its corresponding compressed vector sequence, which both delineates passage boundaries and guides the reranker LLM  to generate a ranked list. Finally, the compressor and reranker are jointly optimized, making the compression explicitly ranking-aware for the ranking objective. Extensive experiments on major reranking benchmarks demonstrate that C2R provides substantial speedups while achieving competitive and even superior ranking performance compared to full-text reranking methods.

---

## 论文详细总结（自动生成）

## 1. 核心问题与研究动机

- **背景**：基于大语言模型（LLM）的列表式重排（listwise reranking）已成为段落重排的先进范式，能同时比较候选段落并生成全局排序，在 TREC DL、BEIR 等基准上表现领先。
- **核心问题**：现有列表式 LLM 重排存在两个关键瓶颈：
  1. **计算开销与延迟高**：需要把多个候选段落的全文拼接进提示词，输入 token 序列很长，推理成本高，难以用于时延敏感场景。
  2. **长上下文性能退化**：长输入容易触发“lost in the middle”现象，模型难以充分利用中间位置的信息，导致排序精度下降。
- **整体含义**：论文提出 **Compress-then-Rank（C2R）** 框架，主张“先压缩、后重排”：不直接对原始段落全文做列表式重排，而是先将其压缩为紧凑的多向量替代表示，再在这些表示上执行重排，从而同时降低输入长度并提升排序效果。

## 2. 方法论

### 2.1 核心思想

- C2R 是一个两阶段框架，主要由：
  - **段落压缩器 \(M_{\text{comp}}\)**：将每个段落压缩为短的多向量序列；
  - **列表式重排器 \(M_{\text{rank}}\)**：基于压缩向量序列生成候选段落的排序。
- 压缩后的向量序列可对语料库中的所有段落**预先计算并缓存**，从而避免在每次重排时重复处理长文本。
- 与单向量压缩不同，C2R 保留多个压缩向量，以缓解单向量表示造成的语义瓶颈。

### 2.2 压缩器预训练

- 压缩器为 decoder-only Transformer，参数为 \(\theta_{\text{comp}}\)。对段落 \(p_i\)，输出长度为 \(l_c\) 的压缩向量序列：
  \[
  C_i = C(p_i;\theta_{\text{comp}}) \in \mathbb{R}^{l_c \times h}
  \]
- 输入构造为：特殊 `[enc]` token + 段落文本 + \(l_c\) 个特殊 `[comp]` token；取 `[comp]` 位置最终隐藏状态作为压缩向量。
- 预训练时冻结重排器 LLM 作为解码器，采用双目标：
  - **文本恢复**：从压缩向量序列重建原始段落 token，损失为负对数似然：
    \[
    L_{\text{restore}}(\theta_{\text{comp}})=-\sum_j \log P(t_j|C_i,t_{<j};M_{\text{rank}})
    \]
  - **文本续写**：从压缩向量序列生成后续文本片段，促使压缩表示编码上下文轨迹：
    \[
    L_{\text{cont}}(\theta_{\text{comp}})=-\sum_j \log P(t'_j|C_i,t'_{<j};M_{\text{rank}})
    \]
- 两个任务随机交替进行多任务学习，使压缩向量在冻结 LLM 的潜空间中同时保留细节内容和上下文信息。

### 2.3 混合输入构造

- 对窗口内第 \(j\) 个段落 \(p_{i_j}\)，构造混合表示：
  \[
  S_j = E([i_j]:) \parallel C(p_{i_j};\theta_{\text{comp}})
  \]
  即将文本索引标记（如 `[1]:`）的嵌入拼接到对应压缩向量序列之前。
- 重排器输入为：
  \[
  X_{\text{input}} = E(I) \parallel E(q) \parallel \bigparallel_{j=1}^{w} S_j \parallel E([\text{rank}])
  \]
  其中 \(I\) 为指令，\(q\) 为查询，最后加入特殊 `[rank]` token 提示模型生成排序结果。
- 该设计既明确划分段落边界，又为 LLM 提供结构线索，引导其输出如 `[3] > [1] > [2]` 的排序列表。

### 2.4 联合监督微调

- 压缩器与重排器在标注数据上端到端联合优化，最小化预测排序 token 序列与目标排列 \(Y^*\) 的交叉熵：
  \[
  L_{\text{SFT}}(\theta_{\text{comp}},\theta_{\text{rank}})
  =-\sum_{k=1}^{|Y^*|}\log P(Y_k^*|X_{\text{input}},Y_{<k}^*;\theta_{\text{rank}})
  \]
- 采用两阶段 SFT：
  1. **粗粒度对齐**：使用大规模、较低质量数据，让压缩器学会生成排序感知表示，并让重排器学会输入输出格式。
  2. **细粒度精修**：使用较小规模、高质量数据，提升排序精度和细粒度相关性判断能力。
- 该联合优化使压缩过程从“通用文本压缩”变为“面向排序目标的压缩”。

## 3. 实验设计

### 3.1 数据集与评测场景

- **压缩器预训练语料**：约 1000 万篇 Wikipedia 段落。
- **SFT 数据**：约 242,397 个实例，来自 MS MARCO：
  - 粗粒度阶段：232,419 个样本，来自 PE-Rank，排序结果由 MiniLM 重排器生成；
  - 细粒度阶段：9,978 个高质量样本，来自 RankZephyr，使用 RankGPT-4 生成排序结果，且候选数固定为 20。
- **评测基准**：
  - 域内：TREC DL 2019、TREC DL 2020；
  - 域外：8 个 BEIR 数据集，包括 Covid、NFCorpus、Touché、DBPedia、SciFact、Signal-1M、News、Robust04。
- **主要指标**：nDCG@10。
- **评测设置**：对 BM25 检索的 top-100 候选进行重排；采用滑动窗口，窗口大小 20、步长 10。

### 3.2 对比方法

- **第一阶段检索器/嵌入模型**：BM25、Jina-Embeddings。
- **交叉编码器**：monoBERT、monoT5。
- **零样本 LLM 重排器**：RankGPT3.5、RankGPT4、TourRank10。
- **全文微调 LLM 重排器**：ListT5-base、ListT5-3B、RankVicuna、RankZephyr、RankMistral。
- **压缩 token 微调 LLM 重排器**：PE-Rank，将每个段落编码为单个嵌入。
- **效率对比**：RankMistral 的不同输入形式（全文 passage、summary、title）、PE-Rank 与 C2R。

## 4. 资源与算力

- 论文明确提到：
  - 使用 **Mistral-7B-Instruct-v0.2** 同时作为重排器和压缩器，二者共享底层模型权重；
  - 使用 **LoRA** 进行参数高效微调；
  - 使用 **FlashAttention** 和 **DeepSpeed ZeRO-2** 加速训练并降低显存占用；
  - 压缩器预训练 1 个 epoch，学习率 \(1\times10^{-4}\)；SFT 1 个 epoch，学习率 \(5\times10^{-5}\)；
  - 压缩向量长度 \(l_c=8\)，向量存储在 Elasticsearch 中；超过 500 token 的段落截断至前 500 token。
- **未明确说明**：GPU 型号、GPU 数量、具体训练时长、显存占用、预训练总计算量等均未在正文中给出。因此无法从论文内容准确判断实际算力规模。

## 5. 实验数量与充分性

- 论文包含的主要实验组大致包括：
  1. **BEIR 主实验**：8 个数据集，多种基线对比；
  2. **TREC DL 主实验**：DL19、DL20 两个数据集；
  3. **效率分析**：TREC DL19 与 Covid 两个场景，比较不同输入形式与 PE-Rank；
  4. **训练阶段消融**：完整模型、去预训练、去 SFT Stage 1、去 SFT Stage 2、去 SFT；
  5. **压缩长度消融**：长度 32 与 8，在 DL19、DL20、Covid、News 上比较；
  6. **初始段落顺序鲁棒性**：原始、随机、逆序三种顺序，与 RankZephyr 对比；
  7. **段落长度变化分析**：8 个 BEIR 数据集的平均长度、中位长度、最大长度与相对提升；
  8. 附录中还提到使用不同检索器（BGE、Jina、BM25）的鲁棒性实验，但正文未展开。
- **充分性评价**：
  - 覆盖了域内/域外、效率、消融、位置偏差、长度变化等多个维度，整体较丰富。
  - 但效率分析仅覆盖两个数据集，且主要统计输入 token 数和生成 token 数，未系统报告端到端延迟、吞吐量、显存和预计算缓存成本。
  - 主实验中的统计显著性仅在 BEIR 表中以星号标注，TREC DL 表未给出显著性检验。
  - 不同基线的训练数据、模型规模和微调策略并不完全一致，例如零样本模型与经过蒸馏数据微调的 C2R 并非严格同条件比较，公平性需谨慎解读。
  - 未见多次随机种子运行的方差报告或人工相关性评估。

## 6. 主要结论与发现

- **效果优于全文重排基线**：
  - TREC DL19 上 C2R 达到 **0.7905**，DL20 达到 **0.7791**，均高于 RankGPT4、RankZephyr、ListT5-3B、PE-Rank 等基线。
  - BEIR 上平均 nDCG@10 为 **0.5452**，为表中最佳；在 8 个数据集中有 4 个排名第一。
- **显著降低输入长度**：
  - 在 TREC DL19 上，C2R 处理 token 数约为 **800**，相比全文 RankMistral 的 **9635.1** 减少约 **91%**；
  - 在长文本 Covid 数据集上，从 **40038.5** 降至 **800**，减少约 **98%**；
  - 同时排序性能不降反升。
- **排序感知压缩有效**：
  - 联合优化使压缩器能够过滤噪声、保留相关性信号，压缩后的短向量序列反而比全文输入更利于排序。
- **训练阶段缺一不可**：
  - 去掉 SFT 后模型无法生成有效输出；
  - 去掉预训练会明显掉点；
  - 去掉粗粒度 Stage 1 或细粒度 Stage 2 均导致显著性能下降。
- **更短压缩长度反而更好**：
  - 压缩长度从 32 降至 8，DL19 从 0.7382 提升至 0.7905，说明排序任务中高度压缩即可保留关键相关性信号，全文存在大量冗余。
- **对初始顺序较鲁棒**：
  - 在原始、随机、逆序输入下，C2R 性能波动较小，且仍明显优于 RankZephyr。
- **对段落长度变化较鲁棒**：
  - 在长文本数据集 Robust04、News 上相对 RankMistral 提升约 **50.9%**、**51.6%**，有助于缓解“lost in the middle”；
  - 在短文本数据集 Signal-1M、DBPedia 上也有约 **41.9%**、**40.1%** 的提升。

## 7. 优点

- **方法设计有针对性**：直接针对列表式重排的长输入和高延迟问题，提出可预计算、可缓存的段落压缩表示。
- **多向量压缩优于单向量压缩**：保留多个压缩向量，缓解单向量语义瓶颈，兼顾压缩率与信息保真度。
- **混合输入方案巧妙**：将索引标记嵌入与压缩向量拼接，既划分段落边界，又引导 LLM 生成排序列表。
- **端到端排序感知优化**：压缩器与重排器联合微调，使压缩目标与最终排序目标对齐，而非通用文本压缩。
- **训练课程设计合理**：预训练 + 粗粒度对齐 + 细粒度精修的阶段式训练，消融显示各阶段均有贡献。
- **效率与效果兼得**：在显著缩短输入 token 的同时取得优于全文重排的效果，具有较强的实际部署潜力。
- **鲁棒性分析较全面**：覆盖初始顺序偏差、段落长度变化、不同检索器等内容。

## 8. 不足与局限

- **算力与训练成本报告不足**：未给出 GPU 型号、数量、训练时长、显存和总计算开销，难以复现和评估实际训练成本。
- **效率评估不够全面**：主要报告输入 token 数和生成 token 数，缺少端到端延迟、吞吐量、显存占用、缓存构建与存储成本等系统级指标。
- **压缩长度探索有限**：主要比较 8 与 32，未系统分析更短或更长压缩长度、不同压缩器规模和不同隐藏维度的影响。
- **截断策略可能损失信息**：超过 500 token 的段落被截断至前 500 token，对超长文档可能丢失后部相关信息。
- **部署依赖额外基础设施**：压缩向量需要预计算并存储在 Elasticsearch 等系统中，实际部署存在存储、索引和缓存管理成本。
- **模型泛化性有限**：实验主要基于 Mistral-7B-Instruct-v0.2 和 LoRA，共享压缩器与重排器权重；对其他 LLM、更大模型、不同语言和跨领域场景的泛化能力尚未充分验证。
- **训练数据存在蒸馏偏差**：SFT 数据来自 PE-Rank 和 RankZephyr/RankGPT-4 生成结果，可能继承教师模型的偏差，且与零样本基线并非完全同条件比较。
- **评测覆盖仍有限**：BEIR 仅选取 8 个数据集，主要面向英文检索；缺少多语言、对话检索、RAG 端到端任务等场景。
- **统计与公平性细节不足**：TREC DL 未报告显著性检验，缺少多次运行方差和人工评估；部分基线为未微调零样本模型，与经过大规模蒸馏数据训练的 C2R 比较时需注意公平性。

（完）
