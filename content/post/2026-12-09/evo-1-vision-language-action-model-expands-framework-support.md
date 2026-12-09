---
title: "Evo-1 Vision-Language-Action Model Expands Framework Support and Hardware Compatibility"
slug: "evo-1-vision-language-action-model-expands-framework-support-and-hardware-compatibility"
description: "Evo-1, a lightweight Vision-Language-Action (VLA) model featuring preserved semantic alignment, has reached several new development milestones. The model has been accepted for CVPR 2026 and earned..."
date: 2026-12-09T18:13:32+05:30
tags: [CVPR2026, Robotics, OpenSourceAI, ComputerVision]
categories: ["AI", "Robotics", "Computer Vision", "Artificial Intelligence"]
image: "https://avatars.githubusercontent.com/u/206432009?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Evo-1 Vision-Language-Action Model Expands Framework Support and Hardware Compatibility

Evo-1, a lightweight Vision-Language-Action (VLA) model featuring preserved semantic alignment, has reached several new development milestones. The model has been accepted for CVPR 2026 and earned the Efficient CVPR Badge, alongside expanded integration into robotics frameworks and hardware platforms.

## 🔍 Overview
Evo-1 is designed as a lightweight model for robotics tasks. Recent updates include the release of official code and model weights on HuggingFace, as well as new evaluation scripts for various benchmarks. The project now includes a dedicated `evo1-flash` branch optimized for faster training with reduced GPU memory usage.

## 🧩 Framework Integration
Evo-1 has seen significant expansion in its official framework support, particularly for reinforcement learning and robotics orchestration:

*   **LeRobot:** The model is now fully integrated into the official LeRobot framework, including the `evo1-lerobot` branch.
*   **RLinf:** Support now includes full-parameter Supervised Fine-Tuning (SFT) and GRPO fine-tuning on the LIBERO simulator.
*   **Task Support:** A policy plugin has been released along with 50 bimanual tasks.

## ⚙️ Hardware and Robotics Support
The developers have broadened the hardware compatibility for Evo-1, ranging from edge devices to specialized GPU architectures.

| Platform / Hardware | Support Details |
| :--- | :--- |
| Jetson Orin | Official Docker support released |
| Intel GPU (XPU) | Dedicated `evo1-xpu` branch for inference |
| Aloha Dual Arm | Community-implemented inference code |
| xarm6 | Released official inference script |
| SO100/SO101 | Inference supported via LeRobot framework |

## 🚀 Technical Details
Setting up Evo-1 requires a Conda environment with Python 3.10 and the installation of `flash-attn`. For evaluation, the model uses a specific action space logic: while the server sends actions in a relative action space, clients may need to implement accumulation logic to convert these back to absolute actions if the benchmark evaluation requires it.

Support for Intel XPU is currently validated for inference only, while the CUDA workflow remains on the default `evo1-flash` branch. When utilizing older model checkpoints, users must update the `arm_key` to match the key name in the `norm_stats.json` file provided with the checkpoint.

## 💡 Evaluation and Benchmarks
New evaluation scripts and results have been released for several robotics benchmarks:
*   **LIBERO-plus:** Official scripts and results now available.
*   **Meta-World:** Evaluation scripts released for performance testing.
*   **LIBERO:** Standard evaluation scripts are now included in the repository.

#CVPR2026 #Robotics #OpenSourceAI #ComputerVision

---

*Source: [MINT-SJTU/Evo-1](https://github.com/MINT-SJTU/Evo-1)*
