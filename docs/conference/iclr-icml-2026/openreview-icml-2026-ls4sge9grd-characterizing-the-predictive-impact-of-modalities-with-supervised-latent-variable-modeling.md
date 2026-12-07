---
title: Characterizing the Predictive Impact of Modalities with Supervised Latent-Variable Modeling
title_zh: 用监督潜变量建模刻画模态的预测影响
authors: "Divyam Madaan, Sumit Chopra, Kyunghyun Cho"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/3ea4fc0bfe8c648315edefe2783ef56741be0ef3.pdf"
tags: ["query:missing-mm"]
score: 9.0
evidence: 面向缺失模态的监督潜变量填补模型
tldr: 尽管多模态大模型发展迅速，现有方法大多假设训练与推理时各模态均可用，而实际数据常因缺失或异步采集而不完整。作者提出PRIMO，一种监督潜变量填补模型，用潜变量刻画缺失模态与已观测模态的关系，从而量化任意缺失模态的预测影响，并能利用完整与部分样本进行训练。该工作为不完整多模态学习提供了可解释的缺失模态填补与影响评估方法。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有方法假设模态齐全，而实际多模态数据常缺失或异步采集，难以充分利用不完整样本。
method: 提出PRIMO监督潜变量填补模型，用潜变量刻画缺失模态与观测模态关系并量化其预测影响。
result: 模型可利用完整与部分样本训练，并量化任意缺失模态对预测的影响，提升不完整数据下的学习效果。
conclusion: 将缺失模态建模为潜变量并做监督填补，为不完整多模态学习提供了可解释且通用的框架。
---

## Abstract
Despite the recent success of Multimodal Large Language Models (MLLMs), existing approaches predominantly assume the availability of multiple modalities during training and inference. In practice, multimodal data is often incomplete because modalities may be missing, collected asynchronously, or available only for a subset of examples. In this work, we propose PRIMO, a supervised latent-variable imputation model that quantifies the predictive impact of any missing modality within the multimodal learning setting. PRIMO enables the use of all available training examples, whether modalities are complete or partial. Specifically, it models the missing modality through a latent variable that captures its relationship with the observed modality in the context of prediction. During inference, we draw many samples from the learned distribution over the missing modality to both obtain the marginal predictive distribution (for the purpose of prediction) and analyze the impact of the missing modalities on the prediction for each instance. We evaluate PRIMO on a synthetic XOR dataset, Audio-Vision MNIST, and MIMIC-III for mortality and ICD-9 prediction. Across all datasets, PRIMO obtains performance comparable to unimodal baselines when a modality is fully missing and to multimodal baselines when all modalities are available. 
PRIMO quantifies the predictive impact of a modality at the instance level using a variance-based metric computed from predictions across latent completions. We visually demonstrate how varying completions of the missing modality result in a set of plausible labels.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向缺失模态的监督潜变量填补模型。

### 2. 核心内容
尽管多模态大模型发展迅速，现有方法大多假设训练与推理时各模态均可用，而实际数据常因缺失或异步采集而不完整。作者提出PRIMO，一种监督潜变量填补模型，用潜变量刻画缺失模态与已观测模态的关系，从而量化任意缺失模态的预测影响，并能利用完整与部分样本进行训练。该工作为不完整多模态学习提供了可解释的缺失模态填补与影响评估方法。

### 3. 对应检索需求
Approaches for imputing or reconstructing missing modalities to improve multimodal model robustness.

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=Ls4SgE9gRd](https://openreview.net/forum?id=Ls4SgE9gRd)
