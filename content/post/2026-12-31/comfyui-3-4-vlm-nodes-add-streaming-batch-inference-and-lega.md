---
title: "ComfyUI 3.4 VLM Nodes Add Streaming, Batch Inference, and Legacy Model Support"
slug: "comfyui-3-4-vlm-nodes-add-streaming-batch-inference-and-legacy-model-support"
description: "Version 3.4 of the ComfyUI VLM ecosystem introduces support for a wide range of hardware backends and model architectures without replacing the underlying PyTorch build. This update consolidates..."
date: 2026-12-31T12:08:32+05:30
tags: [ComfyUI, VLM, AI, OpenSource]
categories: ["AI", "Computer Vision", "Generative AI", "Developer Tools", "Machine Learning"]
image: "https://avatars.githubusercontent.com/u/88277926?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# ComfyUI 3.4 VLM Nodes Add Streaming, Batch Inference, and Legacy Model Support

Version 3.4 of the ComfyUI VLM ecosystem introduces support for a wide range of hardware backends and model architectures without replacing the underlying PyTorch build. This update consolidates modern and legacy visual language models (VLMs) into a curated catalog, removes unnecessary startup installers, and enables native token streaming and batch processing for image and video tasks.

## 🔍 Overview

The release removes global accelerator cache flushes and startup installers. It adds support for real image and video batches, live token streaming, and utilizes ComfyUI's model residency and offloading capabilities. The system supports ComfyUI's selected NVIDIA CUDA, AMD ROCm, Apple Metal, Intel XPU, and CPU devices.

## 🧩 How it works

**Streaming and Text Nodes**
*   `Modern VLM` streams decoded text through ComfyUI's native `progress_text` WebSocket channel by default.
*   A connected `ViewText` node updates live as tokens arrive, displays the final response after execution, and restores results when ComfyUI rehydrates workflow output history.
*   Streaming is best-effort and does not change the final `STRING` output or cause inference to fail.
*   Users can disable `stream_output` for API-only or headless runs that do not require incremental UI updates.
*   Original node IDs (`SimpleText`, `JsonToText`, `ViewText`) and their first `STRING` outputs remain stable for backward compatibility.

**JSON and Text Processing Utilities**
*   New nodes in the `VLM Nodes/Text` category include `Text`, `View Text (Streaming)`, `JSON to Text`, `Text Join`, `Text Template`, `Text Clean`, `Text Replace`, `JSON Extract`, `Text Split / Batch`, and `Text Inspector`.
*   JSON utilities never evaluate code, follow references, access files, or make network requests.
*   `Text Template` uses direct names rather than Python attribute or index expressions and includes an explicit missing-key policy.
*   `approx_tokens` is labeled as a rough UTF-8 budget estimate; exact accounting requires the target model tokenizer.

**Moondream 3.1 and Segmentation**
*   Moondream 3.1 (9B-A2B) supports query, caption, and high-throughput image/video detection and pointing via the Photon runtime.
*   A Moondream 3 Preview segment enables native SVG segmentation through the isolated Photon loader.
*   SVG outputs are preserved and converted into antialiased `MASK`, black/white previews, foreground cutouts, overlays, polygons, canonical `VLM_DETECTIONS`, and core bounding boxes.
*   Detection and pointing frames are submitted concurrently to allow dynamic batching; runs report measured worker FPS, end-to-end FPS, and real-time factor.

## ⚙️ Key details

**Model Catalog**
The catalog intentionally uses official model repositories and maintained Transformers interfaces rather than unverified community quantizations. Curated models use native Transformers implementations. Remote repository code is enabled only when an explicit custom-model option is required. Previously saved `ModernVLM` workflows remain valid even if the selected model moved to Legacy. The server accepts every known catalog value for backward compatibility, while the visible new-workflow picker is curated.

**Curated Small and Fast Tier**
Sixteen curated sub-4B or low-VRAM choices are marked as the small-and-fast tier. The default model is Qwen 3 VL 2B, which loads quicker than larger checkpoints while retaining broad image and video understanding.

**Model Variants**
| Model | Size / Variant |
| :--- | :--- |
| Qwen 3.5 | 0.8B, 2B, 4B, 9B, 27B, 35B-A3B |
| Qwen 3.6 | 27B |
| Qwen 3 VL | 2B, 4B, 8B, 30B-A3B Instruct |
| Qwen 2.5 VL | 3B, 7B (for existing workflows) |
| SmolVLM2 | 500M, 256M, 2.2B Video |
| Liquid LFM2.5-VL | 450M, 1.6B |
| InternVL 3.5 | 1B, 2B |
| Granite Vision | 4.1 4B, 3.3 2B |
| Gemma 3 | 4B, 12B, 27B IT |
| Moondream 3.1 | 9B-A2B |

**Legacy Nodes**
Dedicated Molmo, PaLI-Gemma, Qwen2-VL, MiniCPM-V, Kosmos-2, MC-LLaVA, UForm, and script-style MoonDream nodes are collected under `VLM Nodes/Legacy/Model Loaders`. Maintained creator-facing Florence-2, Moondream2, JoyTag, llama.cpp/GGUF, detection, segmentation, tracking, API, and video-intelligence nodes remain in their functional categories. Florence-2 uses Transformers-native converted checkpoints instead of Microsoft’s legacy repository code.

#ComfyUI #VLM #AI #OpenSource

---

*Source: [gokayfem/ComfyUI_VLM_nodes](https://github.com/gokayfem/ComfyUI_VLM_nodes)*
