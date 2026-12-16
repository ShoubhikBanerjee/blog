---
title: "NVIDIA Releases Alpamayo 2 Edge: A 2B-Parameter Vision-Language-Action Model for In-Vehicle Reasoning"
slug: "nvidia-releases-alpamayo-2-edge-a-2b-parameter-vision-language-action-model-for-in-vehicle-reasoning"
description: "NVIDIA has introduced Alpamayo 2 Edge, a new 2-billion-parameter vision-language-action model designed for in-vehicle reasoning and autonomous driving applications. Built on the Nemotron-based..."
date: 2026-12-16T22:11:09+05:30
tags: []
categories: ["AI"]
image: "https://avatars.githubusercontent.com/u/2695301?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Releases Alpamayo 2 Edge: A 2B-Parameter Vision-Language-Action Model for In-Vehicle Reasoning

NVIDIA has introduced Alpamayo 2 Edge, a new 2-billion-parameter vision-language-action model designed for in-vehicle reasoning and autonomous driving applications. Built on the Nemotron-based backbone of NVIDIA Cosmos 3 Edge, the model generates driving trajectories and causal explanations, supporting efficient deployment on NVIDIA DRIVE AGX Thor platforms.

## 🔍 Overview

Alpamayo 2 Edge is a vision-language-action (VLA) model tailored for in-vehicle scenarios:

- 2B-parameter adaptive reasoning model
- Generates driving trajectories and causal explanations
- Supports fine-tuning and efficient in-vehicle deployment
- Built on NVIDIA Cosmos 3 Edge backbone
- Optimized for NVIDIA DRIVE AGX Thor

## 🧩 How It Works

The model processes multi-modal inputs to produce actionable driving outputs:

- Accepts six-camera observations, ego history, and navigation instructions
- Generates 64 future poses at 0.1-second intervals
- Produces fine-grained causal explanations for decision-making
- Operates on a Linux host with NVIDIA GPU, BF16 support, and compatible CUDA driver

## ⚙️ Key Details

### Inference Requirements

| Requirement | Specification |
|------------|---------------|
| GPU Memory | At least 16 GB of GPU memory (BF16 examples) |
| PyTorch Version | 2.8.0 |
| Torchvision Version | 0.23.0 |
| Transformers Version | 5.17.0 |

### Implementation Notes

- Default attention backend is PyTorch SDPA; FlashAttention is optional
- FlashAttention 2.8.3 available as optional `flash` extra
- `--attn-implementation flash_attention_2` flag enables FlashAttention
- Different backends or runtimes may alter sampled text and trajectories
- Standalone PyTorch inference available via released checkpoint

## 🚀 Availability

The model and associated datasets are accessible through:

- Hugging Face: Access to Alpamayo 2 Edge and PhysicalAI-Autonomous-Vehicles
- PhysicalAI-AV SDK for loading camera images and ego history
- Example manifest using clip `ea7bbd31-b7a5-4972-8dbd-7089e6b53de4` at 4.0 seconds with navigation instruction `Turn right in 30m`

### Setup Requirements

- Hugging Face account with access to checkpoint and PhysicalAI-Autonomous-Vehicles
- Dataset access terms must be accepted on Hugging Face
- `HF_HUB_CACHE` environment variable can select cache location
- `--local-files-only` flag controls model loading behavior

Output records include clip information, timestamps, navigation text, and dataset revision details.

## 💡 Why It Matters

Alpamayo 2 Edge represents NVIDIA's expansion of AI capabilities for autonomous vehicles, providing a foundation for developers to build and deploy in-vehicle reasoning systems with causal explanation generation as a key feature.

---

*Source: [NVlabs/alpamayo2-edge](https://github.com/NVlabs/alpamayo2-edge)*
