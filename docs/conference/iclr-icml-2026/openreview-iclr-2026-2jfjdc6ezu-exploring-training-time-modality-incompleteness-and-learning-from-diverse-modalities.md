---
title: Exploring Training Time Modality Incompleteness and Learning from Diverse Modalities
title_zh: 探索训练时模态不完整与从多样模态中学习
authors: "Yitao Chen, ChihYi Huang, Ming Zhao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=2JfjDc6ezu"
tags: ["query:missing-mm"]
score: 9.0
evidence: 无需共现样本即可解决训练时模态不完整的两阶段框架
tldr: 现实场景中模态常缺失且多在训练阶段发生，而现有方法多在测试时处理并依赖完全共现的多模态数据。论文提出两阶段框架，第一阶段用标签引导映射的监督对比学习将不同模态数据对齐构造伪多模态数据集，第二阶段用协作交叉注意力多模态Transformer进行学习。该方法无需共现样本即可缓解训练时模态不完整问题，拓展了缺失模态学习在数据采集困难场景下的适用性。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有方法多在测试时处理缺失模态且依赖完全共现数据，难以应对训练时模态不完整。
method: 提出两阶段框架：先用标签引导映射的监督对比学习对齐数据构造伪多模态集，再用协作交叉注意力Transformer学习。
result: 无需共现样本即可有效缓解训练阶段模态不完整问题并完成多模态学习。
conclusion: 为训练时模态缺失且数据难以共现的场景提供了可落地的两阶段学习范式。
---

## Abstract
Multimodal learning benefits from the complementary signals across different data sources, but real-world scenarios often encounter missing modalities, particularly during training. Existing approaches focus on addressing this issue at test time and typically rely on fully co-occurring multimodal data, which can be difficult and costly to collect. We propose a two-stage framework designed to address training-time modality incompleteness without requiring co-occurring samples. The first stage, Data Fusing with Label-guided Mapping (DFLM), constructs a pseudo-multimodal dataset by aligning user data across modalities using supervised contrastive learning guided by shared labels. The second stage, Cooperative Cross-attention Multimodal Transformer (CCAMT), learns from the constructed dataset using a cross-attention mechanism that supports both modality-specific learning and cross-modal interaction with drastically different modalities. An extensive evaluation on three popular datasets (Multimodal Twitter, Multimodal Reddit, and StudentLife) demonstrates that CCAMT significantly outperforms the best-published baselines across all metrics. CCAMT achieves an impressive 96.5% accuracy, significantly outperforming single-modal baselines by up to 10.5% in accuracy. The physical activity data increases the model's accuracy by 2.8%. It also significantly outperforms the state-of-the-art time2vec multimodal transformer by 3% in accuracy, 2.9% in F1 score, 0.9% in precision, and 2.8% in recall. It outperforms other strong multimodal baselines by up to a 7.7% increase in accuracy and a 6.8% improvement in F1 score. Our robustness analysis with imbalanced data evaluation shows that CCAMT can achieve 74.2% accuracy with only 10% of data, significantly outperforming time2vec Transformer (at 47.3%) and SetTransformer (at 50.2%). The Edge deployment evaluation also shows that CCAMT's encoder configuration is up to 83.04% faster than other configurations on an Nvidia Jetson device.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
无需共现样本即可解决训练时模态不完整的两阶段框架。

### 2. 核心内容
现实场景中模态常缺失且多在训练阶段发生，而现有方法多在测试时处理并依赖完全共现的多模态数据。论文提出两阶段框架，第一阶段用标签引导映射的监督对比学习将不同模态数据对齐构造伪多模态数据集，第二阶段用协作交叉注意力多模态Transformer进行学习。该方法无需共现样本即可缓解训练时模态不完整问题，拓展了缺失模态学习在数据采集困难场景下的适用性。

### 3. 对应检索需求
Methods for learning multimodal representations when one or more modalities are missing during training or inference.

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=2JfjDc6ezu](https://openreview.net/forum?id=2JfjDc6ezu)
