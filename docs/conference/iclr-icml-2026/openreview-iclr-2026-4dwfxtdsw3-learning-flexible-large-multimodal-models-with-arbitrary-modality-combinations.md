---
title: Learning Flexible Large Multimodal Models with Arbitrary Modality Combinations
title_zh: 学习可处理任意模态组合的灵活大型多模态模型
authors: "Xinyu Zhao, Kangqi Ni, Jie Peng, Ang Li, Tianlong Chen"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=4DWFxTdsW3"
tags: ["query:missing-mm"]
score: 9.0
evidence: 通过为缺失输入生成表示使MLLM能处理模态缺失
tldr: 多模态大模型扩展到多种模态时面临全配对数据稀缺与计算开销随模态线性增长两大难题。论文让MLLM通过为缺失输入生成表示来直接处理模态缺失，并设计机制缓解多模态token数量膨胀问题。实验表明该方法能灵活应对任意模态组合，在缺失模态场景下保持有效理解能力。这为构建可扩展、可处理不完整模态输入的大型多模态模型提供了新思路。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 扩展MLLM到多模态时面临全配对数据稀缺与多模态token计算开销大的双重挑战。
method: 通过为缺失输入生成表示使MLLM处理模态缺失，并设计机制抑制模态增多带来的token线性增长。
result: 方法可灵活支持任意模态组合，在缺失模态输入下仍保持有效跨模态理解。
conclusion: 为构建可扩展且能处理不完整模态输入的大型多模态模型提供了可行方案。
---

## Abstract
Multimodal Large Language Models (MLLMs) show strong potential for cross-modal understanding by integrating powerful language models with multimodal encoders. However, extending MLLMs to handle a diverse range of modalities introduces two critical and intertwined challenges: (1) the reliance on fully paired multimodal data, often scarce or costly to acquire across all modalities, and (2) the computational inefficiency from processing numerous modality tokens and requiring substantial model updates for each new modality. To address these challenges, we enable MLLMs to handle missing modalities by generating representations for absent inputs. Furthermore, recognizing that an increasing number of modalities leads to linearly scaling token counts and that lengthy generated sequences can hinder performance, we employ a dual-stage compression mechanism. It first reduces the number of tokens per modality and then condenses information from multiple modalities into a single, compact token sequence. This culminates in Flex-M$^3$, a novel MLLM framework designed for flexible and efficient learning across arbitrary combinations of modalities. Experiments across diverse multimodal benchmarks and backbones demonstrate that Flex-M$^3$ robustly handles varied modality inputs and scales efficiently. Notably, Flex-M
 outperforms its counterpart trained on only full-modality data, with consistent improvements of {2.29%, 3.15%, 11.01%} on multimodal reasoning tasks {NExT-QA, MUSIC-AVQA, SQA3D}. Moreover, Flex-M$^3$ model demonstrates superior robustness during inference, even when a high proportion of modalities are missing from the input samples, showcasing its capacity for complex, data-scarce multimodal applications. Codes are provided in the supplement material.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过为缺失输入生成表示使MLLM能处理模态缺失。

### 2. 核心内容
多模态大模型扩展到多种模态时面临全配对数据稀缺与计算开销随模态线性增长两大难题。论文让MLLM通过为缺失输入生成表示来直接处理模态缺失，并设计机制缓解多模态token数量膨胀问题。实验表明该方法能灵活应对任意模态组合，在缺失模态场景下保持有效理解能力。这为构建可扩展、可处理不完整模态输入的大型多模态模型提供了新思路。

### 3. 对应检索需求
Approaches for imputing or reconstructing missing modalities to improve multimodal model robustness.

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=4DWFxTdsW3](https://openreview.net/forum?id=4DWFxTdsW3)
