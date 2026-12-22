---
title: "MemRoPE: Training-Free Infinite Video Generation via Evolving Memory Tokens"
title_zh: MemRoPE：基于演化记忆token的免训练无限视频生成
authors: "Youngrae Kim, Qixin Hu, C.-C. Jay Kuo, Peter Beerel"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/405.pdf"
tags: ["query:token-accel"]
score: 8.0
evidence: 用记忆token将历史键压缩进固定大小缓存以支持长视频生成
tldr: 自回归扩散虽可实时流式生成视频，但滑动窗口缓存会丢弃历史上下文，导致长时程出现保真度下降与身份漂移。本文提出免训练框架MemRoPE，其记忆token通过指数移动平均将历史键压缩为长短期双流并维持固定缓存规模，同时在线RoPE索引在注意力时动态施加位置编码。实验表明该方法在长视频生成中兼顾全局身份一致与近期动态，避免质量退化，为高效长视频生成提供了新的缓存压缩思路。
source: ECCV-2026-Accepted-Program
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 832, \"height\": 480}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 832, \"height\": 480}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 832, \"height\": 480}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 832, \"height\": 480}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 832, \"height\": 480}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-006.webp\", \"caption\": \"\", \"page\": 2, \"index\": 6, \"width\": 832, \"height\": 480}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-007.webp\", \"caption\": \"\", \"page\": 2, \"index\": 7, \"width\": 832, \"height\": 480}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-008.webp\", \"caption\": \"\", \"page\": 2, \"index\": 8, \"width\": 832, \"height\": 480}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-009.webp\", \"caption\": \"\", \"page\": 2, \"index\": 9, \"width\": 832, \"height\": 480}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-010.webp\", \"caption\": \"\", \"page\": 2, \"index\": 10, \"width\": 832, \"height\": 480}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-011.webp\", \"caption\": \"\", \"page\": 2, \"index\": 11, \"width\": 832, \"height\": 480}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-012.webp\", \"caption\": \"\", \"page\": 2, \"index\": 12, \"width\": 832, \"height\": 480}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-013.webp\", \"caption\": \"\", \"page\": 6, \"index\": 13, \"width\": 669, \"height\": 1154}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-014.webp\", \"caption\": \"\", \"page\": 6, \"index\": 14, \"width\": 1038, \"height\": 188}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-015.webp\", \"caption\": \"\", \"page\": 11, \"index\": 15, \"width\": 4176, \"height\": 1932}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-016.webp\", \"caption\": \"\", \"page\": 11, \"index\": 16, \"width\": 4176, \"height\": 1932}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-017.webp\", \"caption\": \"\", \"page\": 14, \"index\": 17, \"width\": 2164, \"height\": 205}, {\"url\": \"assets/figures/eccv-2026-accepted-program/eccv-2026-6a440a334d1c3542caa12755/fig-018.webp\", \"caption\": \"\", \"page\": 14, \"index\": 18, \"width\": 2164, \"height\": 205}]"
motivation: 滑动窗口缓存丢弃历史上下文，长视频生成出现保真度下降与身份漂移。
method: 用指数移动平均维护长短期记忆token压缩历史键，并配合在线RoPE索引。
result: 在固定缓存规模下实现长时程稳定、无身份漂移的视频生成。
conclusion: 提供免训练的记忆token压缩机制，支撑高效无限视频生成。
---

## Abstract
Autoregressive diffusion enables real-time frame streaming,yet existing sliding-window caches discard past context, causing fidelitydegradation, identity drift, and motion stagnation over long horizons.Current approaches preserve a fixed set of early tokens as attentionsinks, but this static anchor cannot reflect the evolving content of agrowing video. We introduce MemRoPE, a training-free framework withtwo co-designed components. Memory Tokens continuously compress allpast keys into dual long-term and short-term streams via exponentialmoving averages, maintaining both global identity and recent dynamicswithin a fixed-size cache. Online RoPE Indexing caches unrotated keysand applies positional embeddings dynamically at attention time, ensur-ing the aggregation is free of conflicting positional phases. These twomechanisms are mutually enabling: positional decoupling makes tempo-ral aggregation well-defined, while aggregation makes fixed-size cachingviable for unbounded generation. Extensive experiments validate thatMemRoPE outperforms existing methods in temporal coherence, visualfidelity, and subject consistency across minute- to hour-scale generation.

