---
title: "JaCA infers hidden physics from world model Jacobians"
slug: "jaca-infers-hidden-physics-from-world-model-jacobians"
description: "A new method called JaCA addresses a key limitation in latent world models: the inability to read physical properties like mass and friction from images in new environments, which degrades planning..."
date: 2026-12-11T22:18:39+05:30
tags: [ComputerVision, WorldModels, Physics, Jacobian, ReinforcementLearning]
categories: ["AI", "Computer Vision", "Machine Learning", "Robotics", "AI Research"]
author: "Shoubhik Banerjee"
draft: false
---

# JaCA infers hidden physics from world model Jacobians

A new method called JaCA addresses a key limitation in latent world models: the inability to read physical properties like mass and friction from images in new environments, which degrades planning predictions. By leveraging the model's own Jacobian, JaCA adapts the predictor to current environmental conditions without requiring retraining or separate physical labels.

## 🧩 How it works
JaCA identifies that trained world models lack conditions rather than fundamental laws. The method uses the model's Jacobian with respect to an environment latent to turn each prediction residual into a linear constraint. These constraints are aggregated into a closed-form Gaussian estimate, which then conditions the full nonlinear predictor. This approach recovers error reduction comparable to retraining with true physical parameters.

## ⚙️ Key details
- **Inputs**: Uses the model's Jacobian and prediction residuals.
- **Outputs**: A closed-form Gaussian estimate used to condition the predictor.
- **Training**: Shapes the model's sensitivities for identification without a separate context encoder or physical labels.
- **Properties**: The adaptation is order-invariant and improves as evidence accumulates.

## 💡 Performance
| Testbed | Interactions | Mean Planning Success | Improvement over Strongest Baseline |
| :--- | :--- | :--- | :--- |
| Reacher, Two-Puck, PushT, PointMaze | 2 | 58.2% | +7.9 points |
| Reacher, Two-Puck, PushT, PointMaze | 4 | 60.5% | +9.6 points |

With four interactions on the Reacher task, JaCA recovers 96.6% of the prediction gain available when physics are known.

#ComputerVision #WorldModels #Physics #Jacobian #ReinforcementLearning

---

*Source: [The Answer Lies Within: Inferring Hidden Physics from a World Model's Own Jacobian](https://arxiv.org/abs/2612.16033v1)*
