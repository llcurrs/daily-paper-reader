---
title: "LIMSSR: LLM-Driven Sequence-to-Score Reasoning under Training-Time Incomplete Multimodal Observations"
title_zh: LIMSSR：训练时模态观测不完整下的LLM驱动序列到分数推理
authors: "Huangbiao Xu, Huanqi Wu, Xiao Ke, Yuxin Peng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/323638a4dafc642dff817d306f46b79287c50017.pdf"
tags: ["query:missing-mm"]
score: 9.0
evidence: 训练时观测不完整下的缺失模态学习
tldr: 现有多模态缺失学习方法通常假设训练时模态完整，以便提供重建监督或跨模态先验，难以应对训练时即缺失的情形。作者提出LIMSSR，将问题重构为条件序列推理任务，借助大语言模型的语义推理能力通过提示引导完成推理。实验验证其在训练时观测不完整的严苛设定下仍然有效，拓展了更现实的缺失模态学习设定。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有多模态缺失学习假设训练时模态完整，难以应对训练时即缺失的情形。
method: 提出LIMSSR，将问题重构为条件序列推理，借助大语言模型提示引导进行推理。
result: 实验验证在训练时观测不完整场景下方法仍然有效。
conclusion: 拓展了更现实的训练时缺失模态学习设定。
---

## Abstract
Real-world multimodal learning is often hindered by missing modalities. While Incomplete Multimodal Learning (IML) has gained traction, existing methods typically rely on the unrealistic assumption of full-modal availability during training to provide reconstruction supervision or cross-modal priors. This paper tackles the more challenging setting of IML under training-time incomplete observations, which precludes reliance on a "God's eye view" of complete data. We propose LIMSSR (LLM-Driven Incomplete Multimodal Sequence-to-Score Reasoning), a framework that reformulates this challenge as a conditional sequence reasoning task. LIMSSR leverages the semantic reasoning capabilities of Large Language Models via Prompt-Guided Context-Aware Modality Imputation and Multidimensional Representation Fusion to infer latent semantics from available contexts without direct reconstruction. To mitigate hallucinations, we introduce a Mask-Aware Dual-Path Aggregation to dynamically calibrate inference uncertainty. Extensive experiments on three Action Quality Assessment datasets demonstrate that LIMSSR significantly outperforms state-of-the-art baselines without relying on complete training data, establishing a new paradigm for data-efficient multimodal learning. Code is available at https://github.com/XuHuangbiao/LIMSSR.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
训练时观测不完整下的缺失模态学习。

### 2. 核心内容
现有多模态缺失学习方法通常假设训练时模态完整，以便提供重建监督或跨模态先验，难以应对训练时即缺失的情形。作者提出LIMSSR，将问题重构为条件序列推理任务，借助大语言模型的语义推理能力通过提示引导完成推理。实验验证其在训练时观测不完整的严苛设定下仍然有效，拓展了更现实的缺失模态学习设定。

### 3. 对应检索需求
Methods for learning multimodal representations when one or more modalities are missing during training or inference.

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=0RLF7Sj2Fg](https://openreview.net/forum?id=0RLF7Sj2Fg)
