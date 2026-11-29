---
title: "LynnReal-Hand: Hand-Controlled Video World Model Enables Interactive Video Generation"
slug: "lynnreal-hand-hand-controlled-video-world-model-enables-interactive-video-generation"
description: "LynnReal-Hand is a hand-controlled video world model that generates videos of interactions across everyday and imagined environments. Given an initial image, a text prompt, hand motion, and camera..."
date: 2026-11-29T06:09:26+05:30
tags: [GenerativeAI, ComputerVision, VideoGeneration, HandTracking]
categories: ["AI", "Machine Learning", "Computer Vision", "Generative AI", "Natural Language Processing"]
image: "https://avatars.githubusercontent.com/u/291828032?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# LynnReal-Hand: Hand-Controlled Video World Model Enables Interactive Video Generation

## 🔍 Overview

LynnReal-Hand is a hand-controlled video world model that generates videos of interactions across everyday and imagined environments. Given an initial image, a text prompt, hand motion, and camera poses, it produces videos of interactions. It uses articulated hand motion and camera trajectories to guide reaching, grasping, releasing, and coordinated bimanual interactions across diverse scenes.

## 🧩 How it works

The model is trained on 100K interaction clips and prioritizes small hand and contact regions through hand-aware multilevel supervision. It preserves control fidelity during causal distillation. LynnReal-Hand-Base uses bidirectional sampling, while LynnReal-Hand-Fast learns a causal flow map and refines it on self-generated histories. Fast uses a fixed first-frame anchor, bounded context, and local temporal-position resets for streaming.

The compact decoder preserves the native H3 latent interface while recovering spatial and temporal reconstruction fidelity through distillation. Ultra-Fast-VAE is the video decoder used by LynnReal-Hand-Fast, operating at 960 × 540 in the Fast pipeline.

## ⚙️ Key details

### Model Variants
| Variant | Backbone | Sampling | Output Resolution |
|---|---|---|---
| LynnReal-Hand-Base | 33B | Bidirectional | 1344 × 768 |
| LynnReal-Hand-Fast | 33B causal | Three sampling steps | 960 × 540 |

### Performance
- Optimized Fast reaches **18.03 FPS at 540p on one H200**
- **741 ms mean warmed response per chunk**
- **34.89 GiB peak allocated GPU memory** with sampling-specific AdaLN tables and the native VAE/Qwen encoder offloaded

The reference environment uses Linux, Python 3.10, PyTorch 2.9.1 / CUDA 12.8, and one NVIDIA H200.

## 🚀 Availability

The training dataset [HandiVid](https://huggingface.co/datasets/shaohao011/handivid) provides TAR shards containing Safetensors and JSON records, a Parquet index, and a reference PyTorch reader. Samples include aligned video and hand-motion latents, first-frame anchors, image/text conditioning features, frame alignment, and camera arrays where available. The dataset construction and annotation pipeline are described in [HandiVid: A High-Quality Dataset for Hand-Driven Interactive Video Generation](https://arxiv.org/abs/2611.29693). Wan 2.2-5B encodings are planned as a separate variant.

## 💡 Why it matters

LynnReal-Hand represents an advance in generative AI by integrating precise hand motion control with video generation. The model's ability to handle small hand and contact regions while maintaining control fidelity opens new possibilities for interactive video content creation across both real and imagined environments.

#GenerativeAI #ComputerVision #VideoGeneration #HandTracking

---

*Source: [LynnReal-AI/LynnReal](https://github.com/LynnReal-AI/LynnReal)*
