---
title: Inference-Time Dynamic Modality Selection for Incomplete Multimodal Classification
title_zh: 面向不完整多模态分类的推理时动态模态选择
authors: "Siyi Du, Xinzhe Luo, Declan O'regan, Chen Qin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=PWhDUWRVhM"
tags: ["query:missing-mm"]
score: 10.0
evidence: 面向不完整多模态数据的推理时动态模态选择
tldr: 多模态深度学习在实际部署中常受不完整数据困扰，现有方法要么丢弃缺失模态损失信息，要么盲目恢复引入噪声，形成丢弃与填补的两难。作者提出DyMo，一种推理时动态模态选择框架，通过新的选择算法自适应识别并整合可靠的恢复模态。实验表明其能更充分利用任务相关信息并提升不完整多模态分类性能，突破了传统丢弃或填补范式。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 现有不完整多模态方法在丢弃与恢复缺失模态之间陷入两难，难以兼顾信息保留与噪声抑制。
method: 提出DyMo推理时动态模态选择框架，用选择算法自适应识别并整合可靠的恢复模态。
result: 实验表明该方法能更充分挖掘任务相关信息并提升不完整多模态分类性能。
conclusion: 为缺失模态学习提供了超越丢弃或填补范式的动态选择思路。
---

## Abstract
Multimodal deep learning (MDL) has achieved remarkable success across various domains, yet its practical deployment is often hindered by incomplete multimodal data. Existing incomplete MDL methods either discard missing modalities, risking the loss of valuable task-relevant information, or recover them, potentially introducing irrelevant noise, leading to the discarding-imputation dilemma. To address this dilemma, in this paper, we propose DyMo, a new inference-time dynamic modality selection framework that adaptively identifies and integrates reliable recovered modalities, fully exploring task-relevant information beyond the conventional discard-or-impute paradigm. Central to DyMo is a novel selection algorithm that maximizes multimodal task-relevant information for each test sample. Since direct estimation of such information at test time is intractable due to the unknown data distribution, we theoretically establish a connection between information and the task loss, which we compute at inference time as a tractable proxy. Building on this, a novel principled reward function is proposed to guide modality selection. In addition, we design a flexible multimodal network architecture compatible with arbitrary modality combinations, alongside a tailored training strategy for robust representation learning. Extensive experiments on diverse natural and medical image datasets show that DyMo significantly outperforms state-of-the-art incomplete/dynamic MDL methods across various missing-data scenarios. Our code is available at https://github.com//siyi-wind/DyMo.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向不完整多模态数据的推理时动态模态选择。

### 2. 核心内容
多模态深度学习在实际部署中常受不完整数据困扰，现有方法要么丢弃缺失模态损失信息，要么盲目恢复引入噪声，形成丢弃与填补的两难。作者提出DyMo，一种推理时动态模态选择框架，通过新的选择算法自适应识别并整合可靠的恢复模态。实验表明其能更充分利用任务相关信息并提升不完整多模态分类性能，突破了传统丢弃或填补范式。

### 3. 对应检索需求
multimodal learning with incomplete modality observations。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=PWhDUWRVhM](https://openreview.net/forum?id=PWhDUWRVhM)
