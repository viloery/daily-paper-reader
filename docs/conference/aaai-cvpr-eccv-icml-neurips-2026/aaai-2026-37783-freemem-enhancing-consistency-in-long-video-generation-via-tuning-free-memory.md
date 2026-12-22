---
title: "FreeMem: Enhancing Consistency in Long Video Generation via Tuning-Free Memory"
title_zh: FreeMem：通过免调优记忆增强长视频生成的一致性
authors: "Jibin Peng, Di Lin, Zhecheng Xu, Haoran Lu, Ruonan Liu, Wuyuan Xie, Miaohui Wang, Lingyu Liang, Yi Wang, Qing Guo"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37783/41745"
tags: ["query:token-accel"]
score: 6.0
evidence: 免调优的分层记忆机制提升长视频生成一致性
tldr: 文本到视频生成在长视频场景下难以保持一致性，偏差会随帧数增长而累积。本文将一致性问题归因于随机噪声缺乏相关性、去噪网络块间语义特征token差异累积以及注意力难以建模远距离帧关系三个层面，并提出免调优框架FreeMem，通过分层记忆更新与注入稳定噪声与特征。实验表明该方法在不额外训练的情况下提升长视频的一致性，为长时程视频生成提供了免调优的记忆机制。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 长视频生成中噪声、语义特征token与注意力的偏差随帧数累积，一致性难以保持。
method: 提出免调优的分层记忆更新与注入框架，含噪声记忆与语义特征记忆。
result: 无需调优即可缓解长视频生成的累积偏差并提升帧间一致性。
conclusion: 为免调优长视频生成提供了一种分层记忆式的偏差抑制思路。
---

## Abstract
Text-to-Video (T2V) generation has advanced greatly, yet maintaining consistency remains challenging, especially for tuning-free long video generation. 
We attribute the consistency problem to cumulative deviations for long video generation at three levels: 
the random noise lacking correlation results initial deviation between frames; 
discrepancy in semantic feature tokens between denoising network blocks gradually accumulates as the frame count grows, leading to greater deviations;
attention mechanisms struggle to capture global relationships across distant frames in long videos. 
To address these, we propose FreeMem, a tuning-free framework leveraging hierarchical memory update and injection: 
the noise memory stabilizes consistency by manipulating low and high frequency components in the initial noise space; 
the token memory combats inconsistency through adaptive fusion of historical and current semantic feature tokens between denoising network blocks; 
and the attention memory establishes persistent cache to model long-range relationships within self attention layers. 
Evaluated on VBench, FreeMem improves subject and background consistency matrics across various methods, offering a practical solution for low-cost, high-consistency long video generation.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：文本到视频（T2V）扩散模型发展迅速，但长视频生成中的**帧间一致性**仍是关键瓶颈，尤其是免调优（tuning-free）自回归式长视频生成。
- **核心问题**：论文将长视频一致性退化归因于**累积偏差**，并具体拆解为三个层次：
  1. **噪声层**：每帧独立采样高斯噪声，帧间初始噪声缺乏相关性，产生初始偏差。
  2. **语义特征层**：去噪网络不同 block 之间，同一语义 token 的跨帧表示存在差异，随帧数增加逐渐累积。
  3. **注意力层**：自注意力通常只关注有限窗口，难以建模远距离帧之间的全局关系，导致远帧关系弱、偏差大。
- **整体含义**：长视频生成需要低成本、可即插即用的免调优方案。FreeMem 通过**分层记忆的更新与注入**，在噪声、token、注意力三个层级抑制累积偏差，从而提升主体一致性、背景一致性和视频质量。

## 2. 方法论：核心思想与关键技术

- **核心思想**：构建统一的分层记忆 \(M=\{M_{noise}, M_{token}, M_{attn}\}\)，分别保存历史噪声、语义 token 和注意力 key-value 缓存；在后续帧生成过程中注入并更新这些记忆，以减少跨帧累积偏差。
- **整体流程**：
  - 输入文本 prompt 和初始噪声；
  - 在去噪过程中，噪声记忆生成时间相关的初始噪声；
  - Token Memory Block 位于相邻去噪网络 block 之间，融合并更新语义 token；
  - Memory Self Attention 在自注意力层中引入持久 key-value 缓存，建模长程关系。

### 2.1 噪声记忆（Noise Memory）

