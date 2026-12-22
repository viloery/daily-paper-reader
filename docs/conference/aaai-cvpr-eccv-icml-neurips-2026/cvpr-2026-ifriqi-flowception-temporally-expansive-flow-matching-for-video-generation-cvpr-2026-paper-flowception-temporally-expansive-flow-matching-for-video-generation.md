---
title: "Flowception: Temporally Expansive Flow Matching for Video Generation"
title_zh: Flowception：面向视频生成的时间扩展流匹配
authors: "Ifriqi, Tariq Berrada, Nguyen, John, Alahari, Karteek, Verbeek, Jakob, Chen, Ricky T. Q."
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Ifriqi_Flowception_Temporally_Expansive_Flow_Matching_for_Video_Generation_CVPR_2026_paper.pdf"
tags: ["query:token-accel"]
score: 7.0
evidence: 基于帧插入压缩的非自回归变长流匹配视频生成
tldr: 自回归视频生成存在误差累积与漂移，而全序列流匹配又计算昂贵。本文提出Flowception，一种非自回归、可变长的视频生成框架，学习在连续帧去噪过程中穿插离散帧插入的概率路径，使帧插入机制在采样时充当高效的上下文压缩手段。相比全序列流方法，其训练FLOPs降低约三倍，并更适配局部注意力与视频长度学习，在FVD与VBench指标上优于自回归和全序列基线。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 1, \"index\": 9, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 1, \"index\": 10, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 1, \"index\": 11, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 1, \"index\": 12, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 1, \"index\": 13, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 1, \"index\": 14, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 1, \"index\": 15, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 1, \"index\": 16, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 1, \"index\": 17, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 1, \"index\": 18, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 1, \"index\": 19, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 1, \"index\": 20, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 1, \"index\": 21, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 1, \"index\": 22, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 1, \"index\": 23, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 1, \"index\": 24, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 1, \"index\": 25, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 1, \"index\": 26, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 1, \"index\": 27, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 1, \"index\": 28, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 1, \"index\": 29, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 1, \"index\": 30, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 1, \"index\": 31, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 1, \"index\": 32, \"width\": 961, \"height\": 961}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 6, \"index\": 33, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 6, \"index\": 34, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 6, \"index\": 35, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 6, \"index\": 36, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 6, \"index\": 37, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 6, \"index\": 38, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-039.webp\", \"caption\": \"\", \"page\": 6, \"index\": 39, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-040.webp\", \"caption\": \"\", \"page\": 6, \"index\": 40, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-041.webp\", \"caption\": \"\", \"page\": 6, \"index\": 41, \"width\": 263, \"height\": 3360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-042.webp\", \"caption\": \"\", \"page\": 6, \"index\": 42, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-043.webp\", \"caption\": \"\", \"page\": 6, \"index\": 43, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-044.webp\", \"caption\": \"\", \"page\": 6, \"index\": 44, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-045.webp\", \"caption\": \"\", \"page\": 6, \"index\": 45, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-046.webp\", \"caption\": \"\", \"page\": 6, \"index\": 46, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-047.webp\", \"caption\": \"\", \"page\": 6, \"index\": 47, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-048.webp\", \"caption\": \"\", \"page\": 6, \"index\": 48, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-049.webp\", \"caption\": \"\", \"page\": 6, \"index\": 49, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-050.webp\", \"caption\": \"\", \"page\": 8, \"index\": 50, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-051.webp\", \"caption\": \"\", \"page\": 8, \"index\": 51, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-052.webp\", \"caption\": \"\", \"page\": 8, \"index\": 52, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-053.webp\", \"caption\": \"\", \"page\": 8, \"index\": 53, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-054.webp\", \"caption\": \"\", \"page\": 8, \"index\": 54, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-055.webp\", \"caption\": \"\", \"page\": 8, \"index\": 55, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-056.webp\", \"caption\": \"\", \"page\": 8, \"index\": 56, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-057.webp\", \"caption\": \"\", \"page\": 8, \"index\": 57, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-058.webp\", \"caption\": \"\", \"page\": 8, \"index\": 58, \"width\": 263, \"height\": 3360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-059.webp\", \"caption\": \"\", \"page\": 8, \"index\": 59, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-060.webp\", \"caption\": \"\", \"page\": 8, \"index\": 60, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-061.webp\", \"caption\": \"\", \"page\": 8, \"index\": 61, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-062.webp\", \"caption\": \"\", \"page\": 8, \"index\": 62, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-063.webp\", \"caption\": \"\", \"page\": 8, \"index\": 63, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-064.webp\", \"caption\": \"\", \"page\": 8, \"index\": 64, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-065.webp\", \"caption\": \"\", \"page\": 8, \"index\": 65, \"width\": 1873, \"height\": 1873}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ifriqi-flowception-temporally-expansive-flow-matching-for-video-generation-cvpr-2026-paper/fig-066.webp\", \"caption\": \"\", \"page\": 8, \"index\": 66, \"width\": 1873, \"height\": 1873}]"
motivation: 自回归视频生成易累积误差漂移，而全序列流匹配训练与采样计算成本高。
method: 提出Flowception，将离散帧插入与连续去噪交替组织成非自回归变长生成的概率路径。
result: 训练FLOPs降低约三倍，且FVD与VBench指标优于自回归与全序列基线。
conclusion: 表明帧插入式流匹配可兼顾生成效率与长时上下文建模能力。
---

