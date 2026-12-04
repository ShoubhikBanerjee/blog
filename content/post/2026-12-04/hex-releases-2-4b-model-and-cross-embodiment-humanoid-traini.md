---
title: "HEX releases 2.4B model and cross-embodiment humanoid training data"
slug: "hex-releases-2-4b-model-and-cross-embodiment-humanoid-training-data"
description: "HEX, a whole-body vision-language-action framework for full-sized humanoid robots, has released an improved model checkpoint and made all pretraining and fine-tuning datasets available. The 2.4B..."
date: 2026-12-04T22:07:22+05:30
tags: [HumanoidRobotics, VisionLanguageAction, HEX, CrossEmbodiment, QwenVL]
categories: ["AI", "Robotics", "Machine Learning", "Computer Vision", "AI Agents"]
image: "https://avatars.githubusercontent.com/u/217879969?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# HEX releases 2.4B model and cross-embodiment humanoid training data

HEX, a whole-body vision-language-action framework for full-sized humanoid robots, has released an improved model checkpoint and made all pretraining and fine-tuning datasets available. The 2.4B parameter model is designed to predict continuous future actions for coordinated humanoid manipulation.

## 🔍 Overview
HEX is a framework that aligns heterogeneous humanoid states into shared body-part slots to learn predictive body dynamics. It is trained on data collected from multiple humanoid embodiments and public datasets.

## 🧩 How it works
The framework combines three main components:
*   **Qwen-VL backbone**: Provides the vision-language foundation.
*   **Unified Proprioceptive Predictor (UPP)**: Predicts body states.
*   **Flow-matching action head**: Predicts continuous future actions.

During deployment, HEX directly predicts arm, hand, and waist actions. It provides high-level commands to a low-level RL-based whole-body controller, which generates leg actions. This design enables the policy to transfer across different humanoid platforms and perform long-horizon whole-body manipulation with coordinated and stable control.

## 🚀 Availability
The release includes the following resources on Hugging Face:
*   **Model Checkpoint**: An improved HEX 2.4B checkpoint trained with a refined data mixture where lower-quality data sources are down-weighted.
*   **Datasets**: All processed pretraining and fine-tuning datasets, converted into the format used by HEX for direct use without additional preprocessing.
*   **Base Model**: Users must download the Qwen3-VL base model and update the `framework.qwenvl.base_vlm` field in the `config.yaml` file to point to the local path.

## ⚙️ Key details
| Component | Function |
| :--- | :--- |
| Qwen-VL backbone | Vision-language foundation |
| Unified Proprioceptive Predictor (UPP) | Predicts body states |
| Flow-matching action head | Predicts continuous future actions |
| Pretrain datasets | Processed multi-embodiment datasets for pretraining |
| Eval datasets | Real-world task datasets for fine-tuning and evaluation |

#HumanoidRobotics #VisionLanguageAction #HEX #CrossEmbodiment #QwenVL

---

*Source: [Open-X-Humanoid/HEX](https://github.com/Open-X-Humanoid/HEX)*
