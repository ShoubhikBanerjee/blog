---
title: "A curated list of papers on continual self-supervised learning"
slug: "a-curated-list-of-papers-on-continual-self-supervised-learning"
description: "A new resource collects papers where continual learning and self-supervised learning intersect. The compilation focuses on two specific approaches: continual self-supervised learning and continual..."
date: 2026-12-05T18:06:40+05:30
tags: [ContinualLearning, SelfSupervisedLearning, MachineLearning, PaperList, UnsupervisedLearning]
categories: ["AI", "Machine Learning", "Computer Vision", "NLP", "Research"]
image: "https://avatars.githubusercontent.com/u/12959227?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# A curated list of papers on continual self-supervised learning

A new resource collects papers where continual learning and self-supervised learning intersect. The compilation focuses on two specific approaches: continual self-supervised learning and continual learning with self-supervision.

## 🧩 Two main approaches

The evidence defines two distinct ways these concepts meet:

*   **Continual self-supervised (or unsupervised) learning (`Continual SSL`)**: The model learns from an unlabeled stream using only self-supervised or unsupervised objectives. It may build on an existing pretrained model. Labels are used strictly for evaluation, such as through a linear probe, kNN classifier, or downstream fine-tuning.
*   **Continual learning with self-supervision (`CL + SSL`)**: This involves supervised, semi-supervised, or few-shot continual learning that utilizes self-supervision to learn better representations or forget less. This is achieved through methods like an auxiliary self-supervised loss or self-supervised pre-training.

## 📚 Survey papers

The list separately tracks analysis papers and surveys that study these settings:

*   Lifelong Representations: A Survey on Continual Self-Supervised Learning for Vision Models
*   Unsupervised Continual Learning: A Review of Challenges, Techniques, and Evaluation Metrics
*   Towards Label-Efficient Incremental Learning: A Survey
*   Beyond Supervised Continual Learning: a Review

## 💡 Why it matters

Continual learning allows models to train on a sequence of tasks, domains, or changing data streams without forgetting previous knowledge. Self-supervised learning enables the model to learn representations from the data itself without human labels. This collection bridges these fields to address challenges in adaptive and label-efficient learning.

#ContinualLearning #SelfSupervisedLearning #MachineLearning #PaperList #UnsupervisedLearning

---

*Source: [jhairgallardo/awesome-continual-self-supervised-learning](https://github.com/jhairgallardo/awesome-continual-self-supervised-learning)*
