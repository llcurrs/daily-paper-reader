---
title: "DecAlign: Hierarchical Cross-Modal Alignment for Decoupled Multimodal Representation Learning"
title_zh: DecAlign：面向解耦多模态表示学习的分层跨模态对齐
authors: "Chengxuan Qian, Shuo Xing, Li Li, Yue Zhao, Zhengzhong Tu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=LasUPe2UxG"
tags: ["query:missing-mm"]
score: 5.0
evidence: 面向解耦多模态表示的分层跨模态对齐
tldr: 多模态表示学习需同时捕捉共享与互补信息，但模态异质性使跨模态整合困难。作者提出DecAlign，将表示解耦为模态独有与模态共性特征，并用基于原型的高斯混合与多边际最优传输对齐策略缓解分布差异。实验验证其在多种多模态任务上提升了对齐与整合效果，其跨模态对齐思路可迁移到缺失模态场景。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态异质性阻碍了共享与互补信息的有效整合，跨模态对齐仍具挑战。
method: 提出DecAlign，将表示解耦为模态独有与共性特征，并用原型引导的最优传输进行分层对齐。
result: 实验表明该方法有效缓解模态分布差异，提升跨模态协作与整合性能。
conclusion: 为多模态解耦表示与跨模态对齐提供了可迁移的对齐框架。
---

## Abstract
Multimodal representation learning aims to capture both shared and complementary semantic information across multiple modalities. However, the intrinsic heterogeneity of diverse modalities presents substantial challenges to achieve effective cross-modal collaboration and integration. To address this, we introduce DecAlign, a novel hierarchical cross-modal alignment framework designed to decouple multimodal representations into modality-unique (heterogeneous) and modality-common (homogeneous) features. For handling heterogeneity, we employ a prototype-guided optimal transport alignment strategy leveraging gaussian mixture modeling and multi-marginal transport plans, thus mitigating distribution discrepancies while preserving modality-unique characteristics. To reinforce homogeneity, we ensure semantic consistency across modalities by aligning latent distribution matching with Maximum Mean Discrepancy regularization. Furthermore, we incorporate a multimodal transformer to enhance high-level semantic feature fusion, thereby further reducing cross-modal inconsistencies. Our extensive experiments on four widely used multimodal benchmarks demonstrate that DecAlign consistently outperforms existing state-of-the-art methods across five metrics. These results highlight the efficacy of DecAlign in enhancing superior cross-modal alignment and semantic consistency while preserving modality-unique features, marking a significant advancement in multimodal representation learning scenarios.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向解耦多模态表示的分层跨模态对齐。

### 2. 核心内容
多模态表示学习需同时捕捉共享与互补信息，但模态异质性使跨模态整合困难。作者提出DecAlign，将表示解耦为模态独有与模态共性特征，并用基于原型的高斯混合与多边际最优传输对齐策略缓解分布差异。实验验证其在多种多模态任务上提升了对齐与整合效果，其跨模态对齐思路可迁移到缺失模态场景。

### 3. 对应检索需求
cross-modal alignment with missing modality data。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=LasUPe2UxG](https://openreview.net/forum?id=LasUPe2UxG)
