---
title: "Addressing Missing and Noisy Modalities in One Solution: Unified Modality-Quality Framework for Low-quality Multimodal Data"
title_zh: 一揽子解决模态缺失与噪声：面向低质量多模态数据的统一模态质量框架
authors: Sijie Mai
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=Gswr20yWDq"
tags: ["query:missing-mm"]
score: 9.0
evidence: 统一框架联合处理模态缺失与噪声以提升鲁棒性
tldr: 真实场景的多模态数据常同时存在模态噪声与模态缺失，而以往工作往往分别处理二者，难以兼顾整体鲁棒性。作者将噪声与缺失统一视为低质量模态问题，提出统一模态质量框架UMQ，先通过排序引导训练获得带显式监督的质量估计器，再据此增强低质量表征。该方法在多模态情感计算任务上提升了模型鲁棒性，为低质量多模态数据提供了统一处理方案。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 现实多模态数据常同时存在噪声与缺失，以往方法分别处理二者，难以全面提升鲁棒性。
method: 将噪声与缺失统一视为低质量模态问题，提出UMQ框架并用排序引导训练的质量估计器增强表征。
result: 在多模态情感计算任务上验证该方法能有效提升模型在低质量数据下的鲁棒性与性能。
conclusion: 统一建模缺失与噪声为低质量模态，为真实场景多模态鲁棒学习提供了整合式解决思路。
---

## Abstract
Multimodal data encountered in real-world scenarios are typically of low quality, with noisy modalities and missing modalities being typical forms that severely hinder model performance and robustness. However, prior works often handle noisy and missing modalities separately. In contrast, we jointly address missing and noisy modalities to enhance model robustness in low-quality data scenarios. We regard both noisy and missing modalities as a unified low-quality modality problem, and propose a unified modality-quality (UMQ) framework to enhance low-quality representations for multimodal affective computing. Firstly, we train a quality estimator with explicit supervised signals via a rank-guided training strategy that compares the relative quality of different representations by adding a ranking constraint, avoiding training noise caused by inaccurate absolute quality labels. Then, a quality enhancer for each modality is constructed, which uses the sample-specific information provided by other modalities and the modality-specific information provided by the defined modality baseline representation to enhance the quality of unimodal representations. Finally, we propose a quality-aware mixture-of-experts module with particular routing mechanism to enable multiple modality-quality problems to be addressed more specifically. UMQ consistently outperforms state-of-the-art baselines on multiple datasets under the settings of complete, missing, and noisy modalities.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
统一框架联合处理模态缺失与噪声以提升鲁棒性。

### 2. 核心内容
真实场景的多模态数据常同时存在模态噪声与模态缺失，而以往工作往往分别处理二者，难以兼顾整体鲁棒性。作者将噪声与缺失统一视为低质量模态问题，提出统一模态质量框架UMQ，先通过排序引导训练获得带显式监督的质量估计器，再据此增强低质量表征。该方法在多模态情感计算任务上提升了模型鲁棒性，为低质量多模态数据提供了统一处理方案。

### 3. 对应检索需求
robust multimodal learning to missing or incomplete modalities。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=Gswr20yWDq](https://openreview.net/forum?id=Gswr20yWDq)
