---
title: "ALMEA: Active Learning-Enhanced Multimodal Entity Alignment with Semantic Modality Imputation"
title_zh: ALMEA：融合语义模态插补的主动学习增强多模态实体对齐
authors: "Xizhe Zhang, Meng-Fen Chiang, Jingfeng Zhang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=iitxXWqODX"
tags: ["query:missing-mm"]
score: 8.0
evidence: 面向实体对齐缺失模态的语义模态插补
tldr: 多模态知识图谱实体对齐常受模态缺失与跨源语义不一致困扰，在种子对有限的低资源场景下鲁棒性尤差。本文提出ALMEA框架，融合语义校准与主动学习，并引入语义模态插补来合成缺失模态信息以增强对齐。方法通过主动选择高价值样本降低标注需求，提升对齐效果。该工作为缺失模态下的多模态实体对齐提供了兼顾插补与主动学习的解决思路。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 多模态实体对齐面临模态缺失与语义不一致，低资源下鲁棒性不足。
method: 提出ALMEA，结合语义校准、语义模态插补与主动学习提升对齐。
result: 框架在种子对有限场景下增强了对齐的鲁棒性与效果。
conclusion: 为缺失模态的多模态实体对齐提供插补与主动学习结合的方案。
---

## Abstract
Multimodal knowledge graphs (MMKGs) offer enriched knowledge representation by integrating structural, visual, and textual information from heterogeneous sources. However, existing multimodal entity alignment (MMEA) approaches face significant challenges due to missing modalities and semantic inconsistencies across sources. These limitations compromise alignment robustness, especially in low-resource scenarios with limited seed pairs (i.e., manually annotated aligned entities as supervision).

To bridge the gap, we propose **Active Learning for Multimodal Entity Alignment with Semantic Imputation (ALMEA)**, a MMEA framework that integrates semantic calibration and active learning to improve alignment. Specifically, ALMEA synthesizes embeddings for missing modalities and refines semantic representations to address inconsistencies across MMKGs. This approach iteratively selects optimal candidate pairs within the learnable budget through active learning strategies, thereby acquiring richer modal information in low-resource scenarios.

On the benchmark MMKG dataset, experimental results indicate that ALMEA consistently outperforms state-of-the-art baseline models under the low-resource scenario, achieving average improvements of **5.16% in Mean Reciprocal Rank (MRR)** and **5.57% in Hits at Top-1 (Hits@1)**.

Our anonymized code is available at [github.com/RTX4090123/ALMEA](https://github.com/RTX4090123/ALMEA).

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向实体对齐缺失模态的语义模态插补。

### 2. 核心内容
多模态知识图谱实体对齐常受模态缺失与跨源语义不一致困扰，在种子对有限的低资源场景下鲁棒性尤差。本文提出ALMEA框架，融合语义校准与主动学习，并引入语义模态插补来合成缺失模态信息以增强对齐。方法通过主动选择高价值样本降低标注需求，提升对齐效果。该工作为缺失模态下的多模态实体对齐提供了兼顾插补与主动学习的解决思路。

### 3. 对应检索需求
Approaches for imputing or reconstructing missing modalities to improve multimodal model robustness.

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=iitxXWqODX](https://openreview.net/forum?id=iitxXWqODX)
