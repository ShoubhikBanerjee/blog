---
title: "FastSD CPU Accelerates Stable Diffusion on Intel CPUs"
slug: "fastsd-cpu-accelerates-stable-diffusion-on-intel-cpus"
description: "FastSD CPU is a faster version of Stable Diffusion on CPU."
date: 2026-12-09T22:09:01+05:30
tags: [FastSD, OpenVINO, StableDiffusion]
categories: ["AI", "Machine Learning", "Computer Vision", "AI Hardware"]
image: "https://avatars.githubusercontent.com/u/3255994?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# FastSD CPU Accelerates Stable Diffusion on Intel CPUs

FastSD CPU is a faster version of Stable Diffusion on CPU.

## 🔍 Overview
FastSD CPU runs Stable Diffusion models on standard CPUs with significant speed improvements. Using OpenVINO (SDXS-512-0.9), it generated a 512×512 image in 0.82 seconds on a Core i7‑12700.

## ⚙️ Key Details
- **Supported platforms**: Python 3.10 or higher.
- **Image size options**: 256, 512, 768, 1024 pixels.
- **Maximum inference steps**: increased to 25.
- **Speed enhancements**:
  - 5.7× speed using OpenVINO (2 steps, Tiny AutoEncoder).
  - 1.4× speed boost with Tiny Auto Encoder for SD (TAESD).
  - Fast 1‑step inference for SDXL Turbo.
- **Model compatibility**:
  - LCM‑LoRA support for fine‑tuned Stable Diffusion 1.5 or SDXL models.

## 📅 Recent Updates
| Date | Update |
|------|--------|
| 2026-10-31 | Added Fibo 2.0 Edit Turbo support (OpenVINO, INT4), instruction‑based image editing (4 steps) |
| 2026-10-25 | Added FLUX.3 Image Klein support (OpenVINO, INT4), text‑to‑image and image editing (2 to 4 steps) |
| 2026-10-18 | Added Iris 3B Turbo OpenVINO support for pixel‑space image generation (No VAE) |
| 2026-07-05 | Added bonsai image (1 bit) GGUF support, Flux2 Klein GGUF support |
| 2026-06-21 | Added FLUX.2‑klein‑4B support (OpenVINO), image editing support, photo restoration, colorization (2 to 4 steps) |
| 2025-12-22 | FastSD engine integrated into Intel's OpenVINO™ AI Plugins for GIMP |
| 2025-05-17 | Added SANA Sprint (OpenVINO) support, Tiny AutoEncoder 1.3 (Mocha Croissant) support |
| 2024-11-03 | Added Intel Core Ultra Series 2 (Lunar Lake) NPU support |
| 2024-10-02 | Added GGUF diffusion model (Flux) support |
| 2024-09-03 | Added Intel AI PC GPU, NPU support |

## 🚀 Availability
FastSD CPU is available for use on CPUs that meet the Python 3.10+ requirement and can be accessed through Intel's OpenVINO AI Plugins, including integration with GIMP.

## 💡 Why It Matters
The combination of OpenVINO acceleration, Tiny AutoEncoder, and LCM‑LoRA enables faster, lower‑step inference for Stable Diffusion models on commodity hardware, expanding accessibility for developers and artists without dedicated GPUs.

#FastSD #OpenVINO #StableDiffusion

---

*Source: [rupeshs/fastsdcpu](https://github.com/rupeshs/fastsdcpu)*
