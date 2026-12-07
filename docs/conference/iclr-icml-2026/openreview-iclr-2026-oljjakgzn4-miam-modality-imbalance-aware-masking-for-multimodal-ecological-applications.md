---
title: "MIAM: Modality Imbalance-Aware Masking for Multimodal Ecological Applications"
title_zh: MIAM：面向多模态生态应用的模态失衡感知掩码
authors: "Robin Zbinden, Wesley Monteith-Finas, Gencer Sumbul, Nina van Tiel, Chiara Vanalli, Devis Tuia"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=oljjAkgZN4"
tags: ["query:missing-mm"]
score: 8.0
evidence: 面向不完整多模态数据的模态失衡感知掩码
tldr: 生态多模态应用常面临跨模态与模态内数据不完整的问题，如云遮挡导致卫星图像缺失。现有数据掩码策略多为静态掩码，难以充分探索输入组合空间，无法应对模态失衡。本文提出MIAM，即模态失衡感知掩码方法，动态选择输入子集以暴露模型于多样缺失模式。实验表明其提升了模型对缺失数据的鲁棒性并缓解模态失衡问题。该工作为不完整多模态学习提供了自适应掩码思路。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 生态多模态数据常不完整，静态掩码难应对模态失衡与缺失组合。
method: 提出模态失衡感知的动态掩码策略，探索多样输入子集组合。
result: 方法提升了模型对缺失数据的鲁棒性并缓解模态失衡。
conclusion: 为不完整多模态生态应用提供了自适应掩码的鲁棒学习方案。
---

## Abstract
Multimodal learning is crucial for ecological applications, which rely on heterogeneous data sources (e.g., satellite imagery, environmental time series, tabular predictors, bioacoustics) but often suffer from incomplete data across and within modalities (e.g., unavailable satellite image due to cloud cover, missing records in a time series). While data masking strategies have been used to improve robustness to missing data by exposing models to varying input subsets during training, existing approaches typically rely on static masking and inadequately explore the space of input combinations. As a result, they fail to address modality imbalance, a critical challenge in multimodal learning where dominant modalities hinder the optimization of others. To fill this gap, we introduce Modality Imbalance-Aware Masking (MIAM), a dynamic masking strategy that: (i) explores the full space of input combinations; (ii) prioritizes informative or challenging subsets; and (iii) adaptively increases the masking probability of dominant modalities based on their relative performance and learning dynamics. We evaluate MIAM on two key ecological datasets, GeoPlant and TaxaBench, with diverse modality configurations, and show that MIAM significantly improves robustness and predictive performance over previous masking strategies. In addition, MIAM supports fine-grained contribution analysis across and within modalities, revealing which variables, time segments, or image regions most strongly drive performance.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向不完整多模态数据的模态失衡感知掩码。

### 2. 核心内容
生态多模态应用常面临跨模态与模态内数据不完整的问题，如云遮挡导致卫星图像缺失。现有数据掩码策略多为静态掩码，难以充分探索输入组合空间，无法应对模态失衡。本文提出MIAM，即模态失衡感知掩码方法，动态选择输入子集以暴露模型于多样缺失模式。实验表明其提升了模型对缺失数据的鲁棒性并缓解模态失衡问题。该工作为不完整多模态学习提供了自适应掩码思路。

### 3. 对应检索需求
multimodal learning with incomplete modality observations。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=oljjAkgZN4](https://openreview.net/forum?id=oljjAkgZN4)
