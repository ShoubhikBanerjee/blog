---
title: "InSpire Improves VLA Generalization with Directional Pre-Questioning"
slug: "inspire-improves-vla-generalization-with-directional-pre-questioning"
description: "InSpire, a plugin for vision-language-action (VLA) models, improves generalization by adding a directional question to autoregressive VLAs. Accepted to ICRA 2026, the method boosts performance on..."
date: 2026-12-07T22:12:04+05:30
tags: [VLA, Robotics, ICRA, InSpire, MachineLearning]
categories: ["AI", "Machine Learning", "Robotics", "Computer Vision", "Natural Language Processing"]
image: "https://avatars.githubusercontent.com/u/55539960?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# InSpire Improves VLA Generalization with Directional Pre-Questioning

InSpire, a plugin for vision-language-action (VLA) models, improves generalization by adding a directional question to autoregressive VLAs. Accepted to ICRA 2026, the method boosts performance on LIBERO and CALVIN benchmarks without requiring additional data or model changes.

## 🧩 How it works
Existing VLAs often learn spurious correlations between task-irrelevant visual features and actions, which limits their generalization. InSpire addresses this by redirecting the model's attention to task-relevant factors through a specific mechanism:
*   Prepend a directional question to the language instruction.
*   Constrain the answer to seven spatial directions: `right`, `left`, `up`, `down`, `front`, `back`, `grasped`.
*   Align both the direction answer and the predicted action with the ground truth.

Attention maps indicate that the policy shifts focus away from background cues and toward the manipulated object.

## ⚙️ Key details
InSpire is designed as a plug-in for autoregressive VLAs. It requires no extra data, no extra large model, and no change to the deployment interface. The backbone of the model remains unchanged.

| Metric | Improvement |
| :--- | :--- |
| LIBERO seen tasks | +6.2% |
| LIBERO unseen tasks | +10% |
| CALVIN ABC→D success rate | Improved |

## 🚀 Availability
*   The updated paper is available on arXiv.
*   Code has been released.
*   CALVIN evaluation results are available.
*   All paired demos, including unseen tasks, are on the project page.

#VLA #Robotics #ICRA #InSpire #MachineLearning

---

*Source: [Koorye/Inspire](https://github.com/Koorye/Inspire)*
