---
title: Collaborative Unpaired Multimodal Learning for Image Classification
title_zh: 面向图像分类的协作式非配对多模态学习
authors: "Akansh Maurya, Rotem Mulayoff, Sebastian U Stich"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=D5ZLr0lZhf"
tags: ["query:missing-mm"]
score: 4.0
evidence: 无需多模态推理的非配对部分可用模态学习
tldr: 多模态学习通常依赖昂贵的配对数据并假设推理时所有模态可用，但现实中数据常非配对且分散于各机构。本文提出非配对多模态学习问题，设计协作框架结合模态专属模型，在无显式配对与多模态推理下利用语义相关数据。实验在卫星影像等场景验证其有效性，涉及模态不完整但非严格缺失。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 多模态学习依赖昂贵配对数据且假设推理时所有模态可用。
method: 提出协作框架，结合模态专属模型利用非配对语义相关数据。
result: 在无配对与多模态推理下实现有效图像分类。
conclusion: 拓展到非配对场景，与模态缺失设定部分相关。
---

## Abstract
Multimodal learning typically requires expensive paired data for training and assumes all modalities are available at inference. Many real-world scenarios, however, involve unpaired and heterogeneous data distributed across institutions, making collaboration challenging. We introduce Unpaired Multimodal Learning (UML) as the problem of leveraging semantically related but unaligned data across modalities, without requiring explicit pairing or multimodal inference. This setting naturally arises in collaborative scenarios such as satellite imagery, where institutions collect data from diverse sensors (optical, multispectral, SAR), but paired acquisitions are rare and data sharing is restricted. We propose a collaborative framework that combines modality-specific projections with a shared backbone, enabling cross-modal knowledge transfer without paired samples. A key element is post-hoc batch normalization calibration, which adapts the shared model to each modality. Our framework also extends naturally to federated training across institutions. Experiments on multiple satellite benchmarks and additional visual datasets show consistent improvements over unimodal baselines, with particularly strong gains for weaker modalities and in low-data regimes.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
无需多模态推理的非配对部分可用模态学习。

### 2. 核心内容
多模态学习通常依赖昂贵的配对数据并假设推理时所有模态可用，但现实中数据常非配对且分散于各机构。本文提出非配对多模态学习问题，设计协作框架结合模态专属模型，在无显式配对与多模态推理下利用语义相关数据。实验在卫星影像等场景验证其有效性，涉及模态不完整但非严格缺失。

### 3. 对应检索需求
multimodal representation learning with incomplete modalities。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=D5ZLr0lZhf](https://openreview.net/forum?id=D5ZLr0lZhf)
