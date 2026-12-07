---
title: Multi-modal Data Mixtures for Vision-Language Model Training
title_zh: 面向视觉语言模型训练的多模态数据配比
authors: "Wanyun Xie, Francesco Tonin, Volkan Cevher"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=vk16mWMGXz"
tags: ["query:missing-mm"]
score: 6.0
evidence: 在视觉语言模型数据配比中处理缺失模态领域
tldr: 视觉语言模型训练依赖多模态数据配比，但现有做法需昂贵人工调参。本文提出MMix框架，将数据配比建模为模态感知的对齐最大化问题，通过对偶解与模态间耦合变量导出对齐分数，并能处理含缺失模态的领域以整合纯语言数据。在0.5B与7B模型上，MMix以极小计算代价提升多基准准确率并接近专家调优效果。该工作为含缺失模态的多模态训练数据配比提供了自动方案。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 视觉语言模型多模态数据配比依赖人工调参，且需处理缺失模态领域。
method: 将配比建模为模态感知对齐最大化，用对偶解处理缺失模态领域。
result: MMix以低计算代价提升多基准准确率并接近专家调优。
conclusion: 为含缺失模态的多模态训练数据自动配比提供了原则性框架。
---

## Abstract
Vision-Language models (VLMs) are typically trained on a diverse set of multi-modal domains, yet current practices rely on costly manual tuning. This paper introduces MMix, a principled framework for automatically determining multi-modal data mixtures for VLM training. We formulate this task as a modality-aware alignment maximization over domains, deriving multi-modal alignment scores from the dual solution through inter-modal coupling variables. Our method is crucially designed to handle domains with missing modalities, allowing for the systematic integration of language-only domains. In experiments on both 0.5B and 7B VLMs, MMix boosts accuracies on diverse evaluation benchmarks with marginal computational cost. Remarkably, it matches the expert-tuned performance 1.28$\times$ faster in image-text tuning and extends to more complex multi-modal video scenarios outperforming uniform weights performance with only 33\% steps.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
在视觉语言模型数据配比中处理缺失模态领域。

### 2. 核心内容
视觉语言模型训练依赖多模态数据配比，但现有做法需昂贵人工调参。本文提出MMix框架，将数据配比建模为模态感知的对齐最大化问题，通过对偶解与模态间耦合变量导出对齐分数，并能处理含缺失模态的领域以整合纯语言数据。在0.5B与7B模型上，MMix以极小计算代价提升多基准准确率并接近专家调优效果。该工作为含缺失模态的多模态训练数据配比提供了自动方案。

### 3. 对应检索需求
learning with missing modalities in multimodal datasets。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=vk16mWMGXz](https://openreview.net/forum?id=vk16mWMGXz)
