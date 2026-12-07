---
title: "ComfyUI-RMBG v3.5.0 adds AlphaAnything and expanded model support"
slug: "comfyui-rmbg-v3-5-0-adds-alphaanything-and-expanded-model-support"
description: "ComfyUI-RMBG, a custom node for advanced image background removal and segmentation in ComfyUI, has reached version 3.5.0, introducing new capabilities for extracting translucent foregrounds and..."
date: 2026-12-07T22:12:04+05:30
tags: [ComfyUI, ImageSegmentation, BackgroundRemoval, OpenSource, ComputerVision]
categories: ["AI", "Computer Vision", "Image Processing", "Open Source Tools", "AI Development"]
image: "https://avatars.githubusercontent.com/u/129358391?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# ComfyUI-RMBG v3.5.0 adds AlphaAnything and expanded model support

ComfyUI-RMBG, a custom node for advanced image background removal and segmentation in ComfyUI, has reached version 3.5.0, introducing new capabilities for extracting translucent foregrounds and expanding its library of supported models.

## 🔍 Overview
The tool is designed for background removal and segmentation of objects, faces, clothes, and fashion items. It utilizes a diverse array of models to handle tasks ranging from standard background removal to fine-grained segmentation. The latest update synchronizes 7-language UI translations across all 50 nodes.

## 🧩 How it works
The node integrates multiple architectures to process images. New features in v3.5.0 include:
* **AlphaAnything (RMBG)**: Extracts translucent foregrounds (glass, hair, fur, smoke) or clean background layers from photos (`i2rgba`). It can also generate transparent PNG assets directly from text (`t2rgba`).
* **BEN3 Model Support**: Integration for the `BEN3` model hosted on Hugging Face.
* **Real-time Background Replacement**: Incorporates real-time replacement and instant VRAM unloading.
* **Enhanced Edge Detection**: Improves accuracy for fine details.

## ⚙️ Key details
The update builds on a recent series of releases that enhanced performance and model support:
* **v3.4.0 (2026/11/23)**: Added `RMBG-3.0` for studio-grade soft transparency on fine hair, fur, and glass. Introduced `MultiMatte` for prompt-guided soft alpha cutouts. Synchronized 7-language UI translations across all 49 nodes.
* **v3.3.1 (2026/11/16)**: Maintained update.
* **v3.3.0 (2026/10/20)**: Added interactive multi-layer compositing canvas, VRMBG for video matting, and FeyNoBg for ultra-fine matting. Overhauled YOLO Segmentation and rebuilt Florence-2 on native local PyTorch for offline use.
* **v3.2.0 (2026/09/30)**: Upgraded to `SAM3 Multiplex` with native `safetensors` support. Added `unload_model` toggles, Resolution Selectors, and Apple Silicon (MPS) GPU acceleration. Optimized ComfyUI startup time from ~15s to <0.1s.

## 📊 Supported Models
The tool supports the following models across various versions:

| Model | Capability |
| :--- | :--- |
| AlphaAnything | Translucent foreground extraction, text-to-transparent PNG |
| RMBG-3.0 | Studio-grade soft transparency on fine hair, fur, glass |
| MultiMatte | Prompt-guided soft alpha cutouts |
| BEN3 | General background removal |
| VRMBG | Flicker-free sequential video matting |
| FeyNoBg | Ultra-fine matting for hairs and semi-transparent subjects |
| SAM3 | Multiplex segmentation with native safetensors support |
| Florence-2 | Native local PyTorch architecture, 100% offline |
| BiRefNet | Fine-tuned via Lucida for transparent objects, VFX |
| Lucida | BiRefNet fine-tune for transparent objects, logos, illustrations |

## 🚀 Availability
The tool is available as a ComfyUI custom node. Developers can access update logs and workflow examples via the project's GitHub repository.

#ComfyUI #ImageSegmentation #BackgroundRemoval #OpenSource #ComputerVision

---

*Source: [1038lab/ComfyUI-RMBG](https://github.com/1038lab/ComfyUI-RMBG)*
