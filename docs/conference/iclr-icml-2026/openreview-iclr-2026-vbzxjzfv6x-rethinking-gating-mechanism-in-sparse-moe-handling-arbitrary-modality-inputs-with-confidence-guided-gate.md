---
title: "Rethinking Gating Mechanism in Sparse MoE: Handling Arbitrary Modality Inputs with Confidence-Guided Gate"
title_zh: 重思稀疏MoE中的门控机制：以置信引导门控处理任意模态输入
authors: "Liangwei Nathan Zheng, Wei Emma Zhang, Mingyu Guo, Miao Xu, Olaf Maennel, Weitong Chen"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=vBZXJzFV6x"
tags: ["query:missing-mm"]
score: 9.0
evidence: 面向任意缺失模态输入的置信引导门控与插补
tldr: 真实多模态场景中因采集错误或传感器故障常出现模态缺失，稀疏混合专家虽天然适配多模态，却缺乏处理缺失模态的能力，导致性能下降。本文重新审视门控机制，提出ConfSMoE，引入两阶段插补模块并借助专家意见与置信引导门控处理任意模态输入。实验表明该方法在模态缺失下缓解了性能退化并提升泛化。该工作为缺失模态下的鲁棒多模态学习提供了门控与插补结合的新方案。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有稀疏混合专家缺乏处理缺失模态能力，缺失时性能下降、泛化差。
method: 提出ConfSMoE，加入两阶段插补模块与置信引导门控处理任意模态输入。
result: 方法在缺失模态下缓解性能退化并提升泛化能力。
conclusion: 为缺失模态下的鲁棒多模态学习提供门控与插补结合方案。
---

## Abstract
Effectively managing missing modalities is a fundamental challenge in real-world multimodal learning scenarios, where data incompleteness often results from systematic collection errors or sensor failures. Sparse Mixture-of-Experts (SMoE) architectures have the potential to naturally handle multimodal data, with individual experts specializing in different modalities. However, existing SMoE approach often lacks proper ability to handle missing modality, leading to performance degradation and poor generalization in real-world applications. We propose ConfSMoE to introduce a two-stage imputation module to handle the missing modality problem for the SMoE architecture by taking the opinion of experts and reveal the insight of expert collapse from theoretical analysis with strong empirical evidence. Inspired by our theoretical analysis, ConfSMoE propose a novel expert gating mechanism by detaching the softmax routing score to task confidence score w.r.t ground truth signal. This naturally relieves expert collapse without introducing additional load balance loss function. We show that the insights of expert collapse aligns with other gating mechanism such as Gaussian and Laplacian gate. The proposed method is evaluated on four different real world dataset with three distinct experiment settings to conduct comprehensive analysis of ConfSMoE on resistance to missing modality and the impacts of proposed gating mechanism.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向任意缺失模态输入的置信引导门控与插补。

### 2. 核心内容
真实多模态场景中因采集错误或传感器故障常出现模态缺失，稀疏混合专家虽天然适配多模态，却缺乏处理缺失模态的能力，导致性能下降。本文重新审视门控机制，提出ConfSMoE，引入两阶段插补模块并借助专家意见与置信引导门控处理任意模态输入。实验表明该方法在模态缺失下缓解了性能退化并提升泛化。该工作为缺失模态下的鲁棒多模态学习提供了门控与插补结合的新方案。

### 3. 对应检索需求
Methods for learning multimodal representations when one or more modalities are missing during training or inference.

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=vBZXJzFV6x](https://openreview.net/forum?id=vBZXJzFV6x)