- **目标**：提高初始噪声的帧间相关性，同时保留随机变化。
- **Rearrange 操作**：将噪声序列分块，在每个块内随机打乱并追加到序列末尾，实现长度扩展并保持随机性。
- **Noise Memory Process 流程**：
  1. 从噪声记忆 \(M_{noise}\) 中随机选取 \(p\) 帧噪声；
  2. 通过 Rearrange 扩展为 \(f\) 帧；
  3. 用 3D FFT 分离低/高频：保留记忆噪声的**低频部分**，融合随机原始噪声的**高频部分**；
  4. 再将混合噪声 Rearrange 扩展到目标帧数 \(s\)，作为长视频生成的初始噪声。
- **作用**：共享低频时空结构以稳定一致性，同时用高频随机性保留多样性。

### 2.2 Token 记忆（Token Memory）

- **目标**：减少去噪网络 block 间的语义 token 差异，融合历史语义特征。
- **Fusion 操作**：
  - 计算两组 token 的余弦相似度矩阵；
  - 选取相似度最高的 Top-K token 对；
  - 对匹配 token 取平均并回写，实现历史与当前语义特征的自适应融合。
- **Token Memory Block（TMB）**：
  - **Token merge**：采用 ToMe 的二分软匹配思想，将相邻帧中冗余相似 token 合并，降低冗余和计算量；
  - **Token user**：将当前 block 的 token 合并后，与 token memory 融合，再 unmerge 回原位置和尺寸，得到修正后的 token 输入下一 block；
  - **Token updater**：将当前局部 token 融合进 token memory，更新全局跨帧语义 token 仓库。
- **作用**：在中间特征空间抑制跨帧语义漂移，并保持历史语义信息。

### 2.3 注意力记忆（Attention Memory）

- **目标**：在自注意力层建立持久缓存，显式建模远距离帧关系。
- **Memory Self Attention**：
  - 将当前注意力张量转换为 query \(q_n\)、key \(k_n\)、value \(v_n\)；
  - 注意力记忆保存历史 key-value 对 \(cache(k_m, v_m)\)；
  - **Attention updater**：根据 \(k_m\) 与 \(k_n\) 的余弦相似度，以一定比例 \(\beta\) 用当前 key-value 替换最相似的历史缓存；
  - **Attention user**：将当前 \(k_n,v_n\) 与记忆 \(k_m,v_m\) 拼接后计算注意力，得到修正后的注意力张量。
- **作用**：让当前帧生成参考历史帧特征，提供长程校正，减少远帧关系弱导致的偏差。

## 3. 实验设计

- **Benchmark**：VBench。
- **Prompt 设置**：使用 **50 个 prompt**，覆盖多样实体和场景。
- **评价指标**：
  - 时间一致性：subject consistency（sub，DINO 特征相似度）、background consistency（back，CLIP 特征相似度）；
  - 扩展主体一致性：sub first（当前帧与第一帧相似度）、sub pre（当前帧与前一帧相似度）；
  - 视频质量：aesthetic quality、imaging quality、temporal flickering、motion smoothness；
  - 动态与一致性平衡：MAWE（Motion-Aware Warp Error）。
- **对比 backbone**：
  - FreeNoise、FreeLong、FIFO-Diffusion、StreamingT2V；
  - 基础模型包括 VideoCrafter2 和 StreamingT2V。
- **主要实验组**：
  1. **多 backbone 长视频对比**：64 帧，比较各 backbone 加 FreeMem 前后的时间一致性、视频质量和推理效率。
  2. **不同视频长度对比**：StreamingT2V 在 32、64、128、256 帧下，比较 Base、Enhance 以及加入 FreeMem 的效果。
  3. **短视频基线对比**：基于 AnimateDiff 和三种微调模型（RealisticVision、MajicmixRealistic、ToonYou），16 帧，与 FreeInit、UniCtrl 对比。
  4. **模块消融**：在 FreeNoise 64 帧上分别验证 Noise、Token、Attention 记忆的贡献。
  5. **各记忆模块替代方案分析**：比较 FreeInit、Rearrange1、Rearrange2、Token Merge/Use/Replace、Attn1/Attn2 等。
  6. **定性对比**：展示 FreeMem 与其他方法在长视频中的外观一致性差异。

## 4. 资源与算力

- **训练算力**：FreeMem 是**免调优框架**，不需要额外训练，因此论文未报告训练 GPU 型号、数量或训练时长。
- **推理开销**：论文报告了推理显存和耗时，但未明确具体 GPU 型号。
  - FreeNoise：28.2 GB / 350 s → 30.0 GB / 500 s；
  - FreeLong：28.0 GB / 370 s → 32.0 GB / 520 s；
  - FIFO-Diffusion：9.9 GB / 770 s → 14.5 GB / 1180 s；
  - StreamingT2V：19.4 GB / 820 s → 21.8 GB / 840 s。
