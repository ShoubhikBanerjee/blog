---
title: "REKI Release: 2.4B VLA Model with Efficient Memory"
slug: "reki-release-2-4b-vla-model-with-efficient-memory"
description: "REKI, a 2.4B vision-language-action (VLA) model pretrained exclusively on public data, is now available with a low-cost memory mechanism that tracks its recent past. The project has released its data..."
date: 2026-12-16T12:08:26+05:30
tags: [REKI, VisionLanguageAction, RoboticLearning, LeRobot, OpenSourceAI]
categories: ["AI", "Robotics", "Machine Learning", "Computer Vision", "Open Source"]
image: "https://avatars.githubusercontent.com/u/151010778?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# REKI Release: 2.4B VLA Model with Efficient Memory

REKI, a 2.4B vision-language-action (VLA) model pretrained exclusively on public data, is now available with a low-cost memory mechanism that tracks its recent past. The project has released its data curation and pretraining code, alongside publication on PyPI.

## 🧩 How it works
REKI combines a vision-language model with a specialized action expert to generate robot policies:
- **VLM**: A Qwen3.5-2B VLM encodes camera views and the current instruction.
- **Action Expert**: A diffusion-transformer (DiT) reads the final VLM layer via cross-attention and predicts a 1-second action chunk using flow matching.
- **Memory**: 32 register tokens in the action expert summarize VLM output from each frame and persist in the expert's cache, providing access to recent history.

## ⚙️ Key details
The memory system is designed to be computationally negligible while improving performance:
- Adding memory increases prediction time by less than 1% per action chunk.
- Memory reduces oscillations between poses by a factor of four.
- **Performance Gains**:
  - LIBERO-Plus: +1.5 points
  - RoboTwin Clean Scenes: +5.5 points
  - RoboCasa365: +5.4 points
- **Speed**: With compilation, REKI predicts an action in 21.8 milliseconds on a single H100 using two 256×256 camera images.
- **Ranking**: Among models pretrained on public data, REKI achieves the top score on RoboTwin (Clean2Rand 65.8) and LIBERO-Plus (90.4).

## 🔧 Technical Updates
The deployment stack has been updated to improve compatibility and remove dependencies on compiled CUDA extensions like `flash-attn` and `causal-conv1d`:
- **PyTorch**: Upgraded from 2.7 to 2.10.
- **Transformers**: Moved to version 5.25.1 (from 5.3.0), supporting a range of 5.17 to 5.25 in `reki-vla` 0.2.0.
- **LeRobot**: Upgraded from 0.5.1 to 0.7.0; the policy server was replaced with `lerobot-policy-server`.

## 🚀 Availability
- **Installation**: Available on PyPI as `reki-vla` (`pip install reki-vla`).
- **Open Source**: Data curation and pretraining code are released, with all pretraining data sourced from public real-robot, simulation, human-hand, and vision-language sources.
- **Model Variant**: The base model is identified as `kyutai/reki-2b`, with specific finetuned variants available for different scenes (e.g., `reki-2b-robotwin-clean`).

#REKI #VisionLanguageAction #RoboticLearning #LeRobot #OpenSourceAI

---

*Source: [kyutai-labs/reki](https://github.com/kyutai-labs/reki)*
