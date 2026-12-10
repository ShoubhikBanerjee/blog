---
title: "Ordered CESE improves robustness in sparse visual expert adapters"
slug: "ordered-cese-improves-robustness-in-sparse-visual-expert-adapters"
description: "Researchers introduced Ordered Conditional Expert Set Evolution (Ordered CESE), a layerwise routing regularizer designed to enhance sparse visual expert adapters. The method conditions on..."
date: 2026-12-10T22:09:02+05:30
tags: [ComputerVision, MachineLearning, ExpertAdapters, ViT, Robustness]
categories: ["AI", "Computer Vision", "Machine Learning", "Deep Learning Architectures"]
author: "Shoubhik Banerjee"
draft: false
---

# Ordered CESE improves robustness in sparse visual expert adapters

Researchers introduced Ordered Conditional Expert Set Evolution (Ordered CESE), a layerwise routing regularizer designed to enhance sparse visual expert adapters. The method conditions on perturbation category to manage how label-preserving views are assigned to different experts, addressing the limitation that prediction consistency alone does not specify how much clean-view computation should be retained.

## 🧩 How it works

Ordered CESE operates by anchoring appearance views to the highest-ranked clean expert at each adapted block. The clean view supplies reference expert identities that are detached in the routing losses. The objective imposes specific bounds on probability mass depending on the type of perturbation:
*   **Degradation:** A lower bound is imposed on clean-set probability mass.
*   **Occlusion:** An upper bound is imposed on clean-set probability mass.
*   **Ordering:** Reference mass is softly ordered across these categories.

These constraints act on full router probabilities before hard top-$k$ selection and are combined with balancing computed separately within each layer.

## ⚙️ Key details

*   **Training vs. Inference:** The constraints apply only during training. Inference uses one image with the same architecture and active expert budget.
*   **Model Configuration:** The primary evaluation used ViT-B/16 on CIFAR-100.
*   **Performance:** In a five-seed comparison, Ordered CESE improved clean accuracy by 0.50 percentage points and mean accuracy over 95 CIFAR-100-C conditions by 0.96 points compared to matched multiview training.
*   **Analysis:** Routing analysis recorded changes in both reference mass and selected expert identities.
*   **Limitations:** Gains depend on expert budget and protocol. Follow-up tests established neither a uniquely preferred fixed order nor stable Tiny-ImageNet or held-out gains.

#ComputerVision #MachineLearning #ExpertAdapters #ViT #Robustness

---

*Source: [Perturbation-Prior Routing Regularization for Sparse Visual Expert Adapters](https://arxiv.org/abs/2612.14334v1)*
