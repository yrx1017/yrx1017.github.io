---
title: 'Counting Symbols on Technical Drawings: A Benchmark and Verified Rewards for MLLMs'
authors:
- Junxian Li
- me
- Zhenhua Xu
author_notes:
- 共同第一作者
- 共同第一作者
- ''
date: '2026-11-22'
publishDate: '2026-11-22'
publication_types:
- article
publication:
  name: arXiv
  short_name: arXiv 2026
summary: CountDrawBench 评测多模态模型在技术图纸中清点符号的能力，并通过代码核验计数结果和目标位置，提升模型的计数准确率。
featured: true
tags:
- Multimodal LLMs
- Technical Drawings
- Reinforcement Learning
links:
- type: pdf
  url: https://arxiv.org/pdf/2611.29309
- type: custom
  name: arXiv
  url: https://arxiv.org/abs/2611.29309
image:
  alt_text: CountDrawBench 从四类技术图纸构建符号计数问题和评测数据的流程
  preview_only: true
venue_label: arXiv 2026
status_label: 预印本
paper_id: countdrawbench
weight: 4
publication_date: '2026/11/22'
arxiv_id: '2611.29309'
---

## 论文简介

CountDrawBench 评测多模态大语言模型在建筑平面图、电路图、机械图纸和分子结构图中清点符号的能力。数据集包含 1,574 个问题，其中 722 个带有实例级标注。我们提出的 Code-Verified RL 通过代码核验计数结果和目标位置，并检查局部放大后的计数与整图计数是否一致，将这些信号用于强化学习。

![CountDrawBench 数据来源、标注构建、问题设计和评测流程](featured.png)

**arXiv 2026 · 预印本**

[阅读论文](https://arxiv.org/abs/2611.29309) · [下载 PDF](https://arxiv.org/pdf/2611.29309)
