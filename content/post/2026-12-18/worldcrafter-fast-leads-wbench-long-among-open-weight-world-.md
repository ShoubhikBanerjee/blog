---
title: "WorldCrafter-Fast Leads WBench-Long Among Open-Weight World Models"
slug: "worldcrafter-fast-leads-wbench-long-among-open-weight-world-models"
description: "In late 2026, WorldCrafter-Fast achieved the top rank on the WBench-Long benchmark, outperforming the runner-up by 2.75 times among 17 open-weight world models."
date: 2026-12-18T06:20:06+05:30
tags: [WorldCrafter, 3DModels, OpenSource, Benchmarks, VideoDiffusion]
categories: ["AI", "Machine Learning", "Computer Vision", "Open Source AI", "Generative Models"]
image: "https://avatars.githubusercontent.com/u/83739826?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# WorldCrafter-Fast Leads WBench-Long Among Open-Weight World Models

In late 2026, WorldCrafter-Fast achieved the top rank on the WBench-Long benchmark, outperforming the runner-up by 2.75 times among 17 open-weight world models.

## 🏆 Benchmark Performance
- WorldCrafter-Fast ranks 1st on WBench-Long among 17 open-weight world models.
- It achieves 2.75× the headline score of the runner-up.
- WorldCrafter-Fast also ranks 1st on Orbia, a comprehensive benchmark for 3D consistency in interactive world models.

## 🧩 Model Variants and Architecture
- **WorldCrafter-Context**: A chunk-wise AR video diffusion model with naive context memory and UCPE camera control, designed for developing custom memory mechanisms.
- **WorldCrafter-Base**: The standard model version.
- **WorldCrafter-Fast**: A distilled model designed for faster inference.
- The system features camera-queryable implicit 3D-aware memory that preserves scene information across viewpoints and over long horizons.
- It enables consistent, camera-controlled scene exploration from an image or text prompt.

## ⚙️ Key Details and Releases
- **2026-11-06**: Released WorldCrafter-Context.
- **2026-10-30**: WorldCrafter-Fast ranked 1st on Orbia.
- **2026-10-28**: Released a high-quality subset of WorldCrafter's test benchmark consisting of 144 image–prompt pairs for first-person exploration and third-person subject following.
- **2026-10-22**: 
  - Released fine-tuning code for WorldCrafter-Base.
  - Released a high-quality subset of WorldCrafter's open-domain training data, including long videos with camera annotations and captions.
  - Added WorldCrafter-Fast inference with Reactor Runtime.

## 🚀 Availability and Setup
- Interactive demo code and serving infrastructure are fully open source.
- The environment is set up using `uv` or `conda + pip`.
- Both methods use Python 3.11 on Linux and require an NVIDIA GPU with a compatible driver.
- The setup installs the locked PyTorch 2.10 / CUDA 12.8 environment and its acceleration dependencies.
- Conda setup command: `conda create -n worldcrafter -c conda-forge python=3.11 pip ffmpeg -y`

#WorldCrafter #3DModels #OpenSource #Benchmarks #VideoDiffusion

---

*Source: [TencentARC/WorldCrafter](https://github.com/TencentARC/WorldCrafter)*
