---
title: "FedDUET: Bridging Modality Gaps with Decoupled Uncertainty-Enhanced Training"
title_zh: FedDUET：以解耦不确定性增强训练弥合模态鸿沟
authors: "Adiba Orzikulova, Jaehyun Kwak, Jaemin Shin, Yunqi Guo, Xiaomin Ouyang, Guoliang Xing, Sung-Ju Lee"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=8gLxqsb0pH"
tags: ["query:missing-mm"]
score: 8.0
evidence: 联邦多模态感知中的传感器丢失与模态异构
tldr: 联邦多模态健康感知面临样本级传感器丢失与客户端间模态异构的双重挑战，现有方法对缺失数据假设过于简化。作者提出FedDUET解耦不确定性增强训练，并建立现实问题建模与模拟框架。实验显示该方法能同时应对样本内不稳定与客户端间异构，为联邦场景下的缺失模态学习提供更现实的方案。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 联邦多模态健康感知面临样本级传感器丢失与客户端间模态异构的双重挑战。
method: 提出FedDUET解耦不确定性增强训练，并建立现实问题建模与模拟框架。
result: 实验显示方法能同时应对样本内不稳定与客户端间异构。
conclusion: 为联邦场景下的缺失模态学习提供更现实的解决方案。
---

## Abstract
Federated learning enables collaborative model training for multimodal health sensing while preserving data privacy. A critical challenge, however, is modality heterogeneity, which manifests along two axes: intra-client instability, caused by per-sample sensor dropouts, and inter-client heterogeneity, driven by differences in clients' sensor suites. Existing federated methods often rely on oversimplified assumptions about missing data and fail to capture these complex dynamics. We address this gap by introducing a realistic problem formulation and a principled simulation framework. Building on this foundation, we propose FedDUET (Decoupled Uncertainty-Enhanced Training), an approach designed to handle both axes of modality heterogeneity. To mitigate intra-client instability, FedDUET leverages an Uncertainty-as-Temperature (UT) loss to dynamically calibrate predictions based on data uncertainty. To manage inter-client heterogeneity, it employs a Decoupled Training (DT) strategy that specializes a private model head for each client's unique sensor suite while isolating the shared representation to preserve its generalizability. Across four real-world multimodal sensing datasets and diverse heterogeneity regimes, FedDUET achieves state-of-the-art performance. Our results highlight that explicitly modeling uncertainty and decoupling generalization from personalization are essential principles for making multimodal federated learning robust in real-world settings.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
联邦多模态感知中的传感器丢失与模态异构。

### 2. 核心内容
联邦多模态健康感知面临样本级传感器丢失与客户端间模态异构的双重挑战，现有方法对缺失数据假设过于简化。作者提出FedDUET解耦不确定性增强训练，并建立现实问题建模与模拟框架。实验显示该方法能同时应对样本内不稳定与客户端间异构，为联邦场景下的缺失模态学习提供更现实的方案。

### 3. 对应检索需求
robust multimodal learning to missing or incomplete modalities。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=8gLxqsb0pH](https://openreview.net/forum?id=8gLxqsb0pH)
