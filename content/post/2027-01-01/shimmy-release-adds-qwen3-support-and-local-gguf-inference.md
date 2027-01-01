---
title: "Shimmy Release Adds Qwen3 Support and Local GGUF Inference"
slug: "shimmy-release-adds-qwen3-support-and-local-gguf-inference"
description: "Shimmy, a local GGUF inference server and CLI, has released a new version built on Airframe 0.4.7 and shimmyjinja 0.6.0. This update focuses on fixing Qwen3 chat rendering and defining strict..."
date: 2027-01-01T12:06:59+05:30
tags: [LocalLLM, GGUF, Qwen3, Rust, AIInference]
categories: ["AI", "Machine Learning", "Open Source", "Developer Tools", "Local AI"]
image: "https://avatars.githubusercontent.com/u/196678413?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Shimmy Release Adds Qwen3 Support and Local GGUF Inference

Shimmy, a local GGUF inference server and CLI, has released a new version built on Airframe 0.4.7 and shimmyjinja 0.6.0. This update focuses on fixing Qwen3 chat rendering and defining strict boundaries for model support and hardware compatibility.

## 🔍 Overview
The release targets local inference with specific error handling for unsupported formats:
- Unsupported response formats return HTTP 400.
- Unsupported template constructs return HTTP 422, including the construct name.
- The server accepts tool lists but does not pass them to the model, as tool calling is not yet implemented.

## 🧩 How it Works
The architecture flows from Shimmy to Airframe and finally to libfse. Model support is strictly defined: a model is supported only if the engine admits it and its chat template produces identical token IDs to the reference renderer.
- **Validation**: The qualified path uses F32 KV and reference kernels.
- **Testing**: Listed-template tests cover 15 cases across three models (six per Qwen3 model, three for Llama 3.2 3B).
- **Exclusions**: Gemma2, MoE, MLA, recurrent, state-space, and multimodal executors are not enabled. INT4/TurboShimmy and experimental kernels are excluded.
- **Processing**: On macOS and OpenGL backends, prompts are processed in chunks of at most 64 tokens.

## ⚙️ Key Details
Hardware and platform compatibility varies by backend. The following table summarizes the current status of specific environments:

| Environment | Status/Notes |
| :--- | :--- |
| Apple M1 (Virtual) / macOS 15.8.2 | Passed 198/198 full-logit comparisons with FP32 tolerances |
| NVIDIA RTX 4070 Laptop (WSL) | Current builds report OpenGL over D3D12; earlier tests did not record backend |
| Physical M4 / Qwen3.5 | NOT RUN; Qwen3.5 execution is unsupported |

A working Rust toolchain and GPU driver are required for operation. The fast profile does not provide inference.

## 💡 Why it Matters
The release clarifies the licensing and support boundaries for local AI developers. Shimmy is licensed under Apache-2.0, while Airframe and airframe-observe are MIT, and ShimmyTok is MIT OR Apache-2.0. A specific license grant for libfse 0.1.4 permits commercial use, modification, and redistribution without separate commercial permission. English remains the authoritative technical contract for the project.

#LocalLLM #GGUF #Qwen3 #Rust #AIInference

---

*Source: [Michael-A-Kuykendall/shimmy](https://github.com/Michael-A-Kuykendall/shimmy)*
