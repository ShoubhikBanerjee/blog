---
title: "Microsoft and NVIDIA Release New Tools for DirectX Linear Algebra and Open Source WaveWorks"
slug: "microsoft-and-nvidia-release-new-tools-for-directx-linear-algebra-and-open-source-waveworks"
description: "Microsoft’s DirectX Agility SDK 1.621 brings DirectX Linear Algebra (LinAlg) to Shader Model 6.10, enabling neural network operations in HLSL shaders on NVIDIA RTX GPUs. NVIDIA also released an..."
date: 2026-12-16T22:11:09+05:30
tags: [DirectX, RealTimeRendering, GameDev, Graphics, MachineLearning, CUDA]
categories: ["AI", "Computer Graphics", "Game Development", "Game Engines", "AI and Machine Learning"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/game-dev-dec-2026-gears-featured-660x370.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Microsoft and NVIDIA Release New Tools for DirectX Linear Algebra and Open Source WaveWorks

Microsoft’s DirectX Agility SDK 1.621 brings DirectX Linear Algebra (LinAlg) to Shader Model 6.10, enabling neural network operations in HLSL shaders on NVIDIA RTX GPUs. NVIDIA also released an updated, open-source version of WaveWorks. Together, these updates introduce new tools for running AI models and advanced simulation directly in games.

## 🧩 DirectX Linear Algebra Availability
DirectX Linear Algebra (LinAlg), first previewed in April, is now generally available in Shader Model 6.10. The API combines Cooperative Vectors and WaveMMA into a single HLSL interface. It hardware-accelerates vector-matrix and matrix-matrix operations, allowing networks to be evaluated and trained directly in shaders.

### 💻 Supported Tooling and Ecosystem
*   **RTX Neural Shading SDK**: Uses the API to train and evaluate small neural networks in shaders.
*   **RTX Neural Texture Compression (NTC)**: Extends compression, previously CUDA-only, with a platform-independent LinAlg path to reduce texture memory.
*   **Traverse Research Evolve Benchmark**: Uses the API to evaluate a neural radiance cache directly in a shader.
*   **Nsight Graphics**: Supports LinAlg capture and replay with preview Agility SDK 1.721.

## 🌊 WaveWorks 2.2 Open Source
NVIDIA has released WaveWorks 2.2 as open-source software under the MIT license. The update modernizes the build and adds a CPU backend for wind waves and water-surface readbacks for buoyancy. It also includes a refreshed local-waves simulation for wakes and splashes. The sample includes D3D12 and Vulkan executables, instructions, and an integration guide.

## 🎮 Gears of War: E-Day Integration
The Coalition and NVIDIA integrated RTX Mega Geometry into *Gears of War: E-Day*. Engineers from both companies explain the integration in episode 25 of the Level Up with NVIDIA webinar series. The implementation uses full-resolution Nanite meshes for ray-traced shadows and reflections.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/game-dev-dec-2026-gears-featured-1024x576-jpg.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/07/image1-2.gif)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/image2-2.webp)

#DirectX #RealTimeRendering #GameDev #Graphics #MachineLearning #CUDA

---

*Source: [What’s New for Game Developers: DirectX Shader Model 6.10 and RTX Mega Geometry | NVIDIA Technical Blog](https://developer.nvidia.com/blog/whats-new-for-game-developers-directx-shader-model-6-10-and-rtx-mega-geometry/)*
