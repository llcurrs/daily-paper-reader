---
title: Towards Understanding Modality Interaction in Multimodal Language Models via Partial Information Decomposition
title_zh: 通过部分信息分解理解多模态语言模型中的模态交互
authors: "Wanlong Fang, Tianle Zhang, Wen Tao, Alvin Chan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/9f849873d2ae403546ca7a2afb83ff9391a8e0a3.pdf"
tags: ["query:missing-mm"]
score: 4.0
evidence: 用部分信息分解分析模态交互与干预敏感性
tldr: 多模态大模型的可信部署依赖于理解模态交互，但现有评估多停留在表示对齐与结果层面。作者引入部分信息分解作为决策层框架，将视觉与语言输入的独特、冗余和协同贡献分离。在视觉语言基准上发现推理类任务协同性高、知识类任务更依赖语言，并能预测模型对模态级干预的敏感性，为缺失模态鲁棒性评估提供分析工具。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态大模型的可靠部署需要深入理解模态间交互，而现有评估偏重表示对齐与结果指标。
method: 引入部分信息分解作为决策层框架，分离视觉与语言输入的独特、冗余与协同贡献。
result: 在视觉语言基准上揭示不同任务的模态使用模式，并能预测对模态级干预的敏感性。
conclusion: 为模态交互分析与缺失模态鲁棒性评估提供了新的分析框架。
---

## Abstract
Understanding modality interaction in multimodal large language models (MLLMs) is central to reliable deployment. We introduce Partial Information Decomposition (PID) as a decision-level framework that separates unique, redundant, and synergistic contributions of sensory and linguistic inputs, beyond representation alignment and outcome-based evaluation. Across vision--language benchmarks, PID reveals recurring modality-use profiles: reasoning and grounding-oriented tasks tend to exhibit high synergy, whereas expert and knowledge-oriented tasks show stronger language-unique reliance. These profiles generalize across model families and predict sensitivity to modality-level interventions. We further extend PID to tri-modal systems with Sensory PID, treating language as a control variable to decompose video--audio information gain. Applied to omni-modal models, Sensory PID reveals a sensory synergy bottleneck dominated by visual information even on audio--visual fusion tasks. Finally, PID-guided reweighting provides initial evidence for improving multimodal reasoning and grounding performance.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
用部分信息分解分析模态交互与干预敏感性。

### 2. 核心内容
多模态大模型的可信部署依赖于理解模态交互，但现有评估多停留在表示对齐与结果层面。作者引入部分信息分解作为决策层框架，将视觉与语言输入的独特、冗余和协同贡献分离。在视觉语言基准上发现推理类任务协同性高、知识类任务更依赖语言，并能预测模型对模态级干预的敏感性，为缺失模态鲁棒性评估提供分析工具。

### 3. 对应检索需求
Papers central to 帮我查找模态缺失学习的文章、最新方法, especially work that connects or combines: learning with missing modalities in multimodal datasets; multimodal learning with incomplete modality observations; cross-modal alignment with missing modality data; multimodal representation learning with incomplete modalities; robust multimodal learning to missing or incomplete modalities; Methods for learning multimodal representations when one or more modalities are missing during training or inference.; Approaches for imputing or reconstructing missing modalities to improve multimodal model robustness.; Robust multimodal fusion and cross modal alignment under incomplete modality observations.; Benchmarks and evaluation protocols for missing modality learning and incomplete multimodal data..

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=z7ivDFlnSC](https://openreview.net/forum?id=z7ivDFlnSC)
