---
title: "Ash-Droid enables edge-based control of low-cost robot arms"
slug: "ash-droid-enables-edge-based-control-of-low-cost-robot-arms"
description: "Ash-Droid has been successfully deployed on a Jetson Orin Nano Super (8 GB) to control a SO-101 robot arm, executing tasks learned entirely in simulation without cloud connectivity or human..."
date: 2026-12-15T22:12:05+05:30
tags: [AI, Robotics, EdgeComputing, MachineLearning]
categories: ["AI", "Robotics", "Machine Learning", "Edge AI"]
image: "https://cdn-uploads.huggingface.co/production/uploads/668e37fd9c9aa124a3c867e8/B6XIdSgjxasvDx-HgSSHe.png"
author: "Shoubhik Banerjee"
draft: false
---

# Ash-Droid enables edge-based control of low-cost robot arms

Ash-Droid has been successfully deployed on a Jetson Orin Nano Super (8 GB) to control a SO-101 robot arm, executing tasks learned entirely in simulation without cloud connectivity or human teleoperation.

## 🔍 Overview
Ash-Droid is a fine-tuned version of the π0.5 model designed specifically for edge deployment. It successfully completes complex tasks, such as picking up a pen and placing it in a mug, or handing a snack bar to a person, by processing input from two cameras and text instructions.

## ⚙️ Key details
* **Model Specs**: Ash-Droid features 1.51B parameters, representing a 58% reduction compared to the 3.62B parameters of the original π0.5 model.
* **Hardware Performance**: Running on a Jetson Orin Nano Super, the model achieves a decision latency of 230 ms per run using TensorRT while drawing approximately 21 W.
* **Input Processing**: The model uses a front-facing Logitech C920 webcam and a wrist-mounted camera to interpret environmental data.
* **Simulation Training**: The model learned its skills in a custom MuJoCo simulation, using photorealistic video rendering from NVIDIA Cosmos. The training data included 160 episodes per task plus 240 rendered episodes.

## 💡 Operational Capabilities
| Capability | Description |
| :--- | :--- |
| End-to-end Control | Real-time arm movement driven by model decisions without external servers. |
| Dynamic Interaction | The arm identifies and tracks a moving human hand to deliver objects. |
| Zero-Shot Real-World | Learned tasks via simulation and scripted experts with no prior real-world demonstration. |

![figure](https://cdn-uploads.huggingface.co/production/uploads/68aea9113e6515ab6246bc1a/_csNR6STuTKJBgEQGMBbQ.png)

![figure](https://cdn-uploads.huggingface.co/production/uploads/68aea9113e6515ab6246bc1a/0KWJ7Hh91Y0api-u4utwY.png)

![figure](https://cdn-uploads.huggingface.co/production/uploads/68aea9113e6515ab6246bc1a/qlHcLMa3T031GlcmUkMbY.png)

#AI #Robotics #EdgeComputing #MachineLearning

---

*Source: [Ash drives a real robot arm from an 8 GB Jetson, with skills learned in simulation](https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm)*
