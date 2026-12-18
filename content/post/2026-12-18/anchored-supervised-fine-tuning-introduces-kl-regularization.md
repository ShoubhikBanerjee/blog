---
title: "Anchored Supervised Fine-Tuning Introduces KL Regularization for Stable Model Training"
slug: "anchored-supervised-fine-tuning-introduces-kl-regularization-for-stable-model-training"
description: "Anchored Supervised Fine-Tuning (ASFT) has been introduced as a principled, efficient post-training method for large language models, addressing limitations in existing fine-tuning techniques."
date: 2026-12-18T06:20:06+05:30
tags: [LLM, MachineLearning, FineTuning, ArtificialIntelligence]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Natural Language Processing"]
image: "https://avatars.githubusercontent.com/u/75229525?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Anchored Supervised Fine-Tuning Introduces KL Regularization for Stable Model Training

Anchored Supervised Fine-Tuning (ASFT) has been introduced as a principled, efficient post-training method for large language models, addressing limitations in existing fine-tuning techniques.

## 🔍 Overview
ASFT is a lightweight extension of Dynamic Fine-Tuning (DFT) that incorporates KL anchoring to improve training stability. It combines the efficiency of Supervised Fine-Tuning (SFT) with the generalization benefits of Reinforcement Learning (RL).

## 🧩 How it works
ASFT operates within the Reward-Weighted Regression (RWR) framework. While DFT is known to yield tighter RL lower bounds than SFT, it is prone to distributional drift. ASFT mitigates this by adding a KL divergence regularization term to prevent drift, retaining DFT’s advantages while ensuring controlled variance.

## ⚙️ Key details
| Method | Primary Limitation | Benefit of ASFT | 
| :--- | :--- | :--- | 
| SFT | Prone to memorization | Stronger RL initialization |
| RL | Costly and unstable | Maintains efficiency |
| DFT | Distributional drift | KL anchoring for stability |

*   Proven effectiveness across reasoning, medical, and code benchmarks.
*   Consistent performance across architectures including LLaMA-2, Qwen2.5, and Writer's 744B MoE agent model (Palmyra x6).
*   Verified through controlled experiments using Qwen3-0.6B/4B models.

## 🚀 Availability
*   ASFT has been merged into the LLaMA-Factory main branch (commit #10174) and is available in release v0.9.4.
*   A new `verl` branch is recommended over the main DeepSpeed-based branch due to the use of FSDP2, which provides better numerical stability for ASFT training compared to DeepSpeed.

#LLM #MachineLearning #FineTuning #ArtificialIntelligence

---

*Source: [zhuchichi56/ASFT](https://github.com/zhuchichi56/ASFT)*
