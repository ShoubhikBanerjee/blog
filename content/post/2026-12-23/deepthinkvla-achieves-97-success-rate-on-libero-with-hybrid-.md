---
title: "DeepThinkVLA Achieves 97% Success Rate on LIBERO with Hybrid Decoding"
slug: "deepthinkvla-achieves-97-success-rate-on-libero-with-hybrid-decoding"
description: "DeepThinkVLA is a new Vision-Language-Action (VLA) policy that introduces explicit deliberation by refactoring the public pi0-FAST checkpoint into a 2.9B parameter hybrid decoder. This architecture..."
date: 2026-12-23T22:07:08+05:30
tags: [DeepThinkVLA, VLA, LIBERO, ReinforcementLearning, Robotics]
categories: ["AI", "Machine Learning", "AI Agents", "Computer Vision", "Reinforcement Learning"]
image: "https://avatars.githubusercontent.com/u/89920203?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# DeepThinkVLA Achieves 97% Success Rate on LIBERO with Hybrid Decoding

DeepThinkVLA is a new Vision-Language-Action (VLA) policy that introduces explicit deliberation by refactoring the public pi0-FAST checkpoint into a 2.9B parameter hybrid decoder. This architecture writes a reasoning trace before emitting action chunks, combining embodied Chain-of-Thought (CoT) supervised fine-tuning with outcome-driven reinforcement learning to reach a 97.0% average success rate on the LIBERO benchmark.

## 🔍 Overview

The model aims to resolve the modality conflict that limits single-decoder baselines by cleanly separating autoregressive reasoning from parallel action generation. This approach closes the latency gap while maintaining precise control. Key performance metrics across the LIBERO suite include:

- **LIBERO-Object:** 99.0% success rate
- **LIBERO-Spatial:** 96.6% success rate
- **LIBERO-Goal:** 96.4% success rate
- **LIBERO-Long:** 96.2% success rate

## 🧩 How it works

DeepThinkVLA inserts a `think` segment between observations and actions. The process follows a two-stage pipeline:

1. **Hybrid Decoding:** Reasoning tokens are generated autoregressively. After this stage, the decoder switches to bidirectional attention to emit action vectors in parallel. This allows for efficient rollouts suitable for downstream reinforcement learning.
2. **Data Engine:** A two-stage CoT data engine distills key frames. Stage 1 isolates key frames via gripper-state heuristics and queries a cloud Large Vision-Language Model (LVLM) for high-quality CoT, including human review. Stage 2 fine-tunes a local VLM on these exemplars to auto-label remaining frames, applying schema and temporal checks for coherence.
3. **Training:** An SFT cold start uses token-level cross-entropy to teach the hybrid decoder to produce well-formed CoT and aligned actions under causal/bidirectional masks. This is followed by outcome-driven RL using Grouped Reinforcement Policy Optimization (GRPO), which standardizes sparse rewards and uses KL regularization to the SFT policy to prevent drift.

## ⚙️ Key details

| Method | Impact on Performance |
| :--- | :--- |
| Hybrid architecture | Lifts success by 15.5 percentage points over a naive autoregressive CoT variant |
| RL refinement | Supplies a +2.0 point boost on LIBERO-Long, lifting it from 94.2% to 96.2% without extra demonstrations |
| Masked-CoT Inference | Preserves 96.5% average success rate while running at 0.175x the latency of pi0-FAST(Autoregressive) |
| Random CoT | Degrades performance to 85.1% |

## 💡 Why it matters

The combination of SFT and outcome-based RL strengthens the causal link between thought and action. By outperforming autoregressive, diffusion, and parallel-decoding baselines under the single-model protocol, DeepThinkVLA demonstrates that explicit deliberation can significantly enhance performance on long-horizon robotic tasks.

#DeepThinkVLA #VLA #LIBERO #ReinforcementLearning #Robotics

---

*Source: [OpenBMB/DeepThinkVLA](https://github.com/OpenBMB/DeepThinkVLA)*
