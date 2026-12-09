---
title: "FoldQuant enables native INT8 and INT4 quantization for vision-language-action models"
slug: "foldquant-enables-native-int8-and-int4-quantization-for-vision-language-action-models"
description: "FoldQuant introduces native W8A8 and W4A4 quantization for vision-language-action (VLA) models, allowing them to run on hardware tensor cores rather than through simulation. This approach utilizes..."
date: 2026-12-09T22:09:01+05:30
tags: [AI, Quantization, Robotics, MachineLearning, VLA]
categories: ["AI", "Machine Learning", "AI Agents", "Computer Vision"]
image: "https://avatars.githubusercontent.com/u/298695252?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# FoldQuant enables native INT8 and INT4 quantization for vision-language-action models

FoldQuant introduces native W8A8 and W4A4 quantization for vision-language-action (VLA) models, allowing them to run on hardware tensor cores rather than through simulation. This approach utilizes consistent offline folding to apply scales and rotations at calibration time, which are then fused into weights before GPTQ rounding.

## 🧩 How it works

* Each shared activation site receives one transform: a SmoothQuant scale composed with a block rotation.
* Transforms are fixed at calibration and folded into every consuming weight.
* The vision encoder and decoder remain in floating point, while the language backbone and action expert utilize integer-based kernels.
* Calibration, rounding, and execution share a single coordinate system.

## ⚙️ Key details

* **Performance:** On an RTX 3060 Laptop, W8A8 models run at 48.6 ms compared to 75.4 ms in bf16, with action error below the seed-noise floor.
* **Hardware Support:** Models run on native INT4 for Ada (sm_89) and Jetson AGX Orin (sm_87), while H100 hardware lowers four-bit operands to its INT8 datapath.
* **Precision Strategy:** Holding `o_proj` and `down_proj` at INT8 within W4A4 towers improves held-out action fidelity.

## 🚀 Availability

vla.cpp supports FoldQuant models without requiring TensorRT. It provides compatibility across various hardware and runtimes:

| Platform | Technology | 
| :--- | :--- | 
| NVIDIA CUDA | Integer kernels | 
| Intel GPUs | SYCL | 
| Intel CPUs/GPUs | OpenVINO | 

The repository includes the `foldquant` package, adapter integrations for models like GR00T (N1.5/N1.6/N1.7) and π₀.₅, and a quantization guide.

#AI #Quantization #Robotics #MachineLearning #VLA

---

*Source: [cair-vinuni/FoldQuantVLA](https://github.com/cair-vinuni/FoldQuantVLA)*
