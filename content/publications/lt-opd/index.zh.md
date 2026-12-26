---
title: 'Fewer Tokens, More Self-Teaching: On-Policy Self-Distillation for Extreme Visual Token Reduction'
authors:
- Junxian Li
- me
- Tianao Zhang
- Tiange Xu
- Weisheng Dong
- Yulun Zhang
author_notes:
- 共同第一作者
- 共同第一作者
- ''
- ''
- ''
- ''
date: '2026-09-26'
publishDate: '2026-09-26'
publication_types:
- paper-conference
publication:
  name: International Conference on Learning Representations
  short_name: ICLR 2027
summary: LT-OPD 通过同策略自蒸馏逐步缩减视觉词元预算，让模型在只保留少量视觉词元时也能理解图像。
featured: true
tags:
- Multimodal LLMs
- Visual Token Reduction
- On-Policy Distillation
links:
- type: pdf
  url: https://arxiv.org/pdf/2609.32353
- type: custom
  name: arXiv
  url: https://arxiv.org/abs/2609.32353
- type: custom
  name: 代码
  url: https://github.com/yrx1017/LT-OPD
image:
  alt_text: LT-OPD 框架，展示低词元预算的学生模型、使用全部视觉词元的教师模型和逐步压缩的训练过程
  preview_only: true
venue_label: ICLR 2027
status_label: 已录用
paper_id: lt-opd
weight: 5
publication_date: '2027'
arxiv_id: '2609.32353'
---

## 论文简介

当多模态大语言模型只能保留极少的视觉词元时，如何维持它对图像的理解能力？LT-OPD 采用同策略自蒸馏，让学生模型在压缩后的视觉输入下生成回答，再由看到完整图像的同一模型为每一步提供监督。训练中逐步缩减词元预算，帮助模型适应越来越少的视觉信息。

![LT-OPD 的教师模型、学生模型和渐进式视觉词元压缩流程](featured.png)

**ICLR 2027 · 已录用**

[阅读论文](https://arxiv.org/abs/2609.32353) · [下载 PDF](https://arxiv.org/pdf/2609.32353) · [代码](https://github.com/yrx1017/LT-OPD)
