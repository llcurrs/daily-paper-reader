---
title: Towards Uniformity and Alignment for Multimodal Representation Learning
title_zh: 迈向多模态表示学习的均匀性与对齐
authors: "Wenzhe Yin, Pan Zhou, Zehao Xiao, Jie Liu, Shujian Yu, Jan-Jakob Sonke, Stratis Gavves"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/4a3361c98251861f9b3d909e3533dbac9254b2a4.pdf"
tags: ["query:missing-mm"]
score: 5.0
evidence: 为多模态表示学习解耦对齐与均匀性
tldr: 多模态表示学习旨在构建语义对齐的共享嵌入空间，但基于InfoNCE的目标存在内在冲突并造成模态间分布鸿沟。作者识别出对齐与均匀性冲突及多模态内部对齐冲突，并提出将有原则地解耦对齐与均匀性的方法以构建无冲突表示。实验表明该方法缓解了分布差距，为多模态表示学习提供了通用改进，可迁移到不完整模态表示场景。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: InfoNCE目标在多模态表示学习中引入对齐与均匀性冲突，导致模态间分布鸿沟。
method: 识别两类冲突并提出有原则地解耦对齐与均匀性的多模态表示学习方法。
result: 实验表明解耦策略缓解了模态间分布差距并提升了表示质量。
conclusion: 为构建无冲突的多模态共享嵌入空间提供了通用方法。
---

## Abstract
Multimodal representation learning aims to construct a shared embedding space in which heterogeneous modalities are semantically aligned. Despite strong empirical results, InfoNCE-based objectives introduce inherent conflicts that yield distribution gaps across modalities. In this work, we identify two conflicts in the multimodal regime, both exacerbated as the number of modalities increases: (i) an alignment–uniformity conflict, whereby the repulsion of uniformity undermines pairwise alignment, and (ii) an intra-alignment conflict, where aligning multiple modalities induces competing alignment directions. To address these issues, we propose a principled decoupling of alignment and uniformity for multimodal representations, providing a conflict-free recipe for multimodal learning that simultaneously supports discriminative and generative use cases without task-specific modules. We then provide a theoretical guarantee that our method acts as an efficient proxy for a global Hölder divergence over multiple modality distributions, and thus reduces the distribution gap among modalities. Extensive experiments on retrieval and UnCLIP-style generation demonstrate consistent gains.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
为多模态表示学习解耦对齐与均匀性。

### 2. 核心内容
多模态表示学习旨在构建语义对齐的共享嵌入空间，但基于InfoNCE的目标存在内在冲突并造成模态间分布鸿沟。作者识别出对齐与均匀性冲突及多模态内部对齐冲突，并提出将有原则地解耦对齐与均匀性的方法以构建无冲突表示。实验表明该方法缓解了分布差距，为多模态表示学习提供了通用改进，可迁移到不完整模态表示场景。

### 3. 对应检索需求
multimodal representation learning with incomplete modalities。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=im2Dw94HjX](https://openreview.net/forum?id=im2Dw94HjX)
