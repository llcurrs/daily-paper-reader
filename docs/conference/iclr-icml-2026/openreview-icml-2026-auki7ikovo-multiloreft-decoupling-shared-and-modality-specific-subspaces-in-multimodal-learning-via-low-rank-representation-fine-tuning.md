---
title: "MultiLoReFT: Decoupling Shared and Modality-Specific Subspaces in Multimodal Learning via Low-Rank Representation Fine-Tuning"
title_zh: MultiLoReFT：通过低秩表示微调解耦多模态学习中的共享与模态专用子空间
authors: "Sana Tonekaboni, Viktoria Schuster, Caroline Uhler"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/48c7d5a27aaf8965cd2f726199ae457eca4fdd13.pdf"
tags: ["query:missing-mm"]
score: 4.0
evidence: 解耦共享与模态专用子空间的低秩微调
tldr: 真实感知与决策本质多模态，但训练多模态模型面临配对数据难以获取和共享/模态私有信息纠缠两大障碍。作者提出MultiLoReFT，将低秩适配扩展到多模态场景，通过低秩表示微调解耦共享子空间与模态专用子空间。实验表明该方法高效可扩展，在减少对大规模对齐配对数据依赖的同时提升了可解释性与可控性。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态训练受限于大规模对齐配对数据稀缺，且表示中共享与模态私有信息纠缠。
method: 提出MultiLoReFT，基于预训练单模态模型进行低秩表示微调以解耦共享与模态专用子空间。
result: 实验表明该方法高效可扩展，降低配对数据依赖并提升表示可解释性。
conclusion: 为数据受限条件下的多模态表示学习提供了高效微调方案。
---

## Abstract
Real-world perception and decision making are inherently multimodal, integrating complementary signals across modalities. However, training multimodal models faces two main obstacles. First, collecting large-scale, well-aligned paired multimodal datasets is often impractical, making end-to-end multimodal training difficult. Second, existing multimodal representations frequently entangle information shared across modalities with modality-specific information, hindering interpretability and control. We introduce MultiLoReFT, an efficient and scalable low-rank representation fine-tuning framework for multimodal learning with pretrained unimodal models. MultiLoReFT extends low-rank adaptation to the multimodal setting and learns interpretable projection subspaces that decouple shared and modality-specific information. Across simulated and real-world benchmarks, it produces representations that support multimodal prediction while explicitly revealing how shared and modality-specific information is distributed across modalities.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
解耦共享与模态专用子空间的低秩微调。

### 2. 核心内容
真实感知与决策本质多模态，但训练多模态模型面临配对数据难以获取和共享/模态私有信息纠缠两大障碍。作者提出MultiLoReFT，将低秩适配扩展到多模态场景，通过低秩表示微调解耦共享子空间与模态专用子空间。实验表明该方法高效可扩展，在减少对大规模对齐配对数据依赖的同时提升了可解释性与可控性。

### 3. 对应检索需求
multimodal representation learning with incomplete modalities。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=aUkI7iKovO](https://openreview.net/forum?id=aUkI7iKovO)
