---
title: "SelfMask: Cross-modal Self-Masking for Multimodal Representation Learning in Missing Modality Scenarios"
title_zh: SelfMask：缺失模态场景下用于多模态表示学习的跨模态自掩码
authors: "Jungwon Choi, Juho Lee"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=3u2L0GVern"
tags: ["query:missing-mm"]
score: 9.0
evidence: 通过自适应掩码补全缺失模态表示
tldr: 真实部署常因采集成本、隐私或数据损坏导致模态缺失，使多模态模型性能大幅下降。作者提出SelfMask框架，通过自适应掩码的掩码表示学习补全缺失模态表示，并以跨模态一致性损失引导补全而无需真实标签。实验表明其能在缺失模态下学习到鲁棒表示，为缺失模态学习提供有效框架。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 真实部署常因采集成本、隐私或损坏导致模态缺失，模型性能大幅下降。
method: 提出SelfMask，用自适应掩码的掩码表示学习补全缺失模态，并以跨模态一致性损失引导。
result: 实验表明在缺失模态下能够学习到鲁棒的表示。
conclusion: 为缺失模态学习提供无需真实补全监督的框架。
---

## Abstract
Multimodal learning promises to harness complementary information across diverse modalities, yet real-world deployments often face missing modalities due to acquisition costs, privacy constraints, or data corruption, leading to substantial performance degradation. We present \ours, a framework for learning robust representations in the presence of incomplete multimodal data. During training, \ours\ imputes missing modality representations through a masked representation learning scheme with adaptive masking, where informative masks are learned from data rather than sampled at random. To guide the imputation without relying on unavailable ground-truth for missing modalities, we introduce a cross-modal consistency loss: predicted representations of missing modalities are required not only to align with semantic content but also to support the reconstruction of observed ones. This consistency-based objective encourages robust, semantically grounded representations. Experiments on MIMIC-IV and CMU-MOSEI demonstrate that \ours\ consistently improves resilience and predictive accuracy under diverse missing-modality scenarios. Ablation studies further show that our learned masks outperform conventional random masking, yielding more reliable cross-modal representations. Our framework is broadly applicable across multimodal domains, offering a practical solution for real-world settings where incomplete modalities are the norm.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过自适应掩码补全缺失模态表示。

### 2. 核心内容
真实部署常因采集成本、隐私或数据损坏导致模态缺失，使多模态模型性能大幅下降。作者提出SelfMask框架，通过自适应掩码的掩码表示学习补全缺失模态表示，并以跨模态一致性损失引导补全而无需真实标签。实验表明其能在缺失模态下学习到鲁棒表示，为缺失模态学习提供有效框架。

### 3. 对应检索需求
Approaches for imputing or reconstructing missing modalities to improve multimodal model robustness.

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=3u2L0GVern](https://openreview.net/forum?id=3u2L0GVern)
