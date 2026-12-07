---
title: "Rethinking Gating Mechanism in Sparse MoE: Handling Arbitrary Modality Inputs with Confidence-Guided Gate"
title_zh: 重新审视稀疏专家混合中的门控机制：以置信度引导门控处理任意模态输入
authors: "Liangwei Nathan Zheng, Wei Emma Zhang, Mingyu Guo, Olaf Maennel, Weitong Chen"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/975694ddfc89949d3b14f8870c448ece202560a1.pdf"
tags: ["query:missing-mm"]
score: 10.0
evidence: 用稀疏专家混合与两阶段填补处理模态缺失
tldr: 现实多模态场景常因采集错误或传感器故障导致模态缺失，现有稀疏专家混合模型缺乏应对缺失模态的能力而性能下降。作者提出ConfSMoE，重新设计门控机制并引入两阶段填补模块，借助专家意见与置信度引导在模态缺失时仍能稳健路由。实验表明该方法在缺失模态条件下缓解了性能退化并提升了泛化性，为基于专家架构的缺失模态学习提供了新思路。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现实多模态数据常因采集错误或传感器故障出现模态缺失，而现有稀疏专家混合模型难以应对。
method: 提出ConfSMoE，改进稀疏专家混合门控并加入两阶段填补模块，利用专家意见与置信度处理缺失模态。
result: 实验显示该方法在模态缺失场景下缓解了性能退化，并提升了模型泛化能力。
conclusion: 为基于专家架构的缺失模态学习提供了稳健的门控与填补方案。
---

## Abstract
Effectively managing missing modalities is a fundamental challenge in real-world multimodal learning scenarios, where data incompleteness often results from systematic collection errors or sensor failures. Sparse Mixture-of-Experts (SMoE) architectures have the potential to naturally handle multimodal data, with individual experts specializing in different modalities. However, existing SMoE approach often lacks proper ability to handle missing modality, leading to performance degradation and poor generalization in real-world applications. We propose ConfSMoE to introduce a two-stage imputation module to handle the missing modality problem for the SMoE architecture by taking the opinion of experts and reveal the insight of expert collapse from theoretical analysis with strong empirical evidence. Inspired by our theoretical analysis, ConfSMoE propose a novel expert gating mechanism by detaching the softmax routing score to task confidence score w.r.t ground truth signal. This naturally relieves expert collapse without introducing additional load balance loss function. We show that the insights of expert collapse aligns with other gating mechanism such as Gaussian and Laplacian gate. The proposed method is evaluated on four different real world dataset with three distinct experiment settings to conduct comprehensive analysis of ConfSMoE on resistance to missing modality and the impacts of proposed gating mechanism.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
用稀疏专家混合与两阶段填补处理模态缺失。

### 2. 核心内容
现实多模态场景常因采集错误或传感器故障导致模态缺失，现有稀疏专家混合模型缺乏应对缺失模态的能力而性能下降。作者提出ConfSMoE，重新设计门控机制并引入两阶段填补模块，借助专家意见与置信度引导在模态缺失时仍能稳健路由。实验表明该方法在缺失模态条件下缓解了性能退化并提升了泛化性，为基于专家架构的缺失模态学习提供了新思路。

### 3. 对应检索需求
learning with missing modalities in multimodal datasets。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=Xlte2USTiv](https://openreview.net/forum?id=Xlte2USTiv)
