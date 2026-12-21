---
title: "ComfyUI-Easy-Install launches portable ComfyUI setup with EZi Desktop"
slug: "comfyui-easy-install-launches-portable-comfyui-setup-with-ezi-desktop"
description: "ComfyUI-Easy-Install provides a one-click portable solution for setting up ComfyUI on Windows. The tool installs a ready-to-use environment with its own Python, nodes, and the EZi Desktop interface,..."
date: 2026-12-21T18:07:46+05:30
tags: [ComfyUI, NVIDIA, Windows, AI, Portable]
categories: ["AI", "AI Development", "Tools & Infrastructure", "Image Generation"]
image: "https://avatars.githubusercontent.com/u/36665424?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# ComfyUI-Easy-Install launches portable ComfyUI setup with EZi Desktop

## 🔍 Overview
ComfyUI-Easy-Install provides a one-click portable solution for setting up ComfyUI on Windows. The tool installs a ready-to-use environment with its own Python, nodes, and the EZi Desktop interface, eliminating the need for manual configuration of Git, Python, PyTorch, and ComfyUI.

## 🧩 How it works
- **Portable Structure**: Python, ComfyUI, and models live in a single folder.
- **EZi Desktop**: Runs ComfyUI in its own window with a smart console and an Easy menu for managing add-ons, versions, and launch options.
- **EZi Launcher**: Allows users to start, update, open folders, and save/restore snapshots.
- **EZi Node Connect**: A mini puzzle game that runs while users wait for installations or renders.
- **Multiple Installations**: Each installation gets its own Desktop shortcut; if a port is in use, ComfyUI starts on the next free port.

## ⚙️ Key details
- **OS**: Windows 10 / 11, 64-bit
- **GPU**: NVIDIA RTX 20 series or newer
- **Driver**: NVIDIA 580 or newer recommended
- **RAM**: 8 GB minimum, 16 GB or more recommended
- **Disk**: At least 15 GB free plus space for models (SSD recommended)
- **Internet**: Required during installation

### Installed Components
| Component | Version/Detail |
| :--- | :--- |
| Git | Latest, only if missing |
| Python | 3.12.10 embedded, checksum verified |
| PyTorch | 2.11.0 + CUDA 13.0, or 2.8.0 + CUDA 12.8 |
| ComfyUI | Latest version |
| Add-ons | ComfyUI-Manager, Triton, ONNX Runtime GPU, llama-cpp-python |

## 🚀 Availability
- Available as **Pixaroma Community Edition**.
- Supports one-click add-ons including Nunchaku, SageAttention, FlashAttention, and InsightFace.
- Users with drivers below 580 receive CUDA 12.8 and Torch 2.8.0; updating the driver enables CUDA 13.0 and Torch 2.11.0.

#ComfyUI #NVIDIA #Windows #AI #Portable

---

*Source: [Tavris1/ComfyUI-Easy-Install](https://github.com/Tavris1/ComfyUI-Easy-Install)*
