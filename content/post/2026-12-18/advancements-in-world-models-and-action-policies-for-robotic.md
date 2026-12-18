---
title: "Advancements in World Models and Action Policies for Robotics and Vision"
slug: "advancements-in-world-models-and-action-policies-for-robotics-and-vision"
description: "Recent developments in artificial intelligence feature multiple new frameworks and methodologies addressing challenges in latent world models, robotic manipulation, and video-based activity..."
date: 2026-12-18T22:09:11+05:30
tags: [WorldModels, Robotics, ComputerVision, ReinforcementLearning]
categories: ["AI", "Machine Learning", "Robotics", "Computer Vision"]
author: "Shoubhik Banerjee"
draft: false
---

# Advancements in World Models and Action Policies for Robotics and Vision

Recent developments in artificial intelligence feature multiple new frameworks and methodologies addressing challenges in latent world models, robotic manipulation, and video-based activity recognition.

## 🧩 How it works

- TICK introduces a label-free reinforcement learning framework that learns activity recognition from unlabeled videos by contrasting the support for generated hypotheses across moments of the same video.
- NavLWM is a task-directed latent world model with a joint-embedding predictive architecture that jointly learns visual dynamics, remaining geodesic distance, and blocked-motion risk.
- ContrastFlow masks attended visual tokens to obtain a negative reference and amplifies contrast between velocity predictions during flow integration to ground actions in text-to-vision attention.
- PALM treats latent states as explicit optimization variables and enforces dynamics consistency through an augmented Lagrangian as a first-order multiple shooting planner.
- GoWAM introduces subgoal imagination, subtask-structured historical memory, and joint video-action self-distillation to guide long-horizon action learning in World Action Models.
- Gae-WAM connects visual and action predictions through a shared representation of camera-relative target projection changes and estimated world-frame target displacement.

## ⚙️ Key details

- TICK reduces wrong-moment predictions from 26.6% to 19.0% and transfers zero-shot across unseen datasets and backbones.
- On 200 Gibson episodes, learning and planning with explicit distance costs in NavLWM increases arrival success from 40.5% to 62.5%, while blocked-motion prediction raises success to 71.0%.
- ContrastFlow shifts action plans toward the target and reduces their variance by about half.
- PALM succeeds on 82% of the longest Wall crossing tasks, compared to at most 31% for other gradient-based planners.
- GoWAM outperforms robot-data-pretrained pi_0.5 by 50 percentage points on a challenging 20-subtask handbag-packing task.

## 💡 Why it matters

- Unlabeled video can teach vision-language models to recognize specific actions without a label bank.
- Explicit distance and blocked-motion costs improve navigation progress through partially observed spaces.
- Test-time methods like ContrastFlow improve out-of-distribution performance for vision-language-action models and world action models without requiring additional training.

#WorldModels #Robotics #ComputerVision #ReinforcementLearning

---

*Source: [TICK: Self-Grounding from Unlabeled Videos for Open-World Activity Recognition](https://arxiv.org/abs/2612.27717v1)*
*Source: [Inside the Maze: Explicit Planning Costs for Navigation Latent World Models](https://arxiv.org/abs/2612.27870v1)*
*Source: [Improving Generalist Policies via Contrastive Flow at Test-Time](https://arxiv.org/abs/2612.27445v1)*
*Source: [End-to-End Test-Time Training for Object Navigation](https://arxiv.org/abs/2612.27496v1)*
*Source: [Lessons, Not Gradients: Experience-Driven Learning for Robotic Agents](https://arxiv.org/abs/2612.27860v1)*
*Source: [Multiple Shooting for Gradient-Based Planning with World Models](https://arxiv.org/abs/2612.27954v1)*
*Source: [GoWAM: World Action Models with Subgoal Imagination](https://arxiv.org/abs/2612.28160v1)*
*Source: [Gae-WAM: Aligning Visual and Action Predictions through Geometric Action Effects](https://arxiv.org/abs/2612.28177v1)*
