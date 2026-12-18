---
title: "H-JEPA Planner Speed and Success Improvements with Amortization"
slug: "h-jepa-planner-speed-and-success-improvements-with-amortization"
description: "Two-level H-JEPA, a hierarchical amortization model, learns a separate latent space per level but relies on slow iterative gradient search for planning (25 s/task on an H200 GPU for Push-T s42, with..."
date: 2026-12-18T22:09:11+05:30
tags: [HJEPA, ReinforcementLearning, Robotics, MachineLearning]
categories: ["AI", "Reinforcement Learning", "Robotics", "AI Planning", "Machine Learning"]
author: "Shoubhik Banerjee"
draft: false
---

# H-JEPA Planner Speed and Success Improvements with Amortization

Two-level H-JEPA, a hierarchical amortization model, learns a separate latent space per level but relies on slow iterative gradient search for planning (25 s/task on an H200 GPU for Push-T s42, with 68% of time spent in level-2 search). While prior hierarchical amortization has focused on upper-level subgoal generation, neither a low-level action decoder nor dual-level amortization had been tested on H-JEPA. A new approach applies two residual MLPs trained offline on a training split without environment interaction to amortize both levels of a frozen two-level H-JEPA model.

## ⚙️ How it works
The proposed system utilizes two specific networks:
*   **Upper proposal network:** Approximately 10.1 M parameters, this component maps start/goal level-2 latents and horizon to 32 macro-action plans. It is scored using a shifted warm-start plan by the planner's exact level-2 cost without gradient steps.
*   **Lower action decoder:** Approximately 9.5 M parameters, this component maps level-1/2 latents, subgoal, and macro-action to 16 primitive-action plans, which are scored by the exact level-1 cost.

Both networks were trained via relaxed winner-take-all on the planner's costs plus imitation, requiring 1.1-2.5 hours per model on one H200 GPU, including cache building.

## 📈 Performance results
Preliminary results from evaluating 6 of 12 retrained models in closed loop show significant improvements across four domains (Push-T, FourRoom, Cube, AntMaze) over 300 paired official episodes:
*   **Pooled success rate:** Proposal+Decoder reached 73.0% compared to 52.7% for the released gradient planner, a gain of +20.3 percentage points (95% CI [+13.6, +26.7]). The Decoder alone achieved 56.7% (+16.3 pp).
*   **Additional testing:** On 400 extra Push-T tasks (seeds 42, 43), the new system reached 54.8% success versus 41.8%, a gain of +13.0 pp.
*   **Speed:** The approach runs significantly faster than the original gradient planner: 17.7x on Push-T, 16.3x on FourRoom, 15.1x on AntMaze, and 2.9x on Cube.

#H-JEPA #ReinforcementLearning #Robotics #MachineLearning

---

*Source: [Inference Scaling](https://arxiv.org/abs/2612.27736v1)*
*Source: [Decision-Process Cards: Rethinking How RL Claims Are Reported](https://arxiv.org/abs/2612.27947v1)*
*Source: [Forging Obstacles into Reasoning via Guided Exploration](https://arxiv.org/abs/2612.27975v1)*
*Source: [Do LLMs Need a Domain? Learning Action Models for Generalized Planning](https://arxiv.org/abs/2612.28069v1)*
*Source: [Amortizing Both Levels of Hierarchical JEPA Planning with Learned Macro-Action Proposals and Action Decoders](https://arxiv.org/abs/2612.27272v1)*
