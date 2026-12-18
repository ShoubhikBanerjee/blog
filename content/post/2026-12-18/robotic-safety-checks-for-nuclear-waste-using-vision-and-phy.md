---
title: "Robotic safety checks for nuclear waste using vision and physical probes"
slug: "robotic-safety-checks-for-nuclear-waste-using-vision-and-physical-probes"
description: "Researchers developed a robotic system designed to safely manage containers in nuclear gloveboxes by verifying vision-language model (VLM) outputs with physical testing. The system addresses the..."
date: 2026-12-18T22:09:11+05:30
tags: [robotics, nuclear, safety, AI, sensors]
categories: ["AI", "Robotics", "Safety", "Machine Learning", "Nuclear"]
author: "Shoubhik Banerjee"
draft: false
---

# Robotic safety checks for nuclear waste using vision and physical probes

Researchers developed a robotic system designed to safely manage containers in nuclear gloveboxes by verifying vision-language model (VLM) outputs with physical testing. The system addresses the limitation that VLMs cannot determine container mass or see through opaque walls, where a wrong guess could lead to unsafe waste handling.

## 🔍 Overview
The robot treats each statement from a VLM as a claim that requires physical verification. It uses cheap physical probes to test these claims and hands the container to a human operator when uncertainty remains. This approach is specifically designed for environments where a strict limit on solid waste drums is necessary to prevent unsafe endings.

## 🧩 How it works
The system relies on a particle belief model that tracks container type, contents, fill, and mass. This model integrates four distinct sources of evidence:
- A vision-language model (VLM) identification.
- A capacitive fingertip that senses contents through walls.
- A 3 cm lift that weighs the container.
- A sideways shake that detects free liquid sloshing.

Placement decisions use an asymmetric Bayes rule with a reject option. Additionally, a tabular credit-assignment learner known as Visual Causal-chain Bookmarking (VCBM) learns when to probe and where to place containers based on final scores. It matches hand-written rules with fewer tests and can learn the meaning of quantised raw sensor readings without a physics model.

## ⚙️ Key details
The evaluation involved seventeen robots, each differing by one component, running in MuJoCo on 400 held-out scenes using claims from Qwen3-VL-8B on rendered images. Results from paired tests show that checking the VLM is safer than believing it, with unsafe endings dropping from 3.5% to 1.25%. However, this safety improvement comes at the cost of autonomy, as 77.25% of containers are handed over to humans, nearly all of which are metal. The shake probe significantly improves sorting capability, raising the share of containers sorted without help from 21% to 53.5%, including 88 of 200 metal containers. The sensors are simulated using the same measurement equations as the estimator, meaning these accuracies represent an upper bound.

| Feature | Description |
| :--- | :--- |
| Core Mechanism | Particle belief over container type, contents, fill, and mass |
| Probe Types | Capacitive fingertip, 3 cm lift, sideways shake |
| Learning Method | Visual Causal-chain Bookmarking (VCBM) |
| Simulation Environment | MuJoCo with 400 held-out scenes |
| VLM Model | Qwen3-VL-8B |

#robotics #nuclear #safety #AI #sensors

---

*Source: [Touch to Trust: Checking Vision-Language Claims by Touch Before Acting in Glovebox Waste Sorting](https://arxiv.org/abs/2612.27750v1)*
