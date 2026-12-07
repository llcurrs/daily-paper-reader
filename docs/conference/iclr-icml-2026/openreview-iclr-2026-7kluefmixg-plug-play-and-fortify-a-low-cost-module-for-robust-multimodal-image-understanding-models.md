---
title: "Plug, Play, and Fortify: A Low-Cost Module for Robust Multimodal Image Understanding Models"
title_zh: 即插即用与加固：面向鲁棒多模态图像理解模型的低成本模块
authors: "Siqi Lu, Wanying XU, Yongbin Zheng, Wenting Luan, Peng Sun, Jianhang Yao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=7KluEfmiXG"
tags: ["query:missing-mm"]
score: 9.0
evidence: 低成本模块提升多模态模型对模态缺失的鲁棒性
tldr: 多模态模型在模态缺失时性能会急剧下降，作者认为其根源在于训练过程中模型对部分模态形成隐式偏好，导致其他模态欠优化。为此提出在频域中量化模态主导关系的频率比率度量，并据此设计一个即插即用的低成本模块来重新平衡各模态的学习。实验表明该模块能显著增强模型在缺失模态场景下的鲁棒性，为提升多模态图像理解模型的稳健性提供了简单高效的方案。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 模态缺失会使多模态模型性能急剧下降，作者发现其根源是模态间学习不均衡导致的隐式偏好。
method: 提出频率比率度量在频域量化模态偏好，并据此设计一个即插即用的低成本模块来重新平衡模态优化。
result: 该模块能有效缓解模态缺失带来的性能退化，提升多模态图像理解模型在缺失场景下的鲁棒性。
conclusion: 从频域视角诊断并纠正模态偏好，为低成本增强多模态模型鲁棒性提供了新思路。
---

## Abstract
Missing modalities present a fundamental challenge in multimodal models, often causing catastrophic performance degradation. Our observations suggest that this fragility stems from an imbalanced learning process, where the model develops an implicit preference for certain modalities, leading to the under-optimization of others. We propose a simple yet efficiency method to address this challenge. The central insight of our work is that the dominance relationship between modalities can be effectively discerned and quantified in the frequency domain. To leverage this principle, we first introduce a **F**requency **R**atio **M**etric (FRM) to quantify modality preference by analyzing features in the frequency domain. Guided by FRM, we then propose a **M**ultimodal **W**eight **A**llocation **M**odule, a plug-and-play component that dynamically re-balances the contribution of each branch during training, promoting a more holistic learning paradigm. Extensive experiments demonstrate that MWAM can be seamlessly integrated into diverse architectural backbones, such as those based on CNNs and ViTs. Furthermore, MWAM delivers consistent performance gains across a wide range of tasks and modality combinations. This advancement extends beyond merely optimizing the performance of the base model; it also manifests as further performance improvements to state-of-the-art methods addressing the missing modality problem.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
低成本模块提升多模态模型对模态缺失的鲁棒性。

### 2. 核心内容
多模态模型在模态缺失时性能会急剧下降，作者认为其根源在于训练过程中模型对部分模态形成隐式偏好，导致其他模态欠优化。为此提出在频域中量化模态主导关系的频率比率度量，并据此设计一个即插即用的低成本模块来重新平衡各模态的学习。实验表明该模块能显著增强模型在缺失模态场景下的鲁棒性，为提升多模态图像理解模型的稳健性提供了简单高效的方案。

### 3. 对应检索需求
robust multimodal learning to missing or incomplete modalities。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=7KluEfmiXG](https://openreview.net/forum?id=7KluEfmiXG)
