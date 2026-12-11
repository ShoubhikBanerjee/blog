---
title: "Physical Intelligence Proposes π₀ Robotic Foundation Model Architecture"
slug: "physical-intelligence-proposes-0-robotic-foundation-model-architecture"
description: "Physical Intelligence has proposed π₀ (pi-zero), a robotic foundation model architecture. The implementation is based on a simplified Transfusion (Zhou et al.) with influences from Stable Diffusion 3..."
date: 2026-12-11T22:18:39+05:30
tags: [Robotics, OpenSource, MachineLearning, PhysicalIntelligence, ComputerVision]
categories: ["AI", "Robotics", "Artificial Intelligence", "Machine Learning"]
image: "https://avatars.githubusercontent.com/u/108653?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Physical Intelligence Proposes π₀ Robotic Foundation Model Architecture

Physical Intelligence has proposed π₀ (pi-zero), a robotic foundation model architecture. The implementation is based on a simplified Transfusion (Zhou et al.) with influences from Stable Diffusion 3 (Esser et al.), and the official repository has been open sourced.

## 🔍 Overview
The π₀ model is built on top of the pretrained vision language model PaliGemma 2B. The architecture includes specific influences from other models, notably the adoption of flow matching for policy generation instead of standard diffusion. 

## 🧩 How it works
As a simplified Transfusion-based model, π₀ incorporates several key architectural choices for managing robotic data and policies:

*   **Flow Matching:** Used for policy generation instead of diffusion, drawing influence from Stable Diffusion 3.
*   **Joint Attention:** Derived from mmDIT to allow for the separation of parameters.
*   **Flex Attention:** Utilized to allow for an easy mixture of autoregressive and bidirectional attention.
*   **Token Management:** Employs Einops for packing and unpacking various token sets.

## ⚙️ Key details
The model is designed to handle multiple input types, including vision, commands, and joint states, to produce actions. 

| Component | Function |
| :--- | :--- |
| PaliGemma 2B | Pretrained vision language model base |
| EFPO Class | Used to wrap the model for online learning |
| pi-zero-pytorch | Official Python package for implementation |

Users can gather experience from environments and learn agents using the `EFPO` class, which handles experience collection and learning steps. Testing is supported through a dedicated test suite using `pytest`.

## 🚀 Availability
The project is available via an open-source repository. It can be installed using the command `pip install pi-zero-pytorch`. For developers wishing to contribute or run tests, the command `pip install '.[test]'` enables the testing environment.

#Robotics #OpenSource #MachineLearning #PhysicalIntelligence #ComputerVision

---

*Source: [lucidrains/pi-zero-pytorch](https://github.com/lucidrains/pi-zero-pytorch)*
