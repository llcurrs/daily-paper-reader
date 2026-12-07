---
title: Learning Robust Anymodal Segmentor with Unimodal and Cross-modal Distillation
title_zh: 基于单模态与跨模态蒸馏的鲁棒任意模态分割器
authors: "Xu Zheng, Haiwei Xue, Jialei Chen, Yibo Yan, Lutao Jiang, Yuanhuiyi Lyu, Kailun Yang, Linfeng Zhang, Xuming Hu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=HvVw6IQMk6"
tags: ["query:missing-mm"]
score: 9.0
evidence: 处理任意缺失视觉模态组合的鲁棒分割器
tldr: 多模态分割器常出现单模态偏置，过度依赖某些模态，导致这些模态缺失时性能骤降。本文提出首个可处理任意视觉模态组合的鲁棒分割框架，先用并行多模态学习训练强教师模型，再在多尺度表示空间通过跨模态与单模态蒸馏传递特征知识。实验表明该任意模态分割器在多种模态缺失组合下仍保持稳健性能。该工作为缺失模态下的鲁棒多模态分割提供了有效方案。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 多模态分割器存在单模态偏置，模态缺失时性能明显下降。
method: 先并行训练强教师模型，再在多尺度空间做跨模态与单模态蒸馏。
result: 所得任意模态分割器在多种模态缺失组合下保持鲁棒性能。
conclusion: 为缺失模态场景下的鲁棒多模态分割提供了首个通用框架。
---

## Abstract
Simultaneously using multimodal inputs from multiple sensors to train segmentors is intuitively advantageous but practically challenging. A key challenge is unimodal bias, where multimodal segmentors over-rely on certain modalities, causing performance drops when these modalities are missing—common in real-world applications. To this end, we develop the \textbf{first} framework for learning robust segmentor that can handling any combinations of visual modalities. Specifically, we first introduce a parallel multimodal learning strategy for learning a strong teacher. The cross-modal and unimodal distillation is then achieved in the multiscale representation space by transferring the feature-level knowledge from multimodal to anymodal segmentors, aiming at addressing the unimodal bias and avoiding over reliance on specific modalities. Moreover, a prediction-level modality-agnostic semantic distillation is proposed to achieve semantic knowledge transferring for segmentation. Extensive experiments on both synthetic and real world multi-sensor benchmarks demonstrate that our method achieves superior performance (+6.37% & +6.15%).

---

## 论文详细总结（自动生成）

### 1. 检索相关性
处理任意缺失视觉模态组合的鲁棒分割器。

### 2. 核心内容
多模态分割器常出现单模态偏置，过度依赖某些模态，导致这些模态缺失时性能骤降。本文提出首个可处理任意视觉模态组合的鲁棒分割框架，先用并行多模态学习训练强教师模型，再在多尺度表示空间通过跨模态与单模态蒸馏传递特征知识。实验表明该任意模态分割器在多种模态缺失组合下仍保持稳健性能。该工作为缺失模态下的鲁棒多模态分割提供了有效方案。

### 3. 对应检索需求
robust multimodal learning to missing or incomplete modalities。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=HvVw6IQMk6](https://openreview.net/forum?id=HvVw6IQMk6)
