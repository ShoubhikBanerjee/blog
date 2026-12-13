---
title: "reForge Updates Gradio and Clarifies ComfyUI Backend Architecture"
slug: "reforge-updates-gradio-and-clarifies-comfyui-backend-architecture"
description: "reForge, a Stable Diffusion Web UI alternative inspired by Minecraft Forge, has introduced updates to its backend and user interface infrastructure. The project has transitioned its `main` and `dev`..."
date: 2026-12-13T18:07:54+05:30
tags: [reForge, Gradio6, ComfyUI, StableDiffusion, Backend, Python]
categories: ["AI"]
image: "https://avatars.githubusercontent.com/u/19153797?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# reForge Updates Gradio and Clarifies ComfyUI Backend Architecture

reForge, a Stable Diffusion Web UI alternative inspired by Minecraft Forge, has introduced updates to its backend and user interface infrastructure. The project has transitioned its `main` and `dev` branches to Gradio 6.33.0, which delivers faster UI startup and rendering with lower input latency, while clarifying its architectural relationship with the ComfyUI backend.

## ⚙️ Gradio 6 Migration

The `main` and `dev` branches now operate on Gradio 6.33.0. This update provides:
- Much faster UI startup and rendering
- Lower input latency
- Updated components across `txt2media`, `img2img`, `Video`, `Audio`, `3D`, `Extras`, and large galleries

Existing Gradio 4 installs on `main` or `dev` branches from 12-07-26 onward will upgrade automatically on the next launcher startup following a `git pull`. Installs originating from `main-pre-newbackend` (Gradio 3.41.2) require a fresh virtual environment.

## 🧩 Compatibility Considerations

Gradio 6 introduces structural changes that affect third-party extensions:
- Changes Svelte 5 DOM structure
- Removes legacy `gr.Box` and `.style()` APIs
- Mounts inactive tabs lazily

These changes mean some older unported third-party extensions may stop working or require updates.

## 🧩 Backend Architecture

reForge runs on the ComfyUI backend with the following structural details:
- `comfy/` and `node_helpers.py` are verbatim copies of ComfyUI from the commit named in `comfy_upstream.txt`, under the GPL-3.0 license
- No manual edits are made to files under `comfy/` or `node_helpers.py`
- reForge-specific functionality resides in `modules_forge/`, including:
  - Bootstrap translation of reForge flags into `comfy/cli_args.py` flags
  - The loader
  - Model families
  - Sage attention and the sampler overlay
- `ldm_patched.*` is maintained as a compatibility alias for third-party extensions and will be removed in the future

## 📥 Installation Requirements

Installation supports the following Python versions and dependencies:
- Python 3.12 is recommended, with support for versions 3.11 through 3.14
- Git is required

Branches available via Git:

| Branch | Description | Gradio Version |
| :--- | :--- | :--- |
| `main` | Stable branch | 6.33.0 |
| `dev` | Development branch | 6.33.0 |
| `main-pre-newbackend` | Previous backend | 3.41.2 |

## 💡 Additional Features

Optional NVIDIA Video FX support allows users with an RTX GPU, CUDA 13 torch, and the `nvidia-vfx` package (version 0.2.0.0 or later) to access RTX Video Super Resolution as an upscaler, including for video frames. The project remains a work in progress, with updates planned for the latest samplers and model support.

#reForge #Gradio6 #ComfyUI #StableDiffusion #Backend #Python

---

*Source: [Panchovix/stable-diffusion-webui-reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge)*
