---
title: "CLIP完全指南"
date: 2026-03-07T20:38:15+08:00
lastmod: 2026-03-07T22:40:16+08:00
url: "/2026/03/07/CLIP完全指南/"
categories: ["计算机视觉"]
tags: ["多模态基础", "计算机视觉"]
math: true
draft: false
---

## 背景

CLIP（Contrastive Language-Image Pre-training）是OpenAI在2021年提出的一种多模态模型，它能够将图像和文本进行对比学习，从而学习到图像和文本之间的关联，同时，将图像和文本映射到了相似的空间当中去，这也对之后的多模态大模型的性能优化提出了新的思路。

## 对比学习

对比学习是一种无监督学习的方法，它的目标是通过对比不同样本之间的特征差异来学习到样本的表示。CLIP的训练目标是InfoNCE loss，具体来说，一张图片和其对应的caption是正样例，而该图片和其他对应的caption是负样例；同样的，一个caption和其对应的图片是正样例，而该caption和其他对应的图片是负样例。

给定一个batch，里面有 \(N\) 对图文样本： \(\{(I_1,T_1),(I_2,T_2),\ldots,(I_N,T_N)\}\)，每个样本都有一个唯一的ID \(i\)，\(I_i\) 是一张图片，\(T_i\) 是对应的caption。

## 参考文献

1. [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/pdf/2103.00020)

2. [Data or Language Supervision: What Makes CLIP Better than DINO?](https://arxiv.org/pdf/2510.11835)
