---
title: "AnyMod-LLVE: Low-Light Video Enhancement with Modality-Agnostic Inference"
title_zh: AnyMod-LLVE：面向模态无关推理的低光照视频增强
authors: "Hangfeng Liang, Yutao Hu, Yanhan Hu, Xiaohan Wu, Wenqi Shao, Ying Fu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/d883cb1606b4029e3300d32fc21d68ad4fc25277.pdf"
tags: ["query:missing-mm"]
score: 8.0
evidence: 支持辅助模态缺失的模态无关推理
tldr: 低光照视频增强常借助事件流、红外等辅助模态提升效果，但现有方法假设推理时这些模态可用，现实场景中往往无法满足。作者提出AMNet统一多模态框架，支持模态无关的灵活推理，并设计空间-光谱双门控转换器来学习缺失辅助模态与主模态间的对应关系。该工作缓解了推理时辅助模态缺失的问题，为真实场景下的多模态视频增强提供了鲁棒方案。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态低光照增强依赖推理时辅助模态可用，而现实场景中辅助模态常无法获取。
method: 提出AMNet统一框架，用空间-光谱双门控转换器学习模态对应以支持模态无关推理。
result: 在辅助模态缺失时仍能保持增强性能，实现灵活的模态无关低光照视频增强。
conclusion: 通过模态对应转换缓解推理时模态缺失，为鲁棒多模态视频增强提供了可行路径。
---

## Abstract
Low-light video enhancement (LLVE) remains a challenging task due to severe information degradation under low-illumination conditions. Recent multimodal approaches have significantly improved enhancement performance by incorporating auxiliary modalities, such as event streams and infrared images. However, these methods typically assume the availability of these modalities at inference, which is often not feasible in real-world scenarios. To solve this problem, in this work, we propose AMNet, a unified multimodal framework for LLVE, to support flexible modality-agnostic inference, where auxiliary modalities may be unavailable. To address the issue of modality absence, we introduce a Spatial-Spectral Dual-Gated Translator that learns the correspondence between auxiliary modalities and RGB inputs, producing implicit auxiliary representations to support the robust enhancement. Additionally, to fully facilitate the learning of cross-modal correspondence, we conduct large-scale multimodal pretraining based on the RGB-only dataset with synthetic auxiliary modalities. Extensive experiments demonstrate that AMNet could handle arbitrary inference-time modality combinations and exhibits superior performance for LLVE under modality absence conditions. Code and models are available on the project page.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
支持辅助模态缺失的模态无关推理。

### 2. 核心内容
低光照视频增强常借助事件流、红外等辅助模态提升效果，但现有方法假设推理时这些模态可用，现实场景中往往无法满足。作者提出AMNet统一多模态框架，支持模态无关的灵活推理，并设计空间-光谱双门控转换器来学习缺失辅助模态与主模态间的对应关系。该工作缓解了推理时辅助模态缺失的问题，为真实场景下的多模态视频增强提供了鲁棒方案。

### 3. 对应检索需求
Methods for learning multimodal representations when one or more modalities are missing during training or inference.

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=vNKtSK8q8D](https://openreview.net/forum?id=vNKtSK8q8D)
