---
title: "CARE: Causal Intervention and Adversarial Learning for Robust Multimodal Intent Recognition"
title_zh: CARE：面向鲁棒多模态意图识别的因果干预与对抗学习
authors: "Haoyu Jiang, Xiaoliang Chen, Duoqian Miao, Xiaolin Qin, Xianyong Li, Yajun Du"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=6wLuhRh98p"
tags: ["query:missing-mm"]
score: 8.0
evidence: 因果干预与对抗学习提升模态缺失下的鲁棒性
tldr: 多模态意图识别在真实数据中常受虚假相关与模态缺失困扰，现有融合或对比对齐方法缺乏对因果结构的建模，鲁棒性有限。作者提出CARE框架，将缺失模态视为学习因果化表征的机会，采用反事实对抗表征增强与因果干预来抑制虚假相关。实验表明该方法提升了意图识别的泛化性与鲁棒性，为缺失模态下的稳健多模态学习提供了因果视角。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 多模态意图识别受虚假相关与模态缺失影响，现有方法缺乏因果建模导致鲁棒性不足。
method: 提出CARE框架，用因果干预与反事实对抗表征增强来学习因果化的鲁棒多模态表征。
result: 实验表明该方法能抑制虚假相关并提升在模态缺失情形下的泛化性与鲁棒性。
conclusion: 将缺失模态转化为因果表征学习机会，为鲁棒多模态意图识别提供了新范式。
---

## Abstract
Multimodal Intent Recognition (MIR) plays a key role in advancing human-computer interaction, yet its reliability is often challenged by spurious correlations and missing modalities in real-world data. Existing approaches, which mainly rely on complex fusion architectures or contrastive alignment, generally do not account for the underlying causal structures of multimodal signals, resulting in limited generalization and robustness. They typically treat missing modalities as a data issue addressed by passive imputation rather than an opportunity to learn deeper, causally-informed representations. To address these limitations, we propose the Counterfactual Adversarial Representation Enhancement (CARE) framework, which reframes MIR as a causal learning problem. CARE implements causal principles through two complementary modules: a counterfactual generation module that interprets modality completion as a causal intervention to capture shared, abstract concepts across modalities, and an adversarial de-confounding mechanism. The latter employs a Gradient Reversal Layer and a modality discriminator to remove the confounding effects of the modality combination, enforcing the learning of intervention-invariant representations. This dual approach ensures that the learned intent features are both robust to missing data and causally consistent. We evaluate CARE extensively on the MIntRec and the more challenging MIntRec2.0 datasets. Results show that CARE achieves state-of-the-art performance, surpassing the strongest baseline by up to 4.41% in WF1 and 12.03% in recall, while maintaining high robustness under various missing-modality scenarios. This work introduces a principled paradigm for building causally robust multimodal systems, providing a systematic way to mitigate confounding bias and improve generalization in complex, real-world interactive environments.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
因果干预与对抗学习提升模态缺失下的鲁棒性。

### 2. 核心内容
多模态意图识别在真实数据中常受虚假相关与模态缺失困扰，现有融合或对比对齐方法缺乏对因果结构的建模，鲁棒性有限。作者提出CARE框架，将缺失模态视为学习因果化表征的机会，采用反事实对抗表征增强与因果干预来抑制虚假相关。实验表明该方法提升了意图识别的泛化性与鲁棒性，为缺失模态下的稳健多模态学习提供了因果视角。

### 3. 对应检索需求
robust multimodal learning to missing or incomplete modalities。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=6wLuhRh98p](https://openreview.net/forum?id=6wLuhRh98p)
