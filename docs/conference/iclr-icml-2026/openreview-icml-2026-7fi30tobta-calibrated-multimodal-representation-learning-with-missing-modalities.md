---
title: Calibrated Multimodal Representation Learning with Missing Modalities
title_zh: 面向模态缺失的校准多模态表示学习
authors: "Xiaohao Liu, Xiaobo Xia, Jiaheng Wei, Shuo Yang, Xiu Su, See-Kiong Ng, Tat-Seng Chua"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/584e5c41c7a2869f0e5974c3eaf258737e73f9c5.pdf"
tags: ["query:missing-mm"]
score: 9.0
evidence: 缺失模态下的跨模态对齐校准
tldr: 现有多模态对齐要求实例具备全部模态，难以利用普遍存在的缺失模态数据。作者从锚点偏移视角给出理论分析，提出CalMRL校准缺失导致的不完整对齐，利用先验与模态间内在联系恢复更优表示。实验验证在缺失模态下表示更准确，为缺失模态下的多模态表示学习提供理论与方法支撑。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有多模态对齐要求实例具备全部模态，难以利用普遍存在的缺失模态数据。
method: 从锚点偏移视角给出理论分析，提出CalMRL校准缺失导致的不完整对齐。
result: 实验表明校准后表示更准确，能有效利用缺失模态数据。
conclusion: 为缺失模态下的多模态表示学习提供理论与方法基础。
---

## Abstract
Multimodal representation learning harmonizes distinct modalities by aligning them into a unified latent space. Recent research generalizes traditional cross-modal alignment to produce enhanced multimodal synergy but requires all modalities to be present for a common instance, making it challenging to utilize prevalent datasets with missing modalities. We provide theoretical insights into this issue from an \textit{anchor shift} perspective. Observed modalities are aligned with a local anchor that deviates from the optimal one when all modalities are present, resulting in an inevitable shift.
    To address this, we propose CalMRL to calibrate incomplete alignments caused by missing modalities. CalMRL leverages the priors and the inherent connections among modalities to model the imputation for the missing ones at the representation level. To resolve the optimization dilemma, we employ a bi-step learning method with the closed-form solution of the posterior distribution of shared latents. We validate its mitigation of anchor shift and convergence with theoretical guidance. By equipping the calibrated alignment with the existing advanced method, we offer new flexibility to absorb data with missing modalities, which is originally unattainable. Extensive experiments demonstrate the superiority of CalMRL. The code is released at https://github.com/Xiaohao-Liu/CalMRL.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
缺失模态下的跨模态对齐校准。

### 2. 核心内容
现有多模态对齐要求实例具备全部模态，难以利用普遍存在的缺失模态数据。作者从锚点偏移视角给出理论分析，提出CalMRL校准缺失导致的不完整对齐，利用先验与模态间内在联系恢复更优表示。实验验证在缺失模态下表示更准确，为缺失模态下的多模态表示学习提供理论与方法支撑。

### 3. 对应检索需求
cross-modal alignment with missing modality data。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=7fI30TOBtA](https://openreview.net/forum?id=7fI30TOBtA)