## Abstract
We present Flowception, a novel non-autoregressive and variable-length video generation framework. Flowception learns a probability path that interleaves discrete frame insertions with continuous frame denoising. Compared to autoregressive methods, Flowception alleviates error accumulation/drift as the frame insertion mechanism during sampling serves as an efficient compression mechanism to handle long-term context. Compared to full-sequence flows, our method reduces FLOPs for training three-fold, while also being more amenable to local attention variants, and allowing to learn the length of videos jointly with their content. Quantitative experimental results show improved FVD and VBench metrics over autoregressive and full-sequence baselines, which is further validated with qualitative results. Finally, by learning to insert and denoise frames in a sequence, Flowception seamlessly integrates different tasks such as image-to-video generation and video interpolation.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：视频生成主要有两条路线：①**全序列生成**，所有帧联合去噪、双向注意力，质量好但计算随帧数二次增长、固定长度、难以流式输出；②**时间自回归生成**，逐帧/逐块生成，可流式但存在训练-推理暴露偏差、误差累积和漂移，且因果注意力限制表达力，KV 缓存又依赖因果掩码。
- **核心问题**：如何在避免自回归误差累积和全序列高计算成本的同时，实现**非自回归、可变长度、多任务统一**的视频生成。
- **整体含义**：论文提出 **Flowception**，将“连续帧去噪”的 Flow Matching 与“离散帧插入”的 Edit Flow 统一到一个概率路径中；采样时模型同时决定“已有帧如何去噪”和“在哪里插入新帧”，从而把帧插入机制作为长时上下文的压缩手段，并自然支持文生视频、图生视频、视频插帧、场景补全等任务。

## 2. 方法论

### 2.1 核心思想

- 在**变长帧序列**上建模生成过程：每个已有帧拥有独立时间值 \(t_i\)，模型对每个位置同时输出：
  - **速度场** \(v_{\theta,i}(X,t)\)：用于连续去噪；
  - **插入率** \(\lambda_{\theta,i}(X,t)\)：预测该位置右侧缺失帧的数量/插入概率。
- 生成过程是一个**连续 ODE + 离散插入的耦合过程**：已有帧被连续传输，新帧以随机方式插入并初始化为高斯噪声，随后参与后续去噪。

### 2.2 生成流程（文字化算法）

- 初始化 \(n_{\text{start}}\) 个噪声帧，令其 \(t_i=0\)，并维护全局时间 \(t_g\in[0,1]\)。
- 使用单调调度器 \(\kappa(t_g)\) 控制“可见帧比例”：\(\kappa(0)=0,\kappa(1)=1\)；线性调度下 \(\kappa(t)=t\)。
- 每个传输步同时执行：
  1. **流步**：按速度场更新所有已有帧；
  2. **插入步**：以与插入率 \(\lambda_{\theta,i}\) 和调度器导数相关的概率，在位置 \(i\) 右侧插入一个 0-SNR 高斯噪声帧，并令其时间为 0。
- 当 \(t_g<1\) 时允许插入；当所有帧的 \(t_i=1\) 时停止。由于新帧插入后仍需去噪，采样迭代数最多约为全序列模型的两倍。

### 2.3 训练流程

