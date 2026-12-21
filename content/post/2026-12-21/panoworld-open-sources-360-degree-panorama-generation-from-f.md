---
title: "PanoWorld Open-Sources 360-Degree Panorama Generation from Floorplans"
slug: "panoworld-open-sources-360-degree-panorama-generation-from-floorplans"
description: "PanoWorld has been released as an open-source project, providing a pipeline for generating consistent, whole-house 360-degree panoramas using floorplan-guided viewpoints and style references. The..."
date: 2026-12-21T06:07:19+05:30
tags: [PanoWorld, ComputerVision, 3DGeneration, SIGGRAPHAsia, OpenSource]
categories: ["AI", "Computer Vision", "3D Graphics", "Generative AI"]
image: "https://avatars.githubusercontent.com/u/37108754?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# PanoWorld Open-Sources 360-Degree Panorama Generation from Floorplans

PanoWorld has been released as an open-source project, providing a pipeline for generating consistent, whole-house 360-degree panoramas using floorplan-guided viewpoints and style references. The system was conditionally accepted as a Conference Paper to SIGGRAPH Asia 2026.

## 🧩 How It Works
The PanoWorld pipeline couples high-fidelity 2D panorama generation with an explicit renderable 3D Gaussian Splatting (3DGS) memory state. The process involves two main components:
*   **PanoWorld-LRM**: Handles multi-view panoramic LRM reconstruction and 3DGS export. Its training uses DDP with image, perceptual, opacity, and position-depth supervision.
*   **2D Generator**: Utilizes LoRA training and native Diffusers inference based on Qwen-Image-Edit.

The full inference process is a progressive, multi-node generation that combines LRM renders with the 2D Generator within a single Python pipeline.

## ⚙️ Key Details
The repository provides a unified environment for both the PanoWorld-LRM and the 2D Generator, requiring no separate setups. The fixed `requirements.txt` has been validated with Python 3.10, CUDA 12.1, and NVIDIA H200 or A100-class GPUs.

Users can execute inference in three modes, with download sizes varying by task:

| Task Mode | Command | Download Size |
| :--- | :--- | :--- |
| LRM inference at 1024x512 | `bash scripts/download_weights.sh lrm-1024` | 5.0 GB |
| LRM inference at 2048x1024 | `bash scripts/download_weights.sh lrm-2048` | 5.0 GB |
| 2D Generator LoRA training (Qwen base only) | `bash scripts/download_weights.sh base` | 57.7 GB |
| 2D Generator inference (Qwen + both LoRAs) | `bash scripts/download_weights.sh generator` | 58.8 GB |
| Default multi-node inference (2048x1024 LRM + generator) | `bash scripts/download_weights.sh full` | 63.7 GB |

A fresh install of all released checkpoints into `model_ckpt/` totals approximately 68.7 GB. Third-party control models are separate from these checkpoints and require a one-time preparation step for 2D and full inference. After inference, scripts automatically report mean PSNR, SSIM, and LPIPS scores for all exported GT/rendered panorama pairs.

## 🚀 Availability
The PanoWorld-v1.0 codebase is now available, including training and inference code for both components. The project also released:
*   A 2D Generator LoRA checkpoint on Hugging Face.
*   PanoWorld-LRM inference code and `1024x512` / `2048x1024` checkpoints.
*   RealSee3D evaluation data.
*   Processed RealSee3D and 3D-FRONT training data (to be released soon).

The repository includes one-command scripts, demo manifests under `data_list/`, sample assets under `examples/`, and a lightweight WebGL panorama viewer.

#PanoWorld #ComputerVision #3DGeneration #SIGGRAPHAsia #OpenSource

---

*Source: [jjrCN/PanoWorld](https://github.com/jjrCN/PanoWorld)*
