---
title: "Better Together: Leveraging Unpaired Multimodal Data for Stronger Unimodal Models"
title_zh: 合则更强：利用非配对多模态数据增强单模态模型
authors: "Sharut Gupta, Shobhita Sundaram, Chenyu Wang, Stefanie Jegelka, Phillip Isola"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=5OIgg5YkC3"
tags: ["query:missing-mm"]
score: 5.0
evidence: 利用非配对多模态数据的模态无关训练
tldr: 传统多模态学习依赖大规模配对数据，限制了实际应用。作者提出UML，一种模态无关的训练范式，让单一模型交替处理不同模态输入并共享参数，从而利用非配对多模态数据增强目标模态的表示学习。实验表明该方法能在缺少完整配对的情况下提升单模态模型性能，为不完整配对/模态观测下的学习提供了新途径。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态学习严重依赖大规模配对数据，配对数据稀缺限制了模型训练。
method: 提出UML模态无关训练范式，让共享参数的单模型交替处理不同模态的非配对数据。
result: 实验表明利用非配对多模态数据可有效提升目标单模态模型的表示性能。
conclusion: 为数据配对不完整条件下的多模态学习提供了可行范式。
---

## Abstract
Traditional multimodal learners find unified representations for tasks like visual question answering, but rely heavily on large paired datasets. However, an overlooked yet potentially powerful question is: can one leverage auxiliary $\textit{unpaired}$ multimodal data to directly enhance representation learning in a $\textit{target}$ modality? We introduce $\textbf{UML}$: $\textbf{U}$npaired $\textbf{M}$ultimodal $\textbf{L}$earner, a modality-agnostic training paradigm in which a single model alternately processes inputs from different modalities while sharing parameters across them. This design exploits the assumption that different modalities are projections of a shared underlying reality, allowing the model to benefit from cross-modal structure without requiring explicit pairs. Theoretically, under linear data-generating assumptions, we show that unpaired auxiliary data can yield representations strictly more informative about the world than unimodal training. Empirically, we show that incorporating unpaired data that share underlying semantic information from auxiliary modalities—such as text, audio, or images—consistently improves downstream performance across diverse unimodal targets such as image and audio. Our project page: https://unpaired-multimodal.github.io/

---

## 论文详细总结（自动生成）

### 1. 检索相关性
利用非配对多模态数据的模态无关训练。

### 2. 核心内容
传统多模态学习依赖大规模配对数据，限制了实际应用。作者提出UML，一种模态无关的训练范式，让单一模型交替处理不同模态输入并共享参数，从而利用非配对多模态数据增强目标模态的表示学习。实验表明该方法能在缺少完整配对的情况下提升单模态模型性能，为不完整配对/模态观测下的学习提供了新途径。

### 3. 对应检索需求
Methods for learning multimodal representations when one or more modalities are missing during training or inference.

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=5OIgg5YkC3](https://openreview.net/forum?id=5OIgg5YkC3)