- 引入**扩展时间** \(\tau_g\in[0,2]\)，真实全局时间 \(t_g=\text{clip}(\tau_g)\)；每帧扩展时间 \(\tau_i=\tau_g-u_i\)，其中 \(u_i\sim\text{Unif}(0,1)\)（线性调度下）。
- 每帧状态分为：
  - \(\tau_i<0\)：尚未插入/删除状态；
  - \(0\le\tau_i<1\)：存在且处于流状态；
  - \(\tau_i\ge1\)：冻结/终止状态。
- 训练时按可见帧构造含噪序列：可见帧按 \(t_i\) 在目标帧与高斯噪声间插值，不可见帧被排除。
- 损失包括：
  - **插入损失**：对插入率 \(\lambda_i\) 使用泊松负对数似然，监督位置 \(i\) 右侧缺失帧数 \(k_i\)；
  - **速度损失**：标准 Flow Matching 均方误差，监督可见帧的去噪速度。
- 通过扩展时间采样，使训练分布与生成时的“不同帧处于不同噪声水平、部分帧尚未插入”的分布对齐。

### 2.4 架构与任务适配

- 基于 DiT 扩散 Transformer，约 **2.1B 参数**：38 个注意力块、隐藏维度 1536、24 个头、每头维度 64。
- 修改 AdaLN 为**逐帧时间调制**；输入通道扩展以区分噪声帧与条件帧；增加可学习 token 预测插入率，经 MLP 和指数激活输出非负率。
- 使用 VideoROPE 位置编码、帧间双向注意力，文本 token 以 MMDiT 方式拼接；使用 LTX 自编码器（空间下采样 32、时间下采样 8），并修改解码器传播帧有效性掩码以支持变长解码。
- 通过区分**主动上下文帧**（可诱导插入）与**被动上下文帧**（不诱导插入），仅凭相对顺序支持图生视频、视频到视频、插帧、场景补全、文生视频等任务。

### 2.5 效率分析

- 线性调度下，训练时注意力 FLOPs 的期望约为全序列模型的 **1/3**（\(\mathbb{E}[\kappa^2]=1/3\)）。
- 采样时最多使用约 2 倍流迭代，但早期仅少量帧可见，文中报告总体约为全序列的 **2/3 FLOPs**；在 LTX-2B 文生视频实验中，单 H200 上墙钟时间约快 **30%**。
- 由于早期远距离帧先被插入并可相互注意，Flowception 对**局部注意力窗口**更友好。

## 3. 实验设计

- **数据集/场景**：
  - Tai-Chi-HD、RealEstate10K、Kinetics-600：用于图生视频等实验，256 分辨率，最多 145 帧、16 FPS；
  - 约 200 万条、时长约 20–240 秒的专有视频数据集：用于文生视频，基于开源 LTX-2b（0.9.5）微调；
  - 帧插值：在 Kinetics-600 等上做定性展示。
- **Benchmark/指标**：
  - FVD（相对训练集 5k 视频子集计算）；
  - VBench 子指标：成像质量、背景一致性、美学质量、运动平滑度、主体一致性、动态程度。
- **对比方法**：
  - 全序列 Flow Matching 基线（所有帧共享全局时间、双向注意力）；
  - 逐帧自回归基线（含因果注意力与非因果注意力两种）；
  - 文生视频中对比原始 LTX 与全序列训练版 LTX；
  - 插入方式消融：随机插入、层次式插入、从左到右插入、Flowception 学习插入率；
  - 局部注意力消融：不同上下文窗口下的 FVD；
  - 采样速度对比：不同 NFE 下墙钟时间。

## 4. 资源与算力

- 文中明确提到：
  - 主模型约 **2.1B 参数**；
  - 文生视频实验微调 **LTX-2b（0.9.5）**；
  - 采样速度在**单张 H200 GPU** 上测量；
  - 局部注意力消融训练了 **300k iterations**；
  - 使用约 **200 万条视频**的专有数据集。
- **未明确说明**：训练所用 GPU 型号/数量、总 GPU 小时、训练总时长、不同实验的完整训练预算。因此无法从论文正文准确复原总算力成本；这一点是资源报告上的不足。

## 5. 实验数量与充分性

