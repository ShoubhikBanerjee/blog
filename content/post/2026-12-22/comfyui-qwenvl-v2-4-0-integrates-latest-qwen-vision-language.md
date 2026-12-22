---
title: "ComfyUI-QwenVL v2.4.0 Integrates Latest Qwen Vision-Language Models"
slug: "comfyui-qwenvl-v2-4-0-integrates-latest-qwen-vision-language-models"
description: "A new custom node suite, ComfyUI-QwenVL, integrates Alibaba Cloud’s Qwen-VL series into ComfyUI, enabling advanced multimodal AI for text generation, image understanding, and video analysis. The..."
date: 2026-12-22T18:09:56+05:30
tags: [ComfyUI, QwenVL, Multimodal, VisionLanguageModel, GGUF]
categories: ["AI", "Computer Vision", "Natural Language Processing", "Generative AI", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/129358391?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# ComfyUI-QwenVL v2.4.0 Integrates Latest Qwen Vision-Language Models

A new custom node suite, ComfyUI-QwenVL, integrates Alibaba Cloud’s Qwen-VL series into ComfyUI, enabling advanced multimodal AI for text generation, image understanding, and video analysis. The latest release, v2.4.0, unifies node architectures and introduces enhanced performance features for high-end hardware.

## 🧩 How it works
The suite utilizes a high-performance dual-engine architecture to support both GGUF and PyTorch backends:
*   **GGUF**: Processed via llama.cpp, with automatic Flash Attention on CUDA to prevent out-of-memory (OOM) errors on large 27B models.
*   **PyTorch**: Processed via Transformers and SageAttention.
*   **Video Analysis**: Features intelligent token-budget auto-scaling that computes safe per-frame limits based on context and frame count, preserving native resolution for small frames while downscaling high-res videos.

## ⚙️ Key details
The v2.4.0 release focuses on usability and efficiency, merging advanced configuration options into a streamlined interface:

| Feature | Details |
| :--- | :--- |
| Unified Nodes | Merged `QwenVL (Advanced)` and `QwenVL Advanced (GGUF)` into `QwenVL` and `QwenVL (GGUF)` with a collapsible Advanced button |
| Batch Processing | Full image batch support on `image` inputs |
| Thinking Mode | Optional `enable_thinking` and `custom_system_prompt` controls with verbatim preservation for structured JSON |
| Token Limits | `max_tokens` capacity increased up to `32768` |
| Legacy Status | Old Advanced nodes moved to legacy compatibility mode and scheduled for removal in 1–2 future releases |

## 📜 Supported models
The suite supports the full Qwen3-VL family and related variants:
*   **Qwen3-VL**: 2B to 32B models, including Instruct and Thinking variants.
*   **Qwen3.5-VL**: Native GGUF support.
*   **Qwen3.6-VL**: Mixture-of-Experts (MoE) architecture with native GGUF support.
*   **Qwen3.8-VL**: Native GGUF support.
*   **Qwen2.5-VL**: Legacy support.
*   **Text-only**: Qwen3 prompt enhancers.

## 🚀 Availability
ComfyUI-QwenVL is available as a custom node. The integration supports zero-config custom model expansion and allows users to load HuggingFace and GGUF models from local directories or specific drives without re-downloading. The suite includes a clean Python API and CLI tool for cross-plugin integration, as well as a standalone workflow execution mode.

#ComfyUI #QwenVL #Multimodal #VisionLanguageModel #GGUF

---

*Source: [1038lab/ComfyUI-QwenVL](https://github.com/1038lab/ComfyUI-QwenVL)*
