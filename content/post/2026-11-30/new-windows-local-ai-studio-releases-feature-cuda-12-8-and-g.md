---
title: "New Windows Local AI Studio Releases Feature CUDA 12.8 and GGUF Support"
slug: "new-windows-local-ai-studio-releases-feature-cuda-12-8-and-gguf-support"
description: "Several new standalone Windows 10/11 inference runners and portable WebUI workspaces have been released, offering pre-configured, self-contained distributions for local AI development. These tools..."
date: 2026-11-30T12:08:52+05:30
tags: [LocalAI, Windows, CUDA, InferenceRunner, GGUF]
categories: ["AI", "Machine Learning", "Developer Tools", "AI Infrastructure", "Local Computing"]
image: "https://avatars.githubusercontent.com/u/357688651?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New Windows Local AI Studio Releases Feature CUDA 12.8 and GGUF Support

Several new standalone Windows 10/11 inference runners and portable WebUI workspaces have been released, offering pre-configured, self-contained distributions for local AI development. These tools launch directly without global Python environment conflicts or manual C++ wheel compilation.

## 🧩 How it works
These distributions bundle specific runtime components to enable immediate local inference on NVIDIA hardware:
- **Pre-Bundled CUDA 12.8 & Triton**: A ready-to-run Windows x64 environment with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for NVIDIA RTX GPUs with 8GB, 12GB, 16GB, and 24GB of VRAM.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels designed to achieve up to 2.4x faster generation throughput.
- **Portable Model & LoRA Directory**: A single portable folder structure that keeps checkpoints, LoRAs, and workflow JSONs organized.
- **One-Click Local WebUI & API Server**: Starts both an interactive browser studio and an OpenAI-compatible API endpoint simultaneously.

## ⚙️ Key details
The following standalone Windows 10/11 (x86_64) distributions are currently available:

| Product Name | Release Version | Stable x64 Build |
| :--- | :--- | :--- |
| AutoGen Studio | v1.4.5 | 4e54e50f |
| OpenHands | v3.1.1 | 41790078 |
| Roo Code | v1.8.5 | 22ac1f26 |
| ExLlamaV2 Windows | v3.0.7 | e80660e9 |
| Unsloth Windows | v1.7.5 | 1bbd7691 |
| Axolotl AI | v3.7.8 | 47891012 |
| LLaMA-Factory | v2.9.1 | b52799bb |

All releases share the same system requirements and configuration defaults:
- **OS**: Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit.
- **Architecture**: `x86_64`.
- **Memory**: 4 GB RAM minimum (8 GB+ recommended).
- **Dependencies**: Visual C++ Redistributable (`vcruntime140.dll` bundled).
- **Default Configuration**:
  - `cudaBackend`: `cuda-12.8-x64`
  - `quantization`: `GGUF_Q4_K_M / FP8`
  - `attention`: `sageattention_triton`
  - `host`: `127.0.0.1`
  - `port`: `7860`
  - `openBrowser`: `true`

## 🚀 Availability
Users can install these tools via two methods provided on their respective setup and download portals:
1. **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
2. **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.

After extraction or installation, users review local settings in `config/settings.json` and run the application.

#LocalAI #Windows #CUDA #InferenceRunner #GGUF

---

*Source: [cypressgrove18/autogen-studio-pro-reset](https://github.com/cypressgrove18/autogen-studio-pro-reset)*
*Source: [planebazel593/openhands-session-manager](https://github.com/planebazel593/openhands-session-manager)*
*Source: [oLarson908/roo-code-session-manager-x64](https://github.com/oLarson908/roo-code-session-manager-x64)*
*Source: [cache-slip/exllamav2-windows-webui](https://github.com/cache-slip/exllamav2-windows-webui)*
*Source: [lighthousesienna/unsloth-windows-local-ai-x64](https://github.com/lighthousesienna/unsloth-windows-local-ai-x64)*
*Source: [angelagross92470/axolotl-ai-webui](https://github.com/angelagross92470/axolotl-ai-webui)*
*Source: [sprucewarder213/llama-factory-portable](https://github.com/sprucewarder213/llama-factory-portable)*
