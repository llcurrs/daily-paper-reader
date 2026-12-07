---
title: Multimodal Fusion via Self-Consistent Task-Gradient Fields
title_zh: 基于自洽任务梯度场的多模态融合
authors: "Jiayu Xiong, Jing Wang, Jun Xue, Wanlong Wang, Jianlong Kwan, Xiaosen Lyu, Zhouqiang Jiang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/b23c2cc549475d574b0a448f95583061870bbb7e.pdf"
tags: ["query:missing-mm"]
score: 6.0
evidence: 借助自洽梯度场实现对不完整输入的鲁棒融合
tldr: 现有多模态融合易纠缠表示，使特征提取器对不完整输入脆弱，而辅助损失又引入优化冲突。作者提出自洽场自编码器SCFAE，为各模态配置小自编码器，依据自洽场原则平衡任务学习与特征组织并最小化互信息。实验表明融合对不完整输入更鲁棒且减少优化冲突，为鲁棒多模态融合提供新路径。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有多模态融合易纠缠表示，使特征提取器对不完整输入脆弱。
method: 提出自洽场自编码器SCFAE，为各模态配置小自编码器以平衡任务学习与特征组织。
result: 实验显示方法对不完整输入更鲁棒且减少优化冲突。
conclusion: 为鲁棒多模态融合与不完整输入处理提供新路径。
---

## Abstract
Multimodal learning aims to preserve as much task-related information as possible from different inputs. However, current fusion designs often distort the feedback loop to feature extractors. Aggressively merging modalities entangles their representations, making the feature extractors fragile to incomplete inputs. Meanwhile, attempting to separate features via auxiliary losses frequently introduces optimization conflicts that distract from the primary task. We propose the Self-Consistent Field Autoencoder (SCFAE) to provide a better path for task gradients. Our method follows the self-consistent field principle to balance task learning with feature organization, thereby minimizing mutual information. We use small autoencoders for each modality to keep information intact. The task loss acts as a driving force to select predictive features. The reconstruction loss acts as a constraint to separate these features into independent subspaces. These dual objectives operate through complementary feature subspaces, thereby mitigating optimization interference. We evaluate SCFAE on audio-visual-text, audio-visual, and image-video benchmarks. Results show that SCFAE handles missing data and unequal input sizes more robustly via a simple structure. Gradient analysis confirms that SCFAE avoids conflicts and maintains stable training dynamics.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
借助自洽梯度场实现对不完整输入的鲁棒融合。

### 2. 核心内容
现有多模态融合易纠缠表示，使特征提取器对不完整输入脆弱，而辅助损失又引入优化冲突。作者提出自洽场自编码器SCFAE，为各模态配置小自编码器，依据自洽场原则平衡任务学习与特征组织并最小化互信息。实验表明融合对不完整输入更鲁棒且减少优化冲突，为鲁棒多模态融合提供新路径。

### 3. 对应检索需求
Robust multimodal fusion and cross modal alignment under incomplete modality observations.

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=KDJf0EyawI](https://openreview.net/forum?id=KDJf0EyawI)
