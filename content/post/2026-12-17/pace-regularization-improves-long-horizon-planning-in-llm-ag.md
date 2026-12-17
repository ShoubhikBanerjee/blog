---
title: "PACE Regularization Improves Long-Horizon Planning in LLM Agents"
slug: "pace-regularization-improves-long-horizon-planning-in-llm-agents"
description: "Long-horizon planning requires LLM agents to maintain interdependent decisions while revising plans based on new information. However, standard next-token prediction does not explicitly target how..."
date: 2026-12-17T22:13:15+05:30
tags: [LLM, AIPlanning, MachineLearning, Robotics]
categories: ["AI", "Artificial Intelligence", "Machine Learning", "Robotics"]
author: "Shoubhik Banerjee"
draft: false
---

# PACE Regularization Improves Long-Horizon Planning in LLM Agents

Long-horizon planning requires LLM agents to maintain interdependent decisions while revising plans based on new information. However, standard next-token prediction does not explicitly target how representations evolve across these successive decisions, where unnecessary directional changes can disrupt planning coherence.

## 🧩 How it works
To address this, researchers proposed Planning-Aware Curvature Regularization with Exemptions (PACE). This method balances the need for representation continuity with the necessity of plan adjustments by:

*   Penalizing directional changes across three consecutive action representations.
*   Utilizing curvature-guided planning imitation to soften penalties during potential transitions based on hidden-state changes and prediction uncertainty.
*   Implementing feedback-guided planning refinement where a process reward model exempts high-quality directional changes from the curvature penalty.

## ⚙️ Key details
In tests using DeepPlanning's Shopping and Travel tasks, PACE achieved an average success rate of 60.00% using a 27B-parameter backbone, outperforming both closed-source and larger open-weight models. Ablation studies confirmed that both the curvature regularization and the selective exemption mechanisms contribute to improved task success by encouraging coherent progression while preserving local turns during necessary revisions.

#LLM #AIPlanning #MachineLearning #Robotics

---

*Source: [PACE: Planning-aware curvature regularization with exemptions for long-horizon planning](https://arxiv.org/abs/2612.25724v1)*
*Source: [ADAPT-M: Adaptive Observation-Conditioned Priors for Multi-Task Robotic Manipulation](https://arxiv.org/abs/2612.25728v1)*
*Source: [Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos](https://arxiv.org/abs/2612.25745v1)*
*Source: [Rethinking High-Fidelity View Synthesis: Simple Homography Augmentation for Viewpoint-Robust VLAs](https://arxiv.org/abs/2612.25825v1)*
*Source: [LIBERO-Belt: Benchmarking Vision-Language-Action Models When the World Keeps Moving](https://arxiv.org/abs/2612.25945v1)*
*Source: [Demonstration-Free VLA Adaptation by Inferring Actions from Task-Agnostic Probing](https://arxiv.org/abs/2612.25949v1)*
