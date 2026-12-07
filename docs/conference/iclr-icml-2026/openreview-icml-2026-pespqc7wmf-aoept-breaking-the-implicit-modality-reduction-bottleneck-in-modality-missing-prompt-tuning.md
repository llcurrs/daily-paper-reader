---
title: "AOEPT: Breaking the Implicit Modality-Reduction Bottleneck in Modality-Missing Prompt Tuning"
title_zh: AOEPT：突破模态缺失提示微调中的隐式模态缩减瓶颈
authors: "Jian Lang, Rongpei Hong, Ting Zhong, Fan Zhou"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/2088e51fd74b8d08a6a737786100f97bd2eecb7a.pdf"
tags: ["query:missing-mm"]
score: 9.0
evidence: 面向模态缺失的多模态Transformer提示微调
tldr: 真实部署中多模态系统常面临一个或多个模态缺失，现有基于提示微调的方法受限于隐式模态缩减瓶颈。本文提出AOEPT，采用模态上下文感知的提示范式，突破仅依赖观测模态的局限，恢复缺失模态的潜在信息。实验表明该方法在模态缺失场景下提升多模态Transformer推理能力，为缺失模态学习提供新思路。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有多模态提示微调在模态缺失时受隐式模态缩减瓶颈限制。
method: 提出模态上下文感知的提示范式，恢复缺失模态的潜在信息源。
result: 在模态缺失场景下提升多模态Transformer的推理范围与性能。
conclusion: 为模态缺失提示微调提供突破瓶颈的新方法。
---

## Abstract
Deploying multimodal systems in real-world environments often entails handling modality-missing scenarios, where one or more modalities are unavailable. While recent studies address this challenge for the general Multimodal Transformer (MT) architecture via prompt tuning, we identify a fundamental limitation in these methods: the Implicit Modality-Reduction bottleneck. By conditioning prompts solely on the observed modalities, they inadvertently restrict the reasoning scope of MTs to the modality-reduced subspace, cutting off access to the latent information sources of the missing modalities. To overcome this limitation, we propose AOEPT, which pioneers a novel modal-contextualized prompting fashion. Specifically, we introduce lightweight Modal-Contextualized Prompts (MCPs) that distill global modality-wise priors from training data, serving as latent repositories of the information sources for missing modalities. Conditioned on the remaining modalities, these MCPs are instantiated into instance-aware prompts that selectively augment missing-modality information for each sample, thereby restoring the reasoning scope of MTs beyond the observed-modality-only subspace. Experiments across various multimodal benchmarks and backbones confirm the strong performance of AOEPT, with minimal computational overhead.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向模态缺失的多模态Transformer提示微调。

### 2. 核心内容
真实部署中多模态系统常面临一个或多个模态缺失，现有基于提示微调的方法受限于隐式模态缩减瓶颈。本文提出AOEPT，采用模态上下文感知的提示范式，突破仅依赖观测模态的局限，恢复缺失模态的潜在信息。实验表明该方法在模态缺失场景下提升多模态Transformer推理能力，为缺失模态学习提供新思路。

### 3. 对应检索需求
Methods for learning multimodal representations when one or more modalities are missing during training or inference.

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=PesPQc7WMF](https://openreview.net/forum?id=PesPQc7WMF)
