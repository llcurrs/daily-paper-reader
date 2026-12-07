---
title: "MAIL: Mixture of LoRA Experts for Adaptive Incomplete Multimodal Learning"
title_zh: MAIL：面向自适应不完整多模态学习的LoRA专家混合方法
authors: "Siqi Cai, Jingling Yuan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=caMnGCyONx"
tags: ["query:missing-mm"]
score: 9.0
evidence: 面向自适应不完整多模态学习的LoRA专家混合
tldr: 真实多模态应用中，设备故障、网络不稳或隐私限制常导致模态缺失。现有基于提示微调的方法存在两点不足：静态提示虽感知模态但对实例不变，忽略实例特性；提示复杂度随模态数增长而难以扩展。作者提出MAIL，设计基于LoRA的专家混合结构实现自适应不完整多模态学习。该方法在缺失模态场景下提升了适配能力与可扩展性，为不完整多模态学习提供了新范式。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 真实场景模态缺失频发，现有提示微调方法使用实例不变的静态提示且难以随模态数扩展。
method: 提出MAIL，用基于LoRA的专家混合结构实现实例自适应且可扩展的不完整多模态学习。
result: 在模态缺失场景下提升了模型适配能力与可扩展性，优于现有提示微调方法。
conclusion: 以LoRA专家混合替代静态提示，为不完整多模态学习提供了自适应且可扩展的方案。
---

## Abstract
In real-world multimodal applications, modality missing frequently arises due to device failures, network instability, or privacy concerns. Latest studies introduce prompt-based fine-tuning process to adapt models in such incomplete multimodel learning scenarios. However, these methods struggle from two aspects: (1) static prompts are modality-aware but instance-invariant, ignoring instance-specific characteristics. (2) the complexity of prompts are coupled with the number of modalities, hindering its scalability. Different from existing prompt-based methods, we propose \textbf{M}ixture of LoRA Experts for \textbf{A}daptive \textbf{I}ncomplete Multimodal \textbf{L}earning, named MAIL. Specifically, We design the LoRa-based Mixture of Experts and insert them into the pre-trained model to achieve adaptive incomplete multimodal learning. By training on datasets containing randomly missing modalities, MAIL can adaptively select a fixed combination of LoRA experts based on the current modality missingness and data unique characteristics. Accordingly, the parameter complexity depends only on a hyperparameter controlling the total number of experts, effectively decoupling it from the number of modalities. Extensive experimental comparisons with 11 baseline models on three real-world datasets demonstrate that MAIL can effectively handle incomplete modality problems compared to 11 baselines.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向自适应不完整多模态学习的LoRA专家混合。

### 2. 核心内容
真实多模态应用中，设备故障、网络不稳或隐私限制常导致模态缺失。现有基于提示微调的方法存在两点不足：静态提示虽感知模态但对实例不变，忽略实例特性；提示复杂度随模态数增长而难以扩展。作者提出MAIL，设计基于LoRA的专家混合结构实现自适应不完整多模态学习。该方法在缺失模态场景下提升了适配能力与可扩展性，为不完整多模态学习提供了新范式。

### 3. 对应检索需求
Methods for learning multimodal representations when one or more modalities are missing during training or inference.

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=caMnGCyONx](https://openreview.net/forum?id=caMnGCyONx)
