---
title: "AnchorPoser Generates Real-Time Avatar Video Using Wearable Sensors Without Cameras"
slug: "anchorposer-generates-real-time-avatar-video-using-wearable-sensors-without-cameras"
description: "Researchers have introduced AnchorPoser, a system that generates video of a person in their room using wearable sensors and a pre-scanned environment, eliminating the need for physical cameras during..."
date: 2026-12-11T22:18:39+05:30
tags: [AnchorPoser, ComputerVision, WearableTech, 3DAvatar, Privacy]
categories: ["AI", "Computer Vision", "Human-Computer Interaction", "Sensor Technology", "3D Graphics"]
author: "Shoubhik Banerjee"
draft: false
---

# AnchorPoser Generates Real-Time Avatar Video Using Wearable Sensors Without Cameras

Researchers have introduced AnchorPoser, a system that generates video of a person in their room using wearable sensors and a pre-scanned environment, eliminating the need for physical cameras during operation.

## 🔍 Overview
AnchorPoser addresses the privacy concerns associated with using cameras in private spaces by utilizing wearable tags and a physics-grounded approach to reconstruct human movement and appearance as a 3D avatar. The method aims to place the person accurately within a room scan using only inertial and distance data from body-worn devices.

## 🧩 How it works
The system operates through a multi-stage pipeline that processes data from six body-worn tags:
- **Sensor Input:** Each tag records inertial (IMU) motion and distances to fixed ultra-wideband (UWB) anchors.
- **Denoising and Tracking:** A physics-grounded denoiser corrects tag readings using predicted uncertainty, while a per-tag tracker combines these corrected distances with IMU motion data.
- **Pose Prediction:** A recurrent network predicts full-body pose and places the body around the waist tag's track.
- **Avatar Rendering:** The predicted pose drives a 3D Gaussian avatar, which is rendered in a scan of the room.

## ⚙️ Key details
Performance and dataset specifications are outlined below:

| Metric | Value/Description |
| :--- | :--- |
| Placement Error | 7.6 cm on the W2V dataset |
| Baseline Comparison | 11.6 cm for the best baseline method |
| Processing Time | 27.5 ms per 30 Hz tick |
| Dataset (W2V) | 264 sessions, 1.6 hours of data from 13 subjects |
| Data Types | Wearable sensors, RGB-D video, and 3D room scans |

AnchorPoser achieves the lowest placement and body-floor contact error on the W2V dataset and three public datasets with simulated anchors. It also reports the lowest pose error in most cases. The generated avatar matches the person's appearance in real camera footage as closely as a reference render.

## 💡 Why it matters
Because the output avatar does not display the wearer's actual appearance, this technology supports applications in home rehabilitation and elder care where privacy is a primary concern.

#AnchorPoser #ComputerVision #WearableTech #3DAvatar #Privacy

---

*Source: [AnchorPoser: Real-Time Avatar Video from Noisy Wearables via Physics-Grounded Denoising and Room-Anchored Pose](https://arxiv.org/abs/2612.15958v1)*
