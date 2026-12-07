---
title: "RAG4DMC: Retrieval-Augmented Generation for Data-Level Modality Completion"
title_zh: RAG4DMC：面向数据级模态补全的检索增强生成
authors: "Ningxin He, Yongheng Deng, Sheng Yue, Yongjian Fu, Zhangzehui, Tiegang Gao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=6LA7KDjNsy"
tags: ["query:missing-mm"]
score: 9.0
evidence: 用检索增强生成重建缺失模态
tldr: 多模态数据集普遍存在模态缺失，缺失模态补全旨在由已有模态重建缺失数据以充分利用多模态信息。直接应用预训练生成模型效果不佳，微调又受限于完整样本少、接口受限与成本高。本文提出RAG4DMC，一种数据级缺失模态补全的检索增强生成框架，利用数据内完整样本与外部公开数据构建双知识库。实验表明其能有效重建缺失模态、提升多模态数据可用性。该工作为缺失模态补全提供了检索增强的新思路。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态数据常缺失模态，直接生成或微调补全存在样本少与成本高等问题。
method: 提出检索增强生成框架，用数据内与外部双知识库补全缺失模态。
result: 框架能有效重建缺失模态并提升多模态数据利用与模型鲁棒性。
conclusion: 为数据级缺失模态补全提供了检索增强生成的可行方案。
---

## Abstract
Multi-modal datasets are critical for a wide range of applications, but in practice, they often suffer from missing modalities. This motivates the task of Missing Modality Completion (MMC), which aims to reconstruct missing modalities from the available ones to fully exploit multi-modal data. While pre-trained generative models offer a natural solution, directly applying them to domain-specific MMC is often ineffective, and fine-tuning suffers from limitations like limited complete samples, restricted API access, and high cost. To address these issues, we propose RAG4DMC, a retrieval-augmented generation framework for data-level MMC. RAG4DMC builds a dual knowledge base from complete in-dataset samples and external public datasets, enhanced with feature alignment and clustering-based filtering to mitigate modality and domain shifts. A multi-modal fusion retrieval mechanism combining intra-modal retrieval with cross-modal fusion then provides relevant context to guide generation, followed by a candidate selection mechanism for coherent completion. Extensive experiments on general and domain-specific datasets demonstrate that our method produces more accurate and semantically coherent missing-modality completions, resulting in substantial improvements in downstream image–text retrieval and image captioning tasks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
用检索增强生成重建缺失模态。

### 2. 核心内容
多模态数据集普遍存在模态缺失，缺失模态补全旨在由已有模态重建缺失数据以充分利用多模态信息。直接应用预训练生成模型效果不佳，微调又受限于完整样本少、接口受限与成本高。本文提出RAG4DMC，一种数据级缺失模态补全的检索增强生成框架，利用数据内完整样本与外部公开数据构建双知识库。实验表明其能有效重建缺失模态、提升多模态数据可用性。该工作为缺失模态补全提供了检索增强的新思路。

### 3. 对应检索需求
Approaches for imputing or reconstructing missing modalities to improve multimodal model robustness.

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=6LA7KDjNsy](https://openreview.net/forum?id=6LA7KDjNsy)
