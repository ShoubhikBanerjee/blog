---
title: "Dexbotic VLA Development Toolbox Updates and Feature Overview"
slug: "dexbotic-vla-development-toolbox-updates-and-feature-overview"
description: "Dexbotic is a VLA (Vision-Language-Action) development toolbox built on the PyTorch framework, designed to provide a unified and efficient solution for embodied intelligence research. Recent updates..."
date: 2026-12-30T22:08:50+05:30
tags: [Dexbotic, VLA, PyTorch, Robotics, EmbodiedAI]
categories: ["AI", "Artificial Intelligence", "Machine Learning", "Robotics"]
image: "https://avatars.githubusercontent.com/u/253836772?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Dexbotic VLA Development Toolbox Updates and Feature Overview

Dexbotic is a VLA (Vision-Language-Action) development toolbox built on the PyTorch framework, designed to provide a unified and efficient solution for embodied intelligence research. Recent updates and features expand its capabilities for robotics and vision-language-action algorithms.

## 🔍 Overview
- Ready-to-Use VLA Framework: Centered around VLA models, integrating embodied manipulation and navigation capabilities, supporting multiple cutting-edge algorithms.
- High-Performance Pre-trained Foundation Models: For mainstream VLA algorithms such as π0 and CogACT, Dexbotic provides multiple optimized pre-trained models.
- Modular Development Architecture: Adopting a "layered configuration + factory registration + entry dispatch" architecture, users can easily modify configurations, change models, or add tasks by simply modifying experimental scripts.
- Unified Cloud and Local Training: Fully supports both cloud and local training needs, supporting cloud training platforms such as Alibaba Cloud and Volcano Engine, while also accommodating consumer-grade GPUs for local training.
- Extensive Robot Compatibility: For mainstream robots such as UR5, Franka, and ALOHA, Dexbotic provides a unified training data format and deployment scripts.

## ⚙️ Key Details
- Built-in environment configurations for various mainstream VLA models, allowing users to reproduce, fine-tune, and inference cutting-edge VLA algorithms with simple setup.
- [2026-11-11] Added DM05 RoboTwin2 full SFT and inference support.
- [2026-09-11] Added history-aware inference support to DM05 for richer temporal context.
- [2026-09-10] Upgraded DM05 inference with a high-performance backend, delivering an approximately 5x model-inference speedup.
- [2026-09-01] Dexbotic DM05 released with a technical report.
- [2026-08-06] Added CogACT LIBERO LoRA SFT and DM0 LIBERO LoRA SFT support.
- [2026-07-29] Added PI05 LIBERO LoRA SFT and PI0 LIBERO LoRA SFT support.
- [2026-07-28] Added gr00tsonic support for Unitree G1 SONIC.
- [2026-06-25] Added Co-training capability for the DM0 model.
- [2026-06-18] Released a DOS-W1 inference tutorial and a DM0 realtime inference guide for the Triton-backed realtime backend, including 5x core inference speedup results.
- [2026-06-12] Added a unified v1 inference API for consistent VLA/VLM serving across model wrappers.
- [2026-05-15] Supported FSDP2 training backend for faster distributed training.
- [2026-05-09] Supported Uni-NaVid with a guide.
- [2026-04-27] Supported RLinf as an RL backend for RL post-training.
- [2026-03-30] Supported GR00TN1, added Co-training capability for the Pi05 model, and released a tutorial on integrating XLeRobot with Dexbotic.

#Dexbotic #VLA #PyTorch #Robotics #EmbodiedAI

---

*Source: [dexmal/dexbotic](https://github.com/dexmal/dexbotic)*
