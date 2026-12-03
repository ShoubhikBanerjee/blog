---
title: "NVIDIA Alpamayo 2 Edge for Robotics: VLA Model for Embodied Navigation"
slug: "nvidia-alpamayo-2-edge-for-robotics-vla-model-for-embodied-navigation"
description: "NVIDIA is extending the Alpamayo platform beyond passenger vehicles to support additional embodiments and new navigation domains, including humanoids, industrial vehicles, autonomous mobile robots,..."
date: 2026-12-03T22:10:54+05:30
tags: [NVIDIA, Alpamayo, Robotics, VLA, AutonomousNavigation]
categories: ["AI", "Robotics", "Computer Vision", "Machine Learning"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/Alpamayo_short_600x338.gif"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Alpamayo 2 Edge for Robotics: VLA Model for Embodied Navigation

NVIDIA is extending the Alpamayo platform beyond passenger vehicles to support additional embodiments and new navigation domains, including humanoids, industrial vehicles, autonomous mobile robots, and quadrupeds. This update introduces Alpamayo 2 Edge for robotics, a 2-billion-parameter reasoning vision-language-action (VLA) model designed for embodied reasoning and navigation across indoor and outdoor environments.

## 🧩 How it works

The robotics variant builds on the vision-language backbone and action-expert architecture of the original Alpamayo 2 Edge driving model. It is trained on real-world and synthetic navigation data to interpret scene layouts and spatial relationships. Key technical details include:

- **Input**: The model accepts camera observations and natural-language instructions. It supports up to four cameras covering front, rear, left, and right views, though the configuration and observation history can be adapted to the target embodiment's sensor setup.
- **Output**: It predicts waypoints represented by x, y, and yaw coordinates. For humanoid navigation, the model outputs eight future waypoints (an 8 × 3 tensor) from a history of head-mounted camera frames and an instruction.
- **Control**: A separate motion controller or whole-body controller translates these waypoints into coordinated movement. Updated camera observations during movement inform subsequent predictions, closing the loop between navigation and execution.

## ⚙️ Key details

To support this adaptation, NVIDIA released two specific training workflows:

| Workflow | Function |
| :--- | :--- |
| **Supervised Fine-Tuning (SFT)** | Adapts waypoint prediction using task demonstrations for specific embodiments. |
| **Mixture-of-Experts (MoE)** | Combines specialized driving experts through learned routers to balance performance across driving domains. |

In evaluations, the 2-billion-parameter Alpamayo 2 Edge for robotics achieved the top success rate across four evaluations, despite being the smallest model compared. Success is defined as reaching the goal specified by the navigation instruction. The model supports real-time inference on NVIDIA Jetson Thor.

## 🚀 Availability

NVIDIA is releasing a supervised fine-tuning recipe for the new robotics variant and a mixture-of-experts training recipe for the general Alpamayo 2 Edge. A tutorial is provided that leverages humanoid demonstrations to adapt the checkpoint for indoor navigation. Collectively, these workflows provide general recipes for leveraging the Alpamayo Open Platform across new embodiments and domains.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/image9-4.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/image7-7.webp)

#NVIDIA #Alpamayo #Robotics #VLA #AutonomousNavigation

---

*Source: [Enable Reasoning-Based Robotic Navigation with NVIDIA Alpamayo | NVIDIA Technical Blog](https://developer.nvidia.com/blog/enable-reasoning-based-robotic-navigation-with-nvidia-alpamayo/)*
*Source: [Molmo 3: Bringing 3D understanding and grounding to an open vision-language model](https://huggingface.co/blog/allenai/molmo3)*
