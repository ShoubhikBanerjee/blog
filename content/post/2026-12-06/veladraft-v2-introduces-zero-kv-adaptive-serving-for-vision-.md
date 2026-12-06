---
title: "VelaDraft V2 Introduces Zero-KV Adaptive Serving for Vision-Language Models"
slug: "veladraft-v2-introduces-zero-kv-adaptive-serving-for-vision-language-models"
description: "VelaDraft has released V2, an open-source framework update focused on the co-design of training and serving for multimodal speculative decoding draft models. This release introduces specific..."
date: 2026-12-06T22:07:20+05:30
tags: [VelaDraft, VLMs, SpeculativeDecoding, MultimodalAI, OpenSource, NVIDIA, HuaweiAscend]
categories: ["AI", "Machine Learning", "Computer Vision", "Natural Language Processing", "Hardware Optimization"]
image: "https://avatars.githubusercontent.com/u/214321449?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# VelaDraft V2 Introduces Zero-KV Adaptive Serving for Vision-Language Models

VelaDraft has released V2, an open-source framework update focused on the co-design of training and serving for multimodal speculative decoding draft models. This release introduces specific optimizations for Vision-Language Models (VLMs) to handle long-context visual inputs more efficiently, including a zero-KV adaptive serving architecture compatible with SGLang and vLLM.

## 🔍 Overview

VelaDraft is an open-source framework designed for training, optimizing, and serving multimodal speculative decoding draft models. Unlike text-only speculators, multimodal workloads are characterized by long visual prefixes, such as high-resolution multi-image and long-video inputs, repeated frozen-target feature extraction, and visual KV-cache overhead under high concurrency. V2 addresses these challenges through a train–serve co-design that includes the landing of VelaAttn, stationary-KV multi-GPU Query-Exchange, zero-KV PAVB, VelaRoute, and mixed-batch CUDA-Graph guards for VelaServe.

## ⚙️ Key details

The framework operates as a pluggable block-parallel drafter system where target features are captured once and trained across built-in or custom drafter families through a single unified CLI called `vlm-dflash`. Key technical components include:

*   **Long-context multimodal scaling**: Utilizes sparse tri-split attention (VelaAttn), stationary-KV multi-GPU visual sharding (Query-Exchange), and shared-trunk on-policy distillation (MM-SpecOPD) to scale from images to long-context videos.
*   **Zero-KV adaptive serving**: Borrows target visual KV in-place to achieve 0 B drafter visual KV using the Post-Attention Value Bridge (PAVB), isomorphic page-summary routing (VelaRoute), and CUDA-Graph adaptive verification (VelaServe).
*   **Distributed Engine**: Shards frozen visual prefixes across GPUs without all-gathering visual KV, paired with Top-K compacted teacher caches that reduce disk usage by 45.8% while maintaining bit-exact results.
*   **Hardware Support**: Validated on Huawei Ascend 910B for BF16 offline training, token-exact evaluation, and export, alongside standard NVIDIA CUDA support.

## 📈 Performance

On an 8× A800 80GB NVLink setup, 128K video training runs 4.98× faster with a 49.9% reduction in VRAM compared to Standard Context Parallel (`all_gather_kv`). For A6000 SGLang serving, improvements include a 41.1% increase at batch size 16 and a 37.6% increase at batch size 32, with zero eager fallbacks.

## 🚀 Availability

*   **Community Checkpoints**: 14 community checkpoints are available on Hugging Face. This includes drafters for Qwen3.6-35B-A3B (400K) and Qwen3-VL-8B (200K), trained and released by @khazic.
*   **New Adapter**: A partial-rotary `qwen3_5_moe` adapter was added for regeneration, feature capture, and dense drafter training.
*   **Built-in Drafter Families**: The system supports extensible algorithms via `DrafterAlgorithm`, including `DFlash` for anchored block-parallel diffusion drafting targeting Qwen2.5-VL-3B and Qwen3-VL-8B.

## 💡 Why it matters

Every built-in or custom drafter uses the same unified CLI entrypoint, eliminating the need for method-specific training scripts. Exports bundle `target_contract.json`, `algorithm.json`, and checksums with strict token-exact verification, ensuring standardized contracts across different hardware environments.

#VelaDraft #VLMs #SpeculativeDecoding #MultimodalAI #OpenSource #NVIDIA #HuaweiAscend

---

*Source: [LUOseu/VelaDraft](https://github.com/LUOseu/VelaDraft)*
