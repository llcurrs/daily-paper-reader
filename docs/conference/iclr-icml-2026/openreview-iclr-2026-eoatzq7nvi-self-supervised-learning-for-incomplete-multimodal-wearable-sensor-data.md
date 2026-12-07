---
title: Self-supervised Learning for Incomplete Multimodal Wearable Sensor Data
title_zh: 面向不完整多模态可穿戴传感器数据的自监督学习
authors: "Maxwell A Xu, Girish Narayanswamy, Kumar Ayush, Dimitris Spathis, Samuel Aaron Solomon, Shun Liao, Shyam A. Tailor, Ahmed Metwally, A. Ali Heydari, Yuwei Zhang, Jake Garrison, Samy Abdel-Ghaffar, Xuhai Xu, Ken Gu, Jacob Sunshine, Ming-Zher Poh, Yun Liu, Tim Althoff, Shrikanth Narayanan, Pushmeet Kohli, Yuzhe Yang, Mark Malhotra, Shwetak Patel, James Matthew Rehg, Xin Liu, Daniel McDuff"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=eOATzq7NvI"
tags: ["query:missing-mm"]
score: 9.0
evidence: 从不完整多模态传感器数据学习鲁棒表示
tldr: 可穿戴传感器数据常存在严重缺失，使面向该领域的基础模型训练面临挑战。本文提出自适应与继承掩码AIM，一种直接从缺失数据学习鲁棒表示的自监督方法，无需显式插补。基于AIM构建的AIM_FM在4000万小时碎片化多模态可穿戴数据上预训练，实验显示其随规模提升并在多样任务上取得更优表现。该工作为不完整多模态数据的基础模型预训练提供了有效方案。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 可穿戴传感器数据缺失严重，阻碍该领域通用基础模型的训练。
method: 提出自适应与继承掩码AIM，无需显式插补直接从缺失数据学习表示。
result: AIM_FM在四千万小时碎片化数据预训练后随规模提升且多任务表现更优。
conclusion: 为不完整多模态传感器数据的基础模型预训练提供了自监督方案。
---

## Abstract
Foundation models, a cornerstone of recent advancements in machine learning, have predominantly thrived on complete and well-structured data. However, wearable sensor data frequently suffers from significant missingness, posing a substantial challenge for the training of generalist models in this domain. This paper introduces Adaptive and Inherited Masking (AIM), a novel self-supervised learning (SSL) approach that learns robust representations directly from incomplete data without requiring explicit imputation. Leveraging AIM, we develop AIM_FM, a foundation model pre-trained on 40 million hours of fragmented multimodal wearable sensor data. We find that with AIM this model exhibits improved scaling and performance across a diverse range of tasks as compared to current state-of-the-art wearable-sensor foundation models trained on imputed data. Critically, AIM_FM maintains high performance even under targeted missingness scenarios (e.g., absent sensors, contiguous missingness). We will release our metabolic study dataset with reproducible training+evaluation code.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
从不完整多模态传感器数据学习鲁棒表示。

### 2. 核心内容
可穿戴传感器数据常存在严重缺失，使面向该领域的基础模型训练面临挑战。本文提出自适应与继承掩码AIM，一种直接从缺失数据学习鲁棒表示的自监督方法，无需显式插补。基于AIM构建的AIM_FM在4000万小时碎片化多模态可穿戴数据上预训练，实验显示其随规模提升并在多样任务上取得更优表现。该工作为不完整多模态数据的基础模型预训练提供了有效方案。

### 3. 对应检索需求
multimodal representation learning with incomplete modalities。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=eOATzq7NvI](https://openreview.net/forum?id=eOATzq7NvI)
