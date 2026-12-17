---
title: "Run FP8 FLUX Models 3.3x Faster with TensorRT-RTX"
slug: "run-fp8-flux-models-3-3x-faster-with-tensorrt-rtx"
description: "NVIDIA has released an open-source workflow that accelerates FLUX diffusion models using TensorRT-RTX, achieving up to 3.30x faster image generation compared to standard PyTorch eager execution. This..."
date: 2026-12-17T22:13:15+05:30
tags: [NVIDIA, TensorRT, FLUX, DiffusionModels, FP8, PyTorch]
categories: ["AI", "Machine Learning", "Deep Learning", "Generative AI", "Computer Vision"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/torch-tensorrt-rtx-diffusion-featured-660x370.png"
author: "Shoubhik Banerjee"
draft: false
---

# Run FP8 FLUX Models 3.3x Faster with TensorRT-RTX

NVIDIA has released an open-source workflow that accelerates FLUX diffusion models using TensorRT-RTX, achieving up to 3.30x faster image generation compared to standard PyTorch eager execution. This approach reduces peak GPU memory by approximately 25% on NVIDIA RTX PRO 6000 Blackwell Workstation Edition hardware.

## 🧩 How it works
The workflow is designed to accelerate diffusion models using FP8 and NVFP4 precision formats. It consists of four steps: two standard Diffusers usage steps and two TensorRT RTX-specific steps totaling about 30 lines of code. 

*   **Model Preparation**: Loads the FLUX 3 Image Klein modular pipeline in BF16 without its prompt upsampler, then adds a transformer built from the FP8 checkpoint.
*   **Re-quantization and Calibration**: The `load()` method re-quantizes weights per tensor. On the first run, it calibrates activation ranges by generating one image for each of eight built-in captions. This calibration takes about 38 seconds and is cached for subsequent runs.
*   **Input Matching**: Builds a dictionary of sample inputs matching the shapes, data types, and arguments used at generation time (e.g., 1024×1024). The demo records these by running one denoising step with a forward pre-hook on the transformer.
*   **Export and Conversion**: Exports the transformer under Model Optimizer’s export mode so quantization layers lower to standard quantize operators recognized by TensorRT RTX. Prompt-length dimensions are marked as dynamic because FLUX 3 pads prompts to a multiple of 80 tokens. Additionally, `split_with_sizes` operations are rewritten as slices to accommodate dynamic lengths that Torch-TensorRT-RTX cannot convert.

## ⚙️ Key details
Performance and architectural differences between the two tested model variants are noted in the workflow:

| Feature | FLUX.2 Klein 4B | FLUX 3 Image Klein |
| :--- | :--- | :--- |
| **Weight Scales** | Static activation scales | Per-channel weight scales; no static activation scales |
| **License** | - | Gated under non-commercial FLUX Kommunity License |
| **Availability** | Black Forest Labs / Hugging Face | Black Forest Labs / Hugging Face |

*   **Precision Support**: TensorRT RTX runs FP8 matrix multiplies with static per-tensor scales. 
*   **Hardware Limitations**: NVFP4 is not supported on Ada Lovelace architecture; only the FP8 tutorial is applicable on those GPUs. 

## 🚀 Availability
The complete, runnable version of this workflow ships as a Jupyter notebook in the TensorRT RTX open source demo repository, released with TensorRT-RTX 1.7 and 1.8. 

**System Requirements:**
*   **Hardware**: NVIDIA RTX GPU with Blackwell or Ada Lovelace architecture, or NVIDIA RTX Spark or DGX Spark.
*   **Driver**: Up-to-date NVIDIA driver (tested with R620 U4 / 621.47).
*   **Software**: Python 3.11 or later with PyTorch 2.x built for CUDA 13, plus TensorRT-RTX 1.7+ and the Torch-TensorRT-RTX Python package.
*   **Models**: Access to FLUX.2 Klein 4B or FLUX 3 Image Klein FP8 and NVFP4 checkpoints from Hugging Face.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/torch-tensorrt-rtx-diffusion-featured-1024x576-png.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/image4-4.webp)

#NVIDIA #TensorRT #FLUX #DiffusionModels #FP8 #PyTorch

---

*Source: [Cut Diffusion Model Latency on RTX GPUs with Torch-TensorRT-RTX | NVIDIA Technical Blog](https://developer.nvidia.com/blog/cut-diffusion-model-latency-on-rtx-gpus-with-torch-tensorrt-rtx/)*