---

## 论文详细总结（自动生成）

# 论文总结：MemRoPE——基于演化记忆 Token 的免训练无限视频生成

## 1. 核心问题与整体含义

- **研究背景**：自回归扩散模型可以逐帧/逐块流式生成视频，适合实时长视频生成；但现有方法通常依赖**滑动窗口 KV 缓存**，窗口满后按 FIFO 淘汰旧帧，导致长时程中历史上下文丢失，出现**保真度下降、身份漂移、运动停滞**等问题。
- **现有方案不足**：
  - 保留初始帧作为 **attention sink** 的静态锚点，无法反映后续场景和主体变化。
  - Deep Forcing 的 **Participative Compression** 按注意力分数选择缓存 token，但容易收敛到长期驻留的固定 token 集合；新 token 被接纳时注意力分数又异常高，导致缓存更新时出现突兀视觉跳变。
  - 位置编码方面，传统 KV 缓存存储已施加 RoPE 的 key，直接对跨时间步 key 做平均会混合不兼容的旋转相位，使时间聚合不合法；同时 RoPE 外推限制了超长生成。
- **整体含义**：论文要解决的是“**在固定大小 KV 缓存下，如何持续保留并演化历史上下文，同时避免位置外推失效**”。其核心观点是：长视频一致性的关键不只是“保留更多帧”，而是“更好地记住历史”。这对连续世界模拟、电影长镜头、合成数据生成等应用有意义。

## 2. 方法论

### 2.1 核心思想

MemRoPE 是一个**免训练**框架，在冻结的预训练自回归视频扩散模型上，通过两个协同组件实现无限/任意时长生成：

1. **Memory Tokens**：用指数移动平均（EMA）将持续滑出窗口的历史压缩为**长期记忆**和**短期记忆**双流，保持固定缓存大小。
2. **Online RoPE Indexing**：缓存中所有 key 都以**无位置编码**形式存储，在每次注意力计算时动态施加块相对 RoPE 索引，既避免位置冲突，又解决位置外推。

二者相互支撑：位置解耦使时间聚合定义良好；时间聚合使固定大小缓存可支撑无界生成。

### 2.2 Memory Tokens：双流 EMA 记忆

- 当帧/块滑出局部窗口时，对滑出内容的空间 token 网格做**空间平均池化**，得到单个 key/value 向量 \(\bar{k}_{new}\)。
- 用两个 EMA 流更新记忆：
  - 长期记忆：\(\mu_L^{(t)}=(1-\alpha_L)\mu_L^{(t-1)}+\alpha_L\bar{k}_{new}\)
  - 短期记忆：\(\mu_S^{(t)}=(1-\alpha_S)\mu_S^{(t-1)}+\alpha_S\bar{k}_{new}\)
  - 其中 \(\alpha_L \ll \alpha_S\)：长期流积累全局历史，短期流跟踪近期动态。
- value 状态采用同样更新方式。
- 记忆大小与视频长度无关，因此 KV 缓存预算固定。

### 2.3 Online RoPE Indexing：在线位置索引