- **作者结论**：额外显存约 2.4–4.6 GB，属于较轻度开销；时间增加“低于 50%”。但表中 FIFO-Diffusion 从 770 s 到 1180 s，约增加 53%，与“低于 50%”的表述略有出入。

## 5. 实验数量与充分性

- **实验规模**：约包含 5 组主要定量实验和 1 组定性展示：
  - 4 个长视频 backbone 的 64 帧对比；
  - 4 种长度、2 种生成模式的长视频对比；
  - 3 个 AnimateDiff 微调模型上的短视频对比；
  - 3 个记忆模块的逐步消融；
  - 噪声、token、注意力各自的替代方案分析；
  - 多组定性对比。
- **充分性**：
  - 优点：覆盖多个 backbone、多个视频长度、短/长视频场景、模块消融和替代设计，实验维度较完整。
  - 局限：主要依赖 VBench 自动指标和 50 个 prompt；未报告多次随机种子、误差棒或显著性检验；缺少人工主观评测；对不同基础模型和更多 prompt 分布的覆盖仍有限。
- **公平性**：
  - 主要对比在同一 backbone 上加入 FreeMem 前后，设置较清晰；
  - 短视频实验对 FreeMem 做了适配，但与 FreeInit、UniCtrl 的机制不同，比较仍有一定间接性；
  - 部分指标并非 FreeMem 全面最优，例如短视频 MAWE 在部分模型上 FreeInit 更低，说明动态性存在权衡。

## 6. 主要结论与发现

- FreeMem 在多个长视频生成 backbone 上均能提升主体一致性和背景一致性，且对**更长视频**的收益更明显。
- 在 FreeNoise 上，FreeMem 使 sub first 提升超过 10、sub pre 提升超过 2.5，显著缓解累积偏差。
- 在 StreamingT2V 上，随着长度增加到 128/256 帧，FreeMem 仍能稳定提升一致性指标。
- 三个记忆模块具有互补性：噪声记忆、token 记忆和注意力记忆分别在不同层级降低偏差，组合后效果最佳。
- 除一致性外，FreeMem 还改善了美学质量、成像质量、时序闪烁和运动平滑度等视频质量指标。
- 在短视频 AnimateDiff 实验中，FreeMem 整体优于 FreeInit 和 UniCtrl，但在动态误差指标上并非始终最佳。

## 7. 优点与亮点

- **问题拆解清晰**：将长视频一致性退化明确对应到噪声、token、注意力三个层级，方法设计与问题归因高度对应。
- **免调优、即插即用**：不需要额外训练，可集成到 FreeNoise、FreeLong、FIFO-Diffusion、StreamingT2V 等多种长视频生成框架。
- **分层记忆机制完整**：同时处理初始噪声相关性、中间语义 token 漂移和注意力长程建模，而非只改进单一层面。
- **实验覆盖较广**：包含多 backbone、多长度、短/长视频、消融和替代方案分析。
- **效率相对可控**：额外显存开销约 2.4–4.6 GB，推理时间增加有限，具备实际部署潜力。
- **定性结果直观**：展示了背景突变、主体外观变化、纹理不一致等累积偏差的缓解效果。

## 8. 不足与局限

- **评测覆盖有限**：主要基于 VBench 的 50 个 prompt 和自动指标，缺少大规模人工评测、跨数据集验证和统计显著性分析。
- **多样性与一致性权衡**：噪声记忆共享固定低频信息，可能限制生成多样性；历史记忆注入也可能带来错误累积或身份漂移风险。
- **推理成本增加**：虽然无需训练，但显存和推理时间均有上升；在更长、更高分辨率视频上的扩展成本未充分评估。
- **动态性并非全面提升**：MAWE 等动态指标在部分设置下不如 FreeInit，说明一致性与运动动态之间仍存在权衡。
- **短视频适配性**：FreeMem 原本面向长视频，短视频实验需要额外适配，与基线方法的可比性存在一定限制。
- **实现细节与硬件信息不足**：未报告具体 GPU 型号、批量设置和更多实现细节；效率结论中的“低于 50%”与部分表中数据不完全一致。
- **应用限制**：方法依赖历史缓存和记忆更新策略，对极长视频、复杂场景切换或多主体视频的鲁棒性仍需进一步验证。

（完）