- 大致实验组包括：
  - 3 个数据集上的图生视频主实验（Table 1）；
  - 1 个专有数据集上的文生视频实验（Table 2）；
  - 插入方式消融（Table 3，RealEstate10K）；
  - 自回归注意力模式对比（Table 4，RealEstate10K）；
  - 局部注意力窗口消融（Fig. 8）；
  - 采样速度对比（Fig. 6）；
  - 图生视频、文生视频、帧插值、多任务定性结果（Fig. 1/5/7）。
- **充分性**：覆盖多数据集、多任务、多类消融，能支撑“学习插入优于固定插入”“局部注意力更友好”“效率更优”等主张；定性结果也展示了粗到细的生成行为。
- **客观与公平性**：
  - 主实验在同一架构/数据设置下比较全序列与自回归基线，且未使用 guidance，具有一定公平性；
  - 但训练预算、采样 NFE、基线调参细节未完全披露；
  - 文生视频依赖专有数据，不可复现；
  - 消融多在单一数据集完成；
  - 缺少长视频定量评测、用户研究、统计显著性检验和更多分辨率/帧数覆盖。
- 总体看，实验数量中等偏充分，但**可复现性和公平性报告仍不完整**。

## 6. 主要结论与发现

- Flowception 在多个数据集上取得优于全序列和自回归基线的 FVD 与多数 VBench 指标：
  - Kinetics-600：FVD 164.73，优于全序列 204.65 和自回归 201.34；
  - RealEstate10K：FVD 21.80，优于全序列 26.17 和自回归 47.48；
  - Tai-Chi-HD：FVD 25.21，略优于自回归 25.30 和全序列 27.30。
- 文生视频中，Flowception 相比全序列 LTX 提升成像质量、背景一致性、美学、运动平滑度和主体一致性，但动态程度略有下降。
- 学习到的插入率优于随机、层次式和从左到右插入；从左到右插入又优于随机/层次式。
- 非因果自回归略优于因果自回归，但 Flowception 在多数指标上进一步提升。
- 局部注意力下 Flowception 的 FVD 退化明显小于全序列模型。
- 出现“**粗到细**”生成行为：早期插入的远距离帧定义整体运动，后期插入帧更多用于平滑插值。
- 效率上训练 FLOPs 约降至全序列的 1/3，采样墙钟时间约快 30%，但采样迭代数可能翻倍。

## 7. 优点

- **范式创新**：将离散帧插入与连续 Flow Matching 统一，形成非自回归、可变长、任意顺序生成框架。
- **任务统一性强**：仅通过主动/被动上下文帧和相对顺序即可支持 T2V、I2V、V2V、插帧、场景补全，无需指定间隔帧数。
- **效率与长上下文潜力**：帧插入充当上下文压缩，训练 FLOPs 显著降低，且对局部注意力更鲁棒。
- **方法自洽**：生成流程与训练分布通过扩展时间调度器对齐，插入损失与速度损失分别对应离散和连续部分。
- **实验覆盖较广**：多数据集、多任务、插入策略消融、注意力模式消融、局部注意力与速度分析较完整。
- **定性观察有启发性**：粗到细生成和远距离帧先插入的行为为长视频生成和局部注意力设计提供新视角。

## 8. 不足与局限

- **采样迭代翻倍**：虽然单步计算更低，但为保证所有帧完全去噪，最多需要约 2 倍流迭代；结论中也承认这是效率上的代价。
- **调度器依赖**：训练分布和插入行为强依赖调度器 \(\kappa\) 与扩展时间设计，不同调度策略的影响未充分探索。
- **实验覆盖有限**：主实验为 256 分辨率、最多 145 帧；缺少更长视频、更高分辨率、更多数据集和跨域泛化定量结果。
- **可复现性不足**：T2V 使用专有 200 万视频数据集；训练 GPU 数量、时长、总预算未报告；部分实现细节在补充材料。
- **公平性风险**：基线训练预算和调参细节未完全披露；文生视频仅基于 LTX-2b 微调；FVD 参考集为 5k 子集；未做用户研究或统计显著性分析。
- **指标局限**：VBench 子指标有限；部分设置下主体一致性或动态程度并非最佳；定性结果可能存在挑选偏差。
- **应用限制**：插入率为随机采样，可能带来生成长度和时序结构方差；解码器需特殊掩码处理；对长时一致性和实时流式应用仍需进一步验证。
- **理论细节**：核心推导大量放在补充材料，正文对一般调度器和收敛性质说明较简略。

（完）