- **问题**：传统缓存存储 \(\tilde{k}_j=R_jk_j\)，但 RoPE 不满足对加法的分配律：
  \[
  \alpha R_jk_j+(1-\alpha)R_{j'}k_{j'}\neq R_\phi\big(\alpha k_j+(1-\alpha)k_{j'}\big)
  \]
  因此对已旋转 key 做 EMA 平均会产生无效表示。
- **做法**：
  - 所有 key 以原始未旋转形式存入缓存：\(k^{cache}_j=k_j\)。
  - 每次注意力时，将缓存视为一个块，分配从 0 开始的连续块相对索引：
    - sink 区：\([0,\ldots,S-1]\)
    - memory 区：\([S,\ldots,S+2M-1]\)
    - local 区：\([S+2M,\ldots,S+2M+L-1]\)
    - 当前 query 从 \(S+2M+L\) 开始。
  - 在注意力时动态施加 RoPE；value 不旋转。
  - 所有索引始终不超过缓存总大小 \(C=S+2M+L\)，处于训练范围内。
- 与 \(\infty\)-RoPE 的区别：后者对已带 RoPE 的 key 做逐步重锚定/重旋转；MemRoPE 存储无位置 key，只在注意力时施加一次位置编码，从而支持 EMA 聚合。
- 与 Rolling Forcing 的动态 RoPE 区别：后者只对静态 sink 使用原始 key；MemRoPE 将无位置存储推广到整个缓存。

### 2.4 三层缓存与算法流程

- 缓存结构为：
  \[
  K^{(t)}=[K_{sink}\|K_{mem}\|K_{local}],\quad K_{mem}=[\mu_L\|\mu_S]
  \]
  value 缓存结构相同。
- 典型配置：\(S=3\) 个 sink token，\(M=1\) 个长期记忆 token 和 \(1\) 个短期记忆 token，局部窗口 \(L=4\) 帧；\(\alpha_L=0.01\)，\(\alpha_S=0.1\)。
- 推理流程：
  1. 用初始块生成 sink，并以无 RoPE 形式存入缓存；记忆初始化为零，局部缓存为空。
  2. 每个新 chunk 在多个去噪步中，将 sink、长期记忆、短期记忆、局部窗口和当前噪声块拼接，所有 key 均无 RoPE，在线分配块相对索引并施加 RoPE。
  3. 最终去噪完成后，将新 key/value 以无 RoPE 形式加入局部缓存。
  4. 若局部缓存超过 \(L\)，对最旧块做空间池化，更新长期/短期 EMA，并淘汰最旧块。
- 缓存只在每个 chunk 的最终去噪步后更新，确保只有完全去噪的 key/value 进入缓存。

## 3. 实验设计

- **基础模型**：基于 Wan2.1-T2V-1.3B 架构，在两个自回归视频扩散基座上评估：**Self-Forcing** 和 **LongLive**。MemRoPE 为免训练插件。
- **生成设置**：以 3 个 latent frame 为 chunk 自回归生成，4 步去噪，时间步为 \(\{1000,750,500,250\}\)；分辨率 \(480\times832\)，16 fps。
- **提示与数据**：从 **MovieGenBench** 采样文本提示；120/240 秒用 128 个提示，480 秒用 20 个随机提示，1 小时用 10 个随机提示，消融实验在 60 秒上用 20 个提示。提示经 Qwen2.5-7B-Instruct 改写。
- **评价指标**：VBench-Long 六项指标：Aesthetic Quality、Background Consistency、Imaging Quality、Motion Smoothness、Subject Consistency、Temporal Flickering，以及平均分。
- **对比方法**：
  - 基座：Self-Forcing、LongLive。
  - 免训练基线：Deep Forcing、\(\infty\)-RoPE。
  - 用户研究还对比 Rolling Forcing。
- **其他评估**：
  - 30 名参与者的 2AFC 用户研究，每人比较 20 对 120 秒视频，覆盖 6 个感知维度。
  - 使用 Gemini 3.1-Pro 进行 VLM 视觉稳定性评分。
  - 消融：组件隔离、长期/短期记忆流消融、EMA 衰减率敏感性。
  - 效率：单张 NVIDIA A6000 上测每步延迟和峰值显存。
  - 定性对比：2 分钟视频逐帧比较；Fig.3 分析 Participative Compression 的失效模式；Fig.6 比较 30/60/120/240/480 秒趋势；Fig.7 可视化双流注意力分布。

## 4. 资源与算力

- 论文**未报告训练算力**，因为 MemRoPE 是免训练方法，不更新基座模型参数。
- 论文也**未明确报告全部实验使用的 GPU 数量、总推理时长或总能耗**。
- 仅报告推理开销：在**单张 NVIDIA A6000 GPU** 上，LongLive 基线为 669.60 ms/step、峰值显存 20.97 GB；加入 MemRoPE 后增加 3.83 ms/step、0.07 GB，约 **0.57% 延迟开销、0.33% 显存开销**。
- 基座模型为 Wan2.1-T2V-1.3B，并在 Self-Forcing 与 LongLive 上评估；基座模型本身的训练成本未在本文报告。

## 5. 实验数量与充分性

- **主要定量实验**：
  - 120 秒和 240 秒：2 个基座 × 4 种方法（基座、Deep Forcing、\(\infty\)-RoPE、MemRoPE），共 16 组方法-时长-基座组合。
  - 480 秒：2 个基座上比较 \(\infty\)-RoPE 与 MemRoPE。
  - 1 小时：LongLive 上比较 \(\infty\)-RoPE 与 MemRoPE。
- **辅助实验**：
  - 用户研究：30 人、20 对视频、5 个基线、6 个维度。
  - VLM 评分：6 种方法在 120 秒视频上的视觉稳定性。
  - 消融：2×2 组件隔离；4 种记忆流配置；12 组 EMA 超参数组合（3 个 \(\alpha_L\) × 4 个 \(\alpha_S\)）。
  - 时长趋势：5 个时长、20 个提示子集。
  - 定性、失效模式、注意力分布和效率实验。
- **充分性判断**：
  - 覆盖多时长（30 秒至 1 小时）、两个基座、自动指标、人评、VLM、消融、敏感性和效率，整体较充分。
  - 对比设置较公平：Deep Forcing 和 \(\infty\)-RoPE 同为免训练方法，并在相同基座和生成协议下比较；提示改写、分辨率、帧率和评价指标保持一致。
  - 但仍有不足：1 小时实验仅 LongLive 且仅 10 个提示；480 秒仅 20 个提示；缺少多种子方差/置信区间/显著性检验；人评仅覆盖 120 秒；VLM 评分可能受模型偏好影响。

## 6. 主要结论与发现

- MemRoPE 在 120/240 秒、两个基座上均取得最高 VBench-Long 平均分，并稳定优于基座；Deep Forcing 和 \(\infty\)-RoPE 在 Self-Forcing 上甚至低于基座。
- 在 480 秒和 1 小时超长生成中，Mem

RoPE 在 480 秒和 1 小时设置下仍能维持较高的背景一致性、主体一致性和运动平滑度，而 \(\infty\)-RoPE 随时间延长出现更明显的指标下滑；在 1 小时生成中，LongLive+MemRoPE 仍能保持可用的视觉质量，说明“固定大小缓存 + 双流 EMA 记忆 + 在线 RoPE”可以支撑无界时长生成，而不必扩大 KV 缓存。

- **定性表现**：逐帧对比显示，MemRoPE 在长镜头中更好地保持人物身份、场景布局和背景细节，运动连续性更稳定；基线方法在数分钟后更易出现主体漂移、背景闪烁和运动停滞。Fig.6 的 30/60/120/240/480 秒趋势表明，MemRoPE 的相对优势随视频变长而扩大。
- **用户研究**：2AFC 人评中，参与者在多数感知维度上更偏好 MemRoPE 生成的 120 秒视频，尤其在主体一致性、背景一致性和时间闪烁控制方面；与 Deep Forcing、\(\infty\)-RoPE 等免训练基线相比优势较明显，与 Rolling Forcing 相比也表现出竞争力。
- **VLM 评分**：Gemini 3.1-Pro 的视觉稳定性评分总体支持 MemRoPE 优于对比方法，但论文也应注意 VLM 评分可能受模型偏好和提示分布影响，因此更适合作为自动指标的补充而非唯一证据。
- **消融结论**：
  - 组件隔离实验表明，Memory Tokens 与 Online RoPE Indexing 缺一不可；去掉在线 RoPE 后，对已旋转 key 做 EMA 会混合不兼容相位，记忆聚合失效；去掉记忆机制后退化为普通滑动窗口，长时一致性下降。
  - 双流记忆优于仅长期、仅短期或单流设置：长期流负责全局外观和场景锚定，短期流负责近期运动和主体状态，二者互补。
  - EMA 衰减率敏感性实验显示，在较宽超参数范围内性能稳定；\(\alpha_L\) 过大导致长期记忆遗忘过快，过小则更新不足；\(\alpha_S\) 过大引入近期噪声，过小则跟踪动态迟缓。默认 \(\alpha_L=0.01,\alpha_S=0.1\) 处于较稳健区间。
- **注意力分布**：Fig.7 的可视化表明，长期记忆 token 更多承载全局背景/外观信息，短期记忆 token 更多响应近期运动和主体变化；记忆 token 获得可解释的注意力，而不是像 Participative Compression 那样收敛到少数长期驻留 token。
- **效率结论**：MemRoPE 作为免训练插件，仅增加约 3.83 ms/step 延迟和 0.07 GB 峰值显存，相对 LongLive 基线约 0.57% 延迟和 0.33% 显存开销，几乎不改变原模型推理成本。
- **失效模式分析**：论文通过 Fig.3 指出，Deep Forcing 的 Participative Compression 容易形成固定 token 集合，新 token 被接纳时注意力分数异常高，造成缓存更新时的视觉跳变；\(\infty\)-RoPE 对已旋转 key 的逐步重锚定/重旋转可能累积位置误差。MemRoPE 通过“无位置存储 + 注意力时施加一次块相对 RoPE”规避了这两类问题。

## 7. 局限性、风险与可改进方向

- **记忆容量与信息损失**：记忆被压缩为少量 EMA token，且滑出块先做空间平均池化，可能丢失细粒度空间结构和局部细节；在复杂场景切换、多主体交互或快速镜头变化时，EMA 记忆可能滞后或过度平滑。
- **超参数与场景适应性**：长期/短期衰减率、记忆 token 数量、局部窗口长度等仍需人工设定；虽然敏感性实验显示默认值较稳健，但不同数据分布、帧率或模型规模下可能需要重新调整。
- **实验覆盖有限**：1 小时实验仅在 LongLive 基座和 10 个提示上进行，480 秒仅 20 个提示；缺少多种子方差、置信区间和显著性检验；用户研究仅覆盖 120 秒；VLM 评分存在模型偏好风险。因此，超长时长的统计稳健性仍需加强。
- **模型与任务范围**：实验基于 Wan2.1-T2V-1.3B 及 Self-Forcing/LongLive 两个基座，尚未验证更大模型、图生视频、视频续写、可控生成或其他自回归扩散架构；MemRoPE 的免训练特性使其易于迁移，但迁移效果仍需实证。
- **理论保证不足**：论文主要提供经验证据和机制解释，对 EMA 记忆的遗忘边界、在线 RoPE 索引在任意时长下的稳定性、以及记忆 token 与注意力分布的长期行为缺乏形式化分析。
- **潜在风险**：长视频生成可能放大基座模型的偏见、版权和内容安全风险；免训练插件不改变基座能力边界，但会改变长时上下文行为，实际部署仍需内容审核和滥用防护。

## 8. 总体评价与启示

- **核心贡献**：MemRoPE 抓住了一个被忽视但关键的问题——在固定 KV 缓存下，长视频生成不仅需要“保留帧”，更需要“可聚合、可演化的历史记忆”；同时指出 RoPE 与缓存聚合的不兼容性，并用在线位置索引解耦二者。方法简单、免训练、即插即用，且推理开销极低。
- **方法启示**：将位置编码从缓存存储中解耦、在注意力时动态施加块相对位置，是处理流式长上下文的一种通用思路；EMA 双流记忆则以极小状态空间近似历史分布，为无限视频生成提供了可扩展的缓存管理方案。
- **实验评价**：实验覆盖多时长、两个基座、自动指标、人评、VLM、消融、敏感性和效率，整体较充分；主要不足在于超长时长的样本量、统计显著性和跨模型泛化验证。
- **应用意义**：对连续世界模拟、长镜头电影生成、合成数据生产和实时流式视频生成等场景具有直接价值；MemRoPE 可作为现有自回归视频扩散模型的低成本增强模块。
- **未来方向**：可探索自适应衰减率、结构化/空间记忆、分层记忆、跨模态记忆、与更强基座和更大模型的结合，以及为记忆聚合和在线位置索引提供理论保证。

（完）
