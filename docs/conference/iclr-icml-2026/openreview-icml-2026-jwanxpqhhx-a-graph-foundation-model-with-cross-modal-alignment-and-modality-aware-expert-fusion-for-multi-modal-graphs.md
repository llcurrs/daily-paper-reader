---
title: A Graph Foundation Model with Cross-Modal  Alignment and Modality-Aware Expert Fusion for Multi-Modal Graphs
title_zh: 面向多模态图的跨模态对齐与模态感知专家融合图基础模型
authors: "Dongxiao He, Ankang Yang, Jitao Zhao, Di Jin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/1220cc25e8f45eb18528853ad03c1b4e428dfd8d.pdf"
tags: ["query:missing-mm"]
score: 4.0
evidence: 多模态图的跨模态对齐，但未聚焦模态缺失
tldr: 针对现有图基础模型多聚焦单模态图、缺少多模态图基础模型的问题，本文提出结合跨模态对齐与模态感知专家融合的多模态图基础模型框架。方法通过协同编码结构与文本、图像等多模态特征，并利用专家融合整合不同模态信息。实验表明该框架能更充分挖掘多模态语义、提升图基础模型的泛化能力。其贡献在于拓展了图基础模型至多模态场景，但并未专门处理模态缺失问题。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有多模态图基础模型探索有限，需协同编码结构与多模态特征以获取更丰富语义。
method: 提出融合跨模态对齐与模态感知专家融合的多模态图基础模型框架。
result: 该框架能整合多模态信息并提升图基础模型在多模态图上的表达能力。
conclusion: 工作将图基础模型拓展至多模态图，但未专门解决模态缺失问题。
---

## Abstract
Graph Foundation Models (GFMs) aim to learn universal patterns through large-scale pretraining on diverse graphs and generalize to open-world scenarios. While GFMs have garnered significant attention, existing works primarily focus on sigle-modal graphs. However, many real-world graphs are multimodal, consisting of structures alongside diverse features derived from modalities such as text and images. To date, exploration into Multimodal Graph Foundation Models (MGFMs) remains limited. Incorporating multimodal data provides a more comprehensive view, allowing models to learn richer semantics, thereby advancing GFMs. We are therefore motivated to explore MGFMs, where the core challenge lies in synergistically encoding structures and multimodal features to achieve effective cross-modal alignment and fusion. To this end, we propose a graph foundation model with Cross-modal Alignment and Modality-aware Expert fusion, CAME. Specifically, CAME first generates graph embeddings for each individual modality. We then introduce a multimodal multi-expert encoding mechanism, which includes a dimension-wise routing strategy to fuse multimodal information. Finally, we employ a cross-modal contrastive loss to train CAME, enabling the adaptive alignment and fusion across different modalities. Extensive experiments demonstrate the effectiveness of CAME across multiple tasks and diverse multimodal graph datasets.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
多模态图的跨模态对齐，但未聚焦模态缺失。

### 2. 核心内容
针对现有图基础模型多聚焦单模态图、缺少多模态图基础模型的问题，本文提出结合跨模态对齐与模态感知专家融合的多模态图基础模型框架。方法通过协同编码结构与文本、图像等多模态特征，并利用专家融合整合不同模态信息。实验表明该框架能更充分挖掘多模态语义、提升图基础模型的泛化能力。其贡献在于拓展了图基础模型至多模态场景，但并未专门处理模态缺失问题。

### 3. 对应检索需求
cross-modal alignment with missing modality data。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=jwAnxpqHHX](https://openreview.net/forum?id=jwAnxpqHHX)
