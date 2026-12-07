---
title: "UrbanFusion: Stochastic Multimodal Fusion for Contrastive Learning of Robust Spatial Representations"
title_zh: UrbanFusion：面向稳健空间表示对比学习的随机多模态融合
authors: "Dominik J. Mühlematter, Lin Che, Ye Hong, Martin Raubal, Nina Wiedemann"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=hj6iaGDHB9"
tags: ["query:missing-mm"]
score: 5.0
evidence: 面向稳健空间表示的随机多模态融合
tldr: 城市现象预测需要整合多源地理数据，但现有通用空间模型支持的模态有限且缺乏融合能力。作者提出UrbanFusion，用模态专用编码器处理街景、遥感、地图和兴趣点等输入，并通过基于Transformer的随机多模态融合与对比学习构建稳健表示。实验显示其在空间表示任务上更稳健，其融合机制对不完整模态观测具有一定借鉴意义。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 城市空间预测需要多源数据融合，但现有通用空间模型模态支持有限且缺乏融合能力。
method: 提出UrbanFusion，用模态专用编码器和Transformer随机多模态融合结合对比学习构建空间表示。
result: 实验表明该模型能有效整合多源地理数据并提升空间表示的稳健性。
conclusion: 为多模态融合的稳健表示学习提供了可借鉴的随机融合框架。
---

## Abstract
Forecasting urban phenomena such as housing prices and public health indicators requires the effective integration of various geospatial data. Current methods primarily utilize task-specific models, while recent generic models for spatial representations often support only limited modalities and lack multimodal fusion capabilities. To overcome these challenges, we present UrbanFusion, a spatial representation model that features Stochastic Multimodal Fusion (SMF). The framework employs modality-specific encoders to process different types of inputs, including street view imagery, remote sensing data, cartographic maps, and points of interest (POIs) data. These multimodal inputs are integrated via a Transformer-based fusion module that learns unified representations. An extensive evaluation across 41 tasks in 56 cities worldwide demonstrates UrbanFusion’s strong generalization and predictive performance compared to state-of-the-art GeoAI models. Specifically, it 1) outperforms prior models on location-encoding, 2) allows multimodal input during inference, and 3) generalizes well to regions unseen during training. UrbanFusion can flexibly utilize any subset of available modalities for a given location during both pretraining and inference, enabling broad applicability across diverse data availability scenarios.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向稳健空间表示的随机多模态融合。

### 2. 核心内容
城市现象预测需要整合多源地理数据，但现有通用空间模型支持的模态有限且缺乏融合能力。作者提出UrbanFusion，用模态专用编码器处理街景、遥感、地图和兴趣点等输入，并通过基于Transformer的随机多模态融合与对比学习构建稳健表示。实验显示其在空间表示任务上更稳健，其融合机制对不完整模态观测具有一定借鉴意义。

### 3. 对应检索需求
Robust multimodal fusion and cross modal alignment under incomplete modality observations.

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=hj6iaGDHB9](https://openreview.net/forum?id=hj6iaGDHB9)
