---
title: "CareBench: A Comprehensive Benchmark for Accuracy, Robustness, and Fairness in Multimodal Fusion of EHR and Chest X-Rays"
title_zh: CareBench：面向电子健康记录与胸部X光多模态融合的准确性、鲁棒性与公平性综合基准
authors: "Kejing Yin, Haizhou Xu, Wenfang Yao, Chen Liu, Cheung Yui Haang, Zijie Chen, William K. Cheung, Jing Qin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=EsIeSG8Hbv"
tags: ["query:missing-mm"]
score: 9.0
evidence: 评估多模态融合中模态缺失鲁棒性的基准
tldr: 针对多模态临床模型因模态缺失与公平性问题难以落地，本文提出CareBench基准。它基于MIMIC队列构建开源数据管线与统一建模框架，覆盖单模态与多模态方法，并设计超越准确率的严格评估协议。分析显示多模态融合在模态齐全时提升准确率，同时揭示鲁棒性与公平性差异，为缺失模态学习提供标准化评测。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 多模态临床模型因模态缺失和公平性顾虑难以转化应用，缺乏统一评测。
method: 构建基于MIMIC的开源数据管线、统一建模框架与超越准确率的评估协议。
result: 实验显示模态齐全时融合提升准确率，并暴露鲁棒性与公平性差异。
conclusion: 为缺失模态下的多模态融合提供标准化基准与全面评测协议。
---

## Abstract
Machine learning holds great promise for advancing clinical decision support, yet multimodal models remain difficult to translate due to missing modalities and fairness concerns. We present CareBench, a comprehensive benchmark for evaluating accuracy, robustness, and fairness in multimodal fusion of Electronic Health Records (EHR) and chest X-rays (CXR), built on standardized cohorts from MIMIC-IV and MIMIC-CXR. CareBench provides an open-source data pipeline, a unified modeling framework spanning unimodal and multimodal methods, and a rigorous evaluation protocol that extends beyond predictive accuracy. Our analyses reveal several important findings: multimodal fusion improves accuracy when modalities are complete, but benefits shrink under realistic missingness unless architectures are explicitly designed to handle partial inputs; performance varies across tasks, metrics, and architectures, with robustness emerging as a design-dependent property; and multimodality can exacerbate fairness disparities, particularly across admission types and age groups. By establishing the first benchmark that jointly evaluates accuracy, robustness, and fairness for clinical multimodal learning, CareBench lays the foundation for developing methods that are not only accurate but also reliable and equitable in real-world healthcare settings.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
评估多模态融合中模态缺失鲁棒性的基准。

### 2. 核心内容
针对多模态临床模型因模态缺失与公平性问题难以落地，本文提出CareBench基准。它基于MIMIC队列构建开源数据管线与统一建模框架，覆盖单模态与多模态方法，并设计超越准确率的严格评估协议。分析显示多模态融合在模态齐全时提升准确率，同时揭示鲁棒性与公平性差异，为缺失模态学习提供标准化评测。

### 3. 对应检索需求
Benchmarks and evaluation protocols for missing modality learning and incomplete multimodal data.

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=EsIeSG8Hbv](https://openreview.net/forum?id=EsIeSG8Hbv)
