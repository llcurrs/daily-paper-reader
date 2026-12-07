---
title: "Learning Multimodal Representations from Partially Paired, Small-Scale Data"
title_zh: 从部分配对的小规模数据中学习多模态表示
authors: "Merel Kuijs, Till Richter, Rushin H Gindra, Korbinian Traeuble, Christian Matek, Rebeka Luknárová, Tingying Peng, Fabian J Theis"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=G85Ie5bgji"
tags: ["query:missing-mm"]
score: 4.0
evidence: 从部分配对小规模多模态数据学习共享表示
tldr: 生物医学等领域存在大量单模态数据但配对样本稀缺，现有融合方法依赖大规模配对数据。本文提出CAMEO，一种对抗式模态融合框架，将任意预训练单模态编码器与跨模态潜在对齐机制结合，仅需少量配对样本即可学习共享表示。在计算病理任务上表现优异，涉及配对不完整但非严格模态缺失。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 现有融合方法依赖大规模配对数据，难以应对配对不完整场景。
method: 用对抗学习结合预训练单模态编码器与跨模态潜在对齐。
result: 仅需少量配对样本即在计算病理任务上取得优异表现。
conclusion: 为部分配对数据提供融合框架，与模态缺失部分相关。
---

## Abstract
Modeling multimodal data from partially paired samples is critical for advancing domains like biomedicine, where vast unimodal datasets and foundation models exist but paired data remains scarce. Existing fusion methods rely on large-scale paired datasets, limiting their use in scenarios with incomplete pairing. We introduce CAMEO, an adversarial learning-based modality fusion framework that integrates modalities from small, partially paired datasets. Combining any pre-trained unimodal encoder with a cross-modal latent alignment mechanism, CAMEO learns shared representations requiring only minimal paired samples. Evaluated on computational pathology tasks such as niche classification and cell type composition prediction, CAMEO achieves superior data efficiency, outperforming contrastive approaches like CLIP in low paired-data regimes, and highlighting the benefits of adversarial alignment when paired annotations are scarce. To facilitate further research, we additionally release a fully annotated HuggingFace dataset comprising three organs and paired image and gene expression modalities. By extending fusion methods to address limited pairing and small-scale datasets, we provide a framework that advances multimodal learning and broadens its applicability to real-world biomedical problems.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
从部分配对小规模多模态数据学习共享表示。

### 2. 核心内容
生物医学等领域存在大量单模态数据但配对样本稀缺，现有融合方法依赖大规模配对数据。本文提出CAMEO，一种对抗式模态融合框架，将任意预训练单模态编码器与跨模态潜在对齐机制结合，仅需少量配对样本即可学习共享表示。在计算病理任务上表现优异，涉及配对不完整但非严格模态缺失。

### 3. 对应检索需求
multimodal representation learning with incomplete modalities。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=G85Ie5bgji](https://openreview.net/forum?id=G85Ie5bgji)
