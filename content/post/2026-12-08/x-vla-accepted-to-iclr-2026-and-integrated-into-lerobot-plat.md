---
title: "X-VLA Accepted to ICLR 2026 and Integrated into LeRobot Platform"
slug: "x-vla-accepted-to-iclr-2026-and-integrated-into-lerobot-platform"
description: "We are thrilled to announce that X-VLA, a Vision–Language–Action (VLA) model, has been accepted to ICLR 2026. This announcement comes alongside the native integration of X-VLA into the LeRobot..."
date: 2026-12-08T18:10:43+05:30
tags: [Robotics, VLA, MachineLearning, OpenSourceAI]
categories: ["AI", "Robotics", "Machine Learning", "Artificial Intelligence"]
image: "https://avatars.githubusercontent.com/u/54488861?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# X-VLA Accepted to ICLR 2026 and Integrated into LeRobot Platform

We are thrilled to announce that X-VLA, a Vision–Language–Action (VLA) model, has been accepted to ICLR 2026. This announcement comes alongside the native integration of X-VLA into the LeRobot platform and its recent achievement winning 1st Place (Champion) at the AgiBot World Challenge held at IROS 2025.

## 🧩 How it works
Successful generalist Vision–Language–Action (VLA) models depend on scalable, cross-platform training across diverse robotic embodiments. To leverage the heterogeneity of large-scale robot datasets, X-VLA introduces a soft prompt mechanism—embodiment-specific learnable embeddings that guide a unified Transformer backbone toward effective multi-domain policy learning.

The resulting architecture—X-VLA-0.9B—achieves state-of-the-art generalization across six simulation platforms and three real-world robots, surpassing prior VLA approaches in dexterity, adaptability, and efficiency.

To separate the model environment from simulation or robot-specific dependencies, X-VLA adopts a Server–Client architecture. This design avoids package conflicts and supports distributed inference across GPUs, SLURM clusters, or edge devices.

## ⚙️ Key details
Testing has been conducted together on an Intel Arc Pro B60 with the following configuration:
- Python 3.11
- `torch 2.15.0+xpu` (note that the `torch 2.15.0` XPU wheels require Python 3.11 or newer)
- `torchvision 0.29.2+xpu`

For running inference on the XPU, users can start the inference server using the `--device auto` parameter (the default option, which automatically picks the XPU when no CUDA GPU is present). When loading the model from Python, the model should be moved to the device first with `model = model.to("xpu")`. The `/act` endpoint then places every input on the model's device.

For questions about converting relative actions to absolute actions and their implementation, users should refer to Github issues #2 and #15. Preprocessing guidance has also been updated on the official repository. Finally, a slight performance drop of around 1% across different datasets has been observed after converting models to the HF format, which is actively being investigated.

## 🚀 Availability
The LoRA fine-tuning code, along with checkpoints and the associated inference code, have been released. Below are the available model variants:

| Model | Description | Performance |
|---|---|---|
| `2toINF/X-VLA-Pt` | Pretrained on large-scale heterogeneous robot–vision–language datasets for general transfer | - |
| `2toINF/X-VLA-AgiWorld-Challenge` | Fine-tuned for AgiWorld Challenge | - |
| `2toINF/X-VLA-Calvin-ABC_D` | Fine-tuned on CALVIN benchmark (ABC_D subset) | 4.43 |
| `2toINF/X-VLA-Google-Robot` | Fine-tuned on large-scale Google Robot dataset | 83.5%(VM) 76.4%(VA) |

#Robotics #VLA #MachineLearning #OpenSourceAI

---

*Source: [2toinf/X-VLA](https://github.com/2toinf/X-VLA)*
