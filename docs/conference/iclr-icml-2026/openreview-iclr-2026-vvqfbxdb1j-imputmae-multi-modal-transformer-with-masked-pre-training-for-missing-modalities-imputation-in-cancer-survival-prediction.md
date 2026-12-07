---
title: "impuTMAE: Multi-modal Transformer with Masked Pre-training for Missing Modalities Imputation in Cancer Survival Prediction"
title_zh: impuTMAE：面向癌症生存预测缺失模态填补的多模态Transformer掩码预训练方法
authors: "Maria Boyko, Beliaeva Aleksandra, Dmitrii Kornilov, Alexander V. Bernstein, Maksim G. Sharaev"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=VvqFbXDb1J"
tags: ["query:missing-mm"]
score: 9.0
evidence: 用于缺失模态填补的掩码预训练Transformer
tldr: 医学多模态数据（组学、影像、临床）常存在缺失模态，严重影响预后模型的训练与效果。作者提出impuTMAE，一种基于Transformer的端到端方法，采用高效多模态预训练策略，在学习模态间与模态内交互的同时，通过重建被掩码的片段来填补缺失模态。模型在异构不完整数据上预训练，实验表明其能提升癌症生存预测性能，为不完整医学多模态学习提供了有效方案。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 医学多模态数据复杂且常含缺失模态，如何有效处理缺失对训练多模态预后模型至关重要。
method: 提出基于Transformer的端到端方法impuTMAE，用多模态掩码预训练重建掩码片段以填补缺失模态。
result: 在异构不完整医学数据上预训练后，模型在癌症生存预测任务上取得更优性能。
conclusion: 将掩码重建与模态交互学习结合，为不完整医学多模态数据的缺失填补提供了有效途径。
---

## Abstract
The use of diverse modalities, such as omics, medical images, and clinical data can not only improve the performance of prognostic models but also deepen an understanding of disease mechanisms and facilitate the development of novel treatment approaches. However, medical data are complex, often incomplete, and contains missing modalities, making effective handling its crucial for training multimodal models. We introduce impuTMAE, a novel transformer-based end-to-end approach with an efficient multimodal pre-training strategy. It learns inter- and intra-modal interactions while simultaneously imputing missing modalities by reconstructing masked patches. Our model is pre-trained on heterogeneous, incomplete data and fine-tuned for cancer survival prediction using TCGA dataset, integrating three modalities: genetic (DNAm, RNA-seq), imaging (WSI), and clinical data. By addressing missing data during pre-training and enabling efficient resource utilization, impuTMAE surpasses prior multimodal approaches, achieving state-of-the-art performance in cancer survival prediction.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
用于缺失模态填补的掩码预训练Transformer。

### 2. 核心内容
医学多模态数据（组学、影像、临床）常存在缺失模态，严重影响预后模型的训练与效果。作者提出impuTMAE，一种基于Transformer的端到端方法，采用高效多模态预训练策略，在学习模态间与模态内交互的同时，通过重建被掩码的片段来填补缺失模态。模型在异构不完整数据上预训练，实验表明其能提升癌症生存预测性能，为不完整医学多模态学习提供了有效方案。

### 3. 对应检索需求
Approaches for imputing or reconstructing missing modalities to improve multimodal model robustness.

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=VvqFbXDb1J](https://openreview.net/forum?id=VvqFbXDb1J)
