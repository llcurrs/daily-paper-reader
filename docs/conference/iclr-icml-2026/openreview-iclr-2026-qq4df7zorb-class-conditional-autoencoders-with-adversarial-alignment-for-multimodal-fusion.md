---
title: Class-Conditional Autoencoders with Adversarial Alignment for Multimodal Fusion
title_zh: 面向多模态融合的类别条件自编码器与对抗对齐
authors: "Zhang Han, Xingwen Zhao, Hui Li"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=Qq4dF7Zorb"
tags: ["query:missing-mm"]
score: 8.0
evidence: "可证明鲁棒的多模态融合，50%模态缺失下鲁棒性提升8.4%"
tldr: "针对大规模多模态Transformer计算开销大且缺乏理论保证的问题，论文提出DEF+AAF方法，将判别性嵌入与基于Wasserstein重心的对抗对齐相结合，并给出更紧的泛化界。在情感识别与翻译任务上，该方法以更少参数和更低计算量达到Transformer基线水平，且在50%模态缺失下鲁棒性提升8.4%。结果表明类别条件方差收缩与对抗对齐能有效提升不完整模态下的融合鲁棒性。"
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 大规模多模态Transformer计算成本高且缺乏理论支撑，且在模态缺失时鲁棒性不足。
method: 提出DEF+AAF，结合判别性嵌入与基于Wasserstein重心对齐的对抗对齐，并提供泛化界证明。
result: "在情感识别与翻译任务上以2.4倍更少参数匹配基线，50%模态缺失下鲁棒性提升8.4%。"
conclusion: 类别条件方差收缩加对抗对齐可实现可证明鲁棒且高效的多模态融合。
---

## Abstract
Large-scale multimodal transformers excel at cross-modal reasoning but incur prohibitive computational costs and lack theoretical grounding. We propose **DEF+AAF**, combining *Discriminative Embedding (DEF)* with *Adversarial Alignment (AAF)* to achieve provably robust multimodal fusion. We prove that class-conditional variance contraction + Wasserstein barycenter alignment provides a tighter generalization bound (**Theorem 3**) than standard contrastive methods, reducing expected error by $O(\sqrt{M/N})$ where $M$ is modality count. On emotion recognition (IEMOCAP, MOSEI) and translation (Multi30k, How2), DEF+AAF matches transformer baselines at 2.4× fewer parameters and 1.6× lower FLOPs, with +8.4% robustness gain under 50% missing modalities.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
可证明鲁棒的多模态融合，50%模态缺失下鲁棒性提升8.4%。

### 2. 核心内容
针对大规模多模态Transformer计算开销大且缺乏理论保证的问题，论文提出DEF+AAF方法，将判别性嵌入与基于Wasserstein重心的对抗对齐相结合，并给出更紧的泛化界。在情感识别与翻译任务上，该方法以更少参数和更低计算量达到Transformer基线水平，且在50%模态缺失下鲁棒性提升8.4%。结果表明类别条件方差收缩与对抗对齐能有效提升不完整模态下的融合鲁棒性。

### 3. 对应检索需求
Robust multimodal fusion and cross modal alignment under incomplete modality observations.

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=Qq4dF7Zorb](https://openreview.net/forum?id=Qq4dF7Zorb)
