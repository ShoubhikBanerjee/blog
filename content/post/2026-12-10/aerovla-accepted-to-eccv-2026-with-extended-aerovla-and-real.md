---
title: "AeroVLA accepted to ECCV 2026 with extended AeroVLA+ and real-world trials"
slug: "aerovla-accepted-to-eccv-2026-with-extended-aerovla-and-real-world-trials"
description: "The AeroVLA project, formerly known as AerialVLA, has been accepted to ECCV 2026. An extended journal paper, AeroVLA+, is now available, introducing zero-shot closed-loop real-world trials on Jetson..."
date: 2026-12-10T18:17:30+05:30
tags: [UAV, VisionLanguageAction, ECCV, Robotics, AIResearch]
categories: ["AI", "Computer Vision", "Robotics", "Machine Learning", "Autonomous Systems"]
image: "https://avatars.githubusercontent.com/u/48509109?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# AeroVLA accepted to ECCV 2026 with extended AeroVLA+ and real-world trials

The AeroVLA project, formerly known as AerialVLA, has been accepted to ECCV 2026. An extended journal paper, AeroVLA+, is now available, introducing zero-shot closed-loop real-world trials on Jetson Orin NX using Qwen3-VL-2B (Q8).

## 🧩 How it works
AeroVLA is a minimalist end-to-end Vision-Language-Action framework that maps raw visual observations and fuzzy linguistic instructions directly to continuous physical control signals. It is designed for Unmanned Aerial Vehicles (UAVs) in dynamic 3D environments.

*   **Dual-view perception:** A streamlined strategy reduces visual redundancy while preserving essential cues for forward navigation and precise grounding, facilitating simulation-to-reality transfer.
*   **Fuzzy directional prompting:** Derived solely from onboard sensors, this mechanism eliminates dependency on dense oracle guidance to reclaim genuine autonomy.
*   **Unified control space:** Integrates continuous 3-Degree-of-Freedom (3-DoF) kinematic commands with an intrinsic landing signal, removing the need for external object detectors for precision landing.
*   **Base Model:** Built upon openvla-7b.

## ⚙️ Key details
*   **Benchmarks:** Extensive experiments were conducted on the TravelUAV benchmark using the Unreal Engine-based AirSim simulator.
*   **Performance:** AeroVLA achieves state-of-the-art performance in seen environments.
*   **Generalization:** In unseen scenarios, it achieves nearly three times the success rate of leading baselines.
*   **Recent Fix:** An occasional abnormal sliding issue observed on some hardware configurations during AirSim evaluation was fixed in November 2026 by removing redundant rotation calls before small-yaw movements (PR #20).

## 🚀 Availability
*   **Code Release:** Evaluation code and pre-trained LoRA weights were released in April 2026. Training code and dataset were officially released in July 2026.
*   **Real-World Demos:** Real-world demos are announced as coming soon.
*   **Setup:** Users do not need to install AirSim separately; they can download compiled environment binaries. The evaluation script relies on a specific data file (`merged_data.json`) generated using tools from the TravelUAV repository.

#UAV #VisionLanguageAction #ECCV #Robotics #AIResearch

---

*Source: [XuPeng23/AeroVLA](https://github.com/XuPeng23/AeroVLA)*
