---
title: Multimodal Classification via Total Correlation Maximization
title_zh: 基于总相关最大化的多模态分类
authors: "Feng Yu, Xiangyu Wu, Yang Yang, Jianfeng Lu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=MbQhdzAhSl"
tags: ["query:missing-mm"]
score: 4.0
evidence: 通过总相关最大化平衡模态贡献，与模态鲁棒性相关
tldr: 多模态联合学习常过拟合某些模态而忽视其他模态，导致性能甚至不如单模态学习。本文从信息论视角理论分析模态竞争，并提出通过最大化多模态特征间总相关的多模态分类方法，以平衡各模态贡献、缓解弱模态退化。实验表明该方法在多模态分类上取得有竞争力的结果。该工作关注模态竞争而非模态缺失，但与鲁棒多模态学习有一定关联。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 联合学习易过拟合部分模态而忽视其他模态，造成弱模态退化。
method: 从信息论分析模态竞争，提出最大化多模态特征总相关的方法。
result: 方法平衡了模态贡献并在多模态分类上取得有竞争力结果。
conclusion: 工作聚焦模态竞争问题，与缺失模态鲁棒学习仅弱相关。
---

## Abstract
Multimodal learning integrates data from diverse sensors to effectively harness information from different modalities. However, recent studies reveal that joint learning often overfits certain modalities while neglecting others, leading to performance inferior to that of unimodal learning. Although previous efforts have sought to balance modal contributions or combine joint and unimodal learning—thereby mitigating the degradation of weaker modalities with promising outcomes—few have examined the relationship between joint and unimodal learning from an information-theoretic perspective.
    In this paper, we theoretically analyze modality competition and propose a method for multimodal classification by maximizing the total correlation between multimodal features and labels. By maximizing this objective, our approach alleviates modality competition while capturing inter-modal interactions via feature alignment. Building on Mutual Information Neural Estimation (MINE), we introduce **T**otal **C**orrelation **N**eural **E**stimation (**TCNE**) to derive a lower bound for total correlation. Subsequently, we present TCMax, a hyperparameter-free loss function that maximizes total correlation through variational bound optimization. Extensive experiments demonstrate that TCMax outperforms state-of-the-art joint and unimodal learning approaches. Our code is available at https://anonymous.4open.science/r/TCMax_Experiments.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过总相关最大化平衡模态贡献，与模态鲁棒性相关。

### 2. 核心内容
多模态联合学习常过拟合某些模态而忽视其他模态，导致性能甚至不如单模态学习。本文从信息论视角理论分析模态竞争，并提出通过最大化多模态特征间总相关的多模态分类方法，以平衡各模态贡献、缓解弱模态退化。实验表明该方法在多模态分类上取得有竞争力的结果。该工作关注模态竞争而非模态缺失，但与鲁棒多模态学习有一定关联。

### 3. 对应检索需求
robust multimodal learning to missing or incomplete modalities。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=MbQhdzAhSl](https://openreview.net/forum?id=MbQhdzAhSl)
