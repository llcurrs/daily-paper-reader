---
title: "BaryBind: Binding All Modalities via Multimodal Wasserstein Barycenter Space"
title_zh: BaryBind：通过多模态Wasserstein重心空间绑定所有模态
authors: "Xiaole Tang, Jiayi Xu, Xiang Gu, Yan Yang, Jian Sun"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=uXPvjLX3Qc"
tags: ["query:missing-mm"]
score: 4.0
evidence: 基于Wasserstein重心的多模态对齐但未涉及模态缺失
tldr: 针对现有多模态联合表示以单一模态为锚点、易继承模态偏差导致表示空间不均衡的问题，提出基于Wasserstein重心的模态无关绑定空间，通过几何对齐捕捉跨模态共享语义，使联合表示更均衡。但该工作未涉及模态缺失场景，与缺失模态学习仅弱相关。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有以单一模态为锚点的多模态对齐易继承模态偏差，导致联合表示空间不均衡。
method: 提出BaryBind，利用多模态Wasserstein重心构建模态无关的共享表示空间来绑定所有模态。
result: 实验表明所学联合表示更均衡，并更好捕捉跨模态共享语义。
conclusion: 该工作为多模态对齐提供几何新视角，但未涉及模态缺失问题。
---

## Abstract
Multimodal joint representation, which aligns multiple modalities in a shared latent space, has emerged as the foundation of recent multimodal understanding models. To scale beyond two modalities, existing models typically treat a specific modality  (e.g., text) as the anchor to bind other modalities via pairwise contrastive losses. However, the learned joint representation space tends to be sub-optimal and imbalanced, as the modality-specific anchor may inherit the modality bias and insufficiently capture the modality-agnostic semantics and holistic geometric structures within multimodal data. In this work, we are motivated by the intuition that multimodal representations arise from different shifts from an underlying modality-agnostic representation space. Based on this, we present **BaryBind**, a multimodal framework that aligns modalities in the multimodal Wasserstein barycenter (WB) space, which inherently models a modality-agnostic distribution by minimizing the average of Wasserstein distances to all modalities. We further construct a barycenter polytope, whose volume serves as a geometric metric for quantifying $n$-modality alignment.  This metric is integrated as a barycenter-anchored volumetric contrastive loss that contrasts the volumes of the $n$-dimensional polytopes, encouraging global alignment of non-anchor modalities to the barycenter while reducing inter-modality gaps. Extensive experiments show that BaryBind delivers more balanced zero-shot generalization performance in downstream tasks, e.g., cross-modal text/video retrieval and classification.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于Wasserstein重心的多模态对齐但未涉及模态缺失。

### 2. 核心内容
针对现有多模态联合表示以单一模态为锚点、易继承模态偏差导致表示空间不均衡的问题，提出基于Wasserstein重心的模态无关绑定空间，通过几何对齐捕捉跨模态共享语义，使联合表示更均衡。但该工作未涉及模态缺失场景，与缺失模态学习仅弱相关。

### 3. 对应检索需求
cross-modal alignment with missing modality data。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=uXPvjLX3Qc](https://openreview.net/forum?id=uXPvjLX3Qc)
