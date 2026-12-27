---
title: "VLA-Precision Codebase and Paper Released for Poly Training"
slug: "vla-precision-codebase-and-paper-released-for-poly-training"
description: "The full VLA-Precision codebase and its associated paper have been released."
date: 2026-12-27T22:07:40+05:30
tags: [VLAPrecision, Poly, OnlineRL, Robotics, LeRobot]
categories: ["AI", "Robotics", "Reinforcement Learning", "Machine Learning", "Computer Vision"]
image: "https://avatars.githubusercontent.com/u/113197954?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# VLA-Precision Codebase and Paper Released for Poly Training

The full VLA-Precision codebase and its associated paper have been released.

## 🧩 How it works
- Poly training runs on the GPU server.
- Real-robot control is provided by the local robot during Stage II.
- After preprocessing, four processes are started to begin online RL training.
- All four processes use the same task and deployment YAMLs.
- The evaluation model can run on either the GPU server or the robot machine.
- When it runs locally, the corresponding model dependencies must be installed.
- Descriptions of all configuration parameters are available in CONFIGURATION.md.
- The following projects can be used to collect demonstrations in LeRobot format.

## 🚀 Availability
- The paper is released together with the full VLA-Precision codebase.

#VLA-Precision #Poly #OnlineRL #Robotics #LeRobot

---

*Source: [scy-v/VLA-Precision](https://github.com/scy-v/VLA-Precision)*
