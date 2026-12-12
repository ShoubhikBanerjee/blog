---
title: "Run MoE models larger than device RAM on stock llama.cpp"
slug: "run-moe-models-larger-than-device-ram-on-stock-llama-cpp"
description: "A new adaptive streaming optimizer enables running Mixture-of-Experts (MoE) models larger than a device's RAM on existing hardware. The tool is built on stock llama.cpp and allows frontier-size MoE..."
date: 2026-12-12T22:07:44+05:30
tags: [MoE, llamacpp, EdgeAI, Optimization, LocalLLM]
categories: ["AI", "Machine Learning", "Model Optimization", "Edge Computing", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/74499579?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Run MoE models larger than device RAM on stock llama.cpp

A new adaptive streaming optimizer enables running Mixture-of-Experts (MoE) models larger than a device's RAM on existing hardware. The tool is built on stock llama.cpp and allows frontier-size MoE models to run on phones, laptops, and edge devices, supporting any model, quantization, and operating system.

## 🧩 How it works
The engine keeps the weights every token needs and the experts used most in memory, while reading the rest from flash storage when the model requests them. 
* It operates as a local OpenAI-compatible server.
* It supports any MoE GGUF file that llama.cpp can load, in any quantization, with no code required per model.
* Outputs match the model held whole in memory, with tests comparing the two byte for byte.

## ⚙️ Key details
The optimizer runs on a wide range of hardware, including CPUs, integrated GPUs, NPUs, and multiple graphics cards from any vendor, across Android, iOS, macOS, Windows, and Linux.

| Hardware | Model | Configuration |
| :--- | :--- | :--- |
| 12 GB Android phone | Qwen3.6-35B-A3B | Experts stream from flash with a 4.2 GiB cache; Hexagon NPU reads prompt, CPU writes answer. |
| 16 GB Apple-silicon laptop | Qwen3.6-35B-A3B Q4_K_M | Experts stream from flash with a 6.5 GiB cache; prompt on GPU, tokens on CPU. |
| Desktop (12 GB NVIDIA + 8-core CPU) | Qwen3.6-35B-A3B | Card holds 14 layers and reads prompt; CPU computes rest with expert cache; experts stream from drive. |
| Desktop (2x 16 GB NVIDIA + 64 GB RAM) | Qwen3.8-Flash-Next 125B | Each card holds half layers and most-used experts; CPU computes missed experts from RAM cache. |

*Note: The laptop example is a capture; the phone and desktop examples are design previews with example figures.*

## 🚀 Availability
* The tool can be run as a desktop or phone app.
* It is available as `bmoe-server`, which speaks the OpenAI and Anthropic APIs, allowing coding agents to connect to it.
* The app includes its own agent and can read images when a model's projector file is added.

#MoE #llama.cpp #EdgeAI #Optimization #LocalLLM

---

*Source: [Helldez/BigMoeOnEdge](https://github.com/Helldez/BigMoeOnEdge)*
