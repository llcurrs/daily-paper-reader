---
title: Disentanglement of Variations with Multimodal Generative Modeling
title_zh: 基于多模态生成建模的变化解耦
authors: "Yijie Zhang, Yiyang Shen, Weiran Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=DcHGEcqdFf"
tags: ["query:missing-mm"]
score: 4.0
evidence: 用于稳健表示的信息解耦多模态变分自编码器
tldr: 多模态数据普遍存在，学习稳健表示对生成质量与下游任务至关重要，但现有生成模型在似然模型不足的困难数据上解耦效果欠佳。作者提出信息解耦多模态VAE，通过跨视图互信息最大化等互信息正则显式分离共享与模态私有信息。实验表明其在困难数据集上提升了表示与生成质量，其生成式重建思路对缺失模态填补具有潜在借鉴意义。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态生成模型在困难数据上难以有效解耦共享信息与模态私有信息。
method: 提出IDMVAE，用互信息正则（含跨视图互信息最大化）显式分离共享与模态私有变量。
result: 实验表明该方法在挑战性数据集上提升了表示稳健性与生成质量。
conclusion: 为多模态解耦表示与生成式重建提供了可借鉴的正则化思路。
---

## Abstract
Multimodal data are prevalent across various domains, and learning robust representations of such data is paramount to enhancing generation quality and downstream task performance. To handle heterogeneity and interconnections among different modalities, recent multimodal generative models extract shared and private (modality-specific) information with two separate variables. Despite attempts to enforce disentanglement between these two variables, these methods struggle with challenging datasets where the likelihood model is insufficient. In this paper, we propose Information-Disentangled Multimodal VAE (IDMVAE) to explicitly address this issue, with rigorous mutual information-based regularizations, including cross-view mutual information maximization for extracting shared variables, and a cycle-consistency style loss for redundancy removal using generative augmentations. We further introduce diffusion models to improve the capacity of latent priors. These newly proposed components are complementary to each other. Compared to existing approaches, IDMVAE shows a clean separation between shared and private information, demonstrating superior generation quality and semantic coherence on challenging datasets.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
用于稳健表示的信息解耦多模态变分自编码器。

### 2. 核心内容
多模态数据普遍存在，学习稳健表示对生成质量与下游任务至关重要，但现有生成模型在似然模型不足的困难数据上解耦效果欠佳。作者提出信息解耦多模态VAE，通过跨视图互信息最大化等互信息正则显式分离共享与模态私有信息。实验表明其在困难数据集上提升了表示与生成质量，其生成式重建思路对缺失模态填补具有潜在借鉴意义。

### 3. 对应检索需求
multimodal representation learning with incomplete modalities。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=DcHGEcqdFf](https://openreview.net/forum?id=DcHGEcqdFf)
