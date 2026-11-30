---
title: "SoulX-FlashHead Launches Unified Framework for Real-Time Streaming Portrait Video Generation"
slug: "soulx-flashhead-launches-unified-framework-for-real-time-streaming-portrait-video-generation"
description: "SoulX-FlashHead, a unified 1.3B-parameter framework, has been released for high-fidelity, infinite-length, and real-time streaming portrait video generation."
date: 2026-11-30T22:10:31+05:30
tags: [AIvideo, portraitgeneration, realtime, streaming]
categories: ["AI", "Machine Learning", "Computer Vision", "AI Frameworks", "Video Generation"]
image: "https://avatars.githubusercontent.com/u/232559637?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# SoulX-FlashHead Launches Unified Framework for Real-Time Streaming Portrait Video Generation

SoulX-FlashHead, a unified 1.3B-parameter framework, has been released for high-fidelity, infinite-length, and real-time streaming portrait video generation.

## 📚 Project Milestones

Key development milestones include:

- 2026.02.07: Released Dataset, SoulX-FlashHead Technical Report on Arxiv, and GitHub repository
- 2026.02.12: Released Project page, inference code, model weights, and online demo via Soul App
- 2026.03.02: ComfyUI node released with HM-RunningHub support
- 2026.03.04: Gradio app available with both common and streaming modes
- 2026.03.09: Online demo launched on HuggingFace
- 2026.11.30: Model_Pro now supports real-time inference on single RTX 5090 GPU

## ⚙️ Model Variants

| Model | Performance | Hardware | Notes |
|-------|-------------|----------|-------|
| Model_Lite | 96 FPS, or 3-concurrent real-time (25+ FPS) streaming | Single RTX4090 | — |
| Model_Pro | 10.8 FPS | Single RTX4090 |
| Model_Pro | 25+ FPS real-time | Two RTX5090 | Slight loss in visual quality on single RTX 5090 |

## 🚀 Availability

- Model_Lite and Model_Pro are available for inference
- Inference code and model weights released for community research
- Model_Pretrained announced as coming soon with high-performance weights
- Multiple demo platforms now accessible: Gradio app, HuggingFace, and Soul App

## 💡 Research Foundation

The project provides experimental foundations for community research through:

- Open-sourced technical report on Arxiv
- Comprehensive dataset release
- Multiple integration options (ComfyUI, Gradio, direct demos)

#AIvideo #portraitgeneration #realtime #streaming

---

*Source: [Soul-AILab/SoulX-FlashHead](https://github.com/Soul-AILab/SoulX-FlashHead)*
