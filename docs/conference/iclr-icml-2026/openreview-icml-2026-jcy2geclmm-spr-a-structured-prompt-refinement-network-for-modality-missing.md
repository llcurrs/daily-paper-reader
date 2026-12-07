---
title: "SPR: A Structured Prompt Refinement Network for Modality Missing"
title_zh: SPR：面向模态缺失的结构化提示精炼网络
authors: "Hao Chen, Diwei Su, Zhuo Wang, Zuwang He, Menglu Chen, Xiuxing Li, Xia Wu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/ed699874023546b9b34287ef4037686277063b77.pdf"
tags: ["query:missing-mm"]
score: 9.0
evidence: 面向模态缺失的结构化提示精炼网络
tldr: 提示学习已成为应对模态缺失的主流范式，但现有方法忽略了提示向量的内部结构信息，导致在多样缺失场景下引导冻结主干模型的效果受限。作者提出结构化提示精炼网络SPR，通过全局交互融合模块捕捉提示层间双向交互，并用局部特征精炼模块将相邻提示向量组织成语义单元。实验显示该方法在多种模态缺失情形下均能提升性能，为提示学习处理缺失模态提供了更精细的结构化方案。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有提示学习方法忽略提示向量内部结构，在多样模态缺失场景下引导冻结主干模型效果有限。
method: 提出结构化提示精炼网络，用全局交互融合与局部特征精炼模块优化提示向量的内部结构。
result: 在多种模态缺失场景下提升了模型性能，缓解了提示引导不一致导致的次优适配问题。
conclusion: 通过结构化提示精炼增强了提示学习应对模态缺失的能力，为缺失模态适配提供了新方法。
---

## Abstract
Prompt learning has recently emerged as a dominant paradigm to tackle the missing modalities challenge. However, existing methods often overlook the internal structural information of prompt vectors, limiting performance in guiding frozen backbone models under diverse missing modality scenarios. To address this, we propose a Structured Prompt Refining (SPR) network that refines the internal structure of prompt vectors across multiple dimensions: (1) a Global Interaction Fusion Module captures bidirectional interactions across prompt layers, thereby mitigating sub-optimal adaptation from inconsistent guidance under missing modalities, (2) a Local Feature Refinement Module structures adjacent prompt vectors into coherent semantic units, leveraging local contextual relationships to maintain semantic integrity during modality absence, and (3) a Channel Feature Selection Module uses point-wise gating to adaptively suppress noise and enhance critical channels based on the specific missing modality. Using only 0.8% trainable parameters, SPR achieves significant improvements on three mainstream multimodal classification datasets. Notably, it surpasses state-of-the-art by 3.8% in F1-Macro on the MM-IMDB dataset, even at a 90% modality missing rate. Extensive experiments and in-depth ablations validate SPR's effectiveness and robustness under various missing conditions.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向模态缺失的结构化提示精炼网络。

### 2. 核心内容
提示学习已成为应对模态缺失的主流范式，但现有方法忽略了提示向量的内部结构信息，导致在多样缺失场景下引导冻结主干模型的效果受限。作者提出结构化提示精炼网络SPR，通过全局交互融合模块捕捉提示层间双向交互，并用局部特征精炼模块将相邻提示向量组织成语义单元。实验显示该方法在多种模态缺失情形下均能提升性能，为提示学习处理缺失模态提供了更精细的结构化方案。

### 3. 对应检索需求
Methods for learning multimodal representations when one or more modalities are missing during training or inference.

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=Jcy2geCLmM](https://openreview.net/forum?id=Jcy2geCLmM)
