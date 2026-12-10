---
title: "RayWrist adapter completes missing wrist views in vision-language-action models"
slug: "raywrist-adapter-completes-missing-wrist-views-in-vision-language-action-models"
description: "Pretrained vision-language-action (VLA) models often rely on wrist camera views that may be unavailable at deployment. Researchers introduced RayWrist, a learned adapter that completes missing wrist..."
date: 2026-12-10T22:09:02+05:30
tags: [Robotics, VisionLanguageAction, MachineLearning, ComputerVision]
categories: ["AI", "Robotics", "Machine Learning", "Computer Vision", "AI Development"]
author: "Shoubhik Banerjee"
draft: false
---

# RayWrist adapter completes missing wrist views in vision-language-action models

Pretrained vision-language-action (VLA) models often rely on wrist camera views that may be unavailable at deployment. Researchers introduced RayWrist, a learned adapter that completes missing wrist features while keeping the pretrained visual encoder and policy frozen.

## 🧩 How it works
RayWrist uses robot-camera geometry to select a tool-centered crop, exposing local interaction cues and organizing features in a tool-frame grid. A learned readout then aggregates spatial evidence along wrist-camera rays to complete the policy's native wrist tokens.

## ⚙️ Key details
- **Deployment**: Uses retained RGB observations, robot state, and camera calibration. It does not require depth sensing or additional cameras.
- **Flexibility**: Pretrained weights remain unchanged, allowing the same policy to handle both full-view and missing-wrist settings by enabling adapters only as needed.
- **Training**: The method uses full-view conditioning alignment during adapter training.

## 📈 Performance
RayWrist exceeds native fine-tuning on the LIBERO benchmark in settings without wrist RGB. Results on RoboTwin 2.0 and a bimanual real robot demonstrate effective adaptation to wrist-view loss. Additionally, jointly training RayWrist with the policy improves head-camera-only learning on RoboCasa.

| Model | Performance gain over native fine-tuning on LIBERO (no wrist RGB) |
| :--- | :--- |
| $\pi_{0.5}$ | 7.7 percentage points |
| GR00T N1.7 | 5.15 percentage points |

## 💡 Why it matters
By allowing policies to function effectively when specific camera views are lost, RayWrist enhances the robustness of deployed robot systems without requiring changes to the underlying pretrained architecture.

#Robotics #Vision-Language-Action #MachineLearning #ComputerVision

---

*Source: [RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models](https://arxiv.org/abs/2612.14342v1)*
