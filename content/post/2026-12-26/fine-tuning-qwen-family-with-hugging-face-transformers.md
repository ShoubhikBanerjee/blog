---
title: "Fine‑Tuning Qwen Family with Hugging Face Transformers"
slug: "finetuning-qwen-family-with-hugging-face-transformers"
description: "Hugging Face Transformers now supports fine‑tuning the entire Qwen family, from Qwen2‑VL to Qwen4, with a consistent environment and training pipeline."
date: 2026-12-26T12:08:43+05:30
tags: [HuggingFace, Qwen, FineTuning, Transformers, Multimodal]
categories: ["AI", "Machine Learning", "Deep Learning", "Computer Vision", "Natural Language Processing"]
image: "https://avatars.githubusercontent.com/u/67885786?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Fine‑Tuning Qwen Family with Hugging Face Transformers

Hugging Face Transformers now supports fine‑tuning the entire Qwen family, from Qwen2‑VL to Qwen4, with a consistent environment and training pipeline.

## 🔧 Setup
- Fresh Python 3.11 environment on Linux x86‑64 with an NVIDIA driver compatible with CUDA 12.8.
- Run commands from the repository root.
- All model families use the same `requirements.txt`.
- Older Docker images may need their packages updated.
- Command sequence:
  ```bash
  python3.11 -m venv .venv
  source .venv/bin/activate
  python -m pip install -r requirements.txt
  python -m pip check
  ```
- Alternatively, create the same environment with Conda:
  ```bash
  conda env create -f environment.yaml
  conda activate train
  ```

## ⚙️ Training Options
- Supervised fine‑tuning (SFT)
- Classification
- Direct preference optimization (DPO)
- Group relative policy optimization (GRPO)

## 📦 Dependencies
- PyTorch / Triton 2.8.0 / 3.4.0 CUDA training.
- Transformers 5.26.0 with native multimodal models, including `qwen4_moe`.
- Flash Attention 2 is optional.
- For Qwen2‑VL, Qwen2.5‑VL, and Qwen3‑VL, install Flash Attn after PyTorch with `python -m pip install flash-attn --no-build-isolation` or set `--disable_flash_attn2 True` to use SDPA.
- Qwen3.5 family and Qwen4 automatically select SDPA for full attention.
- Linear attention uses a separate kernel.
- Transformers can fall back to PyTorch on unsupported devices.
- A `causal_conv1d` fallback warning concerns an optional convolution kernel.

## 🧠 Attention Mechanisms
| Model Family | Attention Selection |
|--------------|---------------------|
| Qwen2‑VL, Qwen2.5‑VL, Qwen3‑VL | Flash Attn (after PyTorch) or SDPA via `--disable_flash_attn2` |
| Qwen3.5 Series, Qwen4 | SDPA automatically selected |
| Linear attention | Separate kernel |

## 🔍 New Features (2026/12/26)
- Support for Qwen4.
- Template‑aware reasoning history.
- Distributed vision LoRA checks on the shared Transformers 5.26 stack.

## 🛠️ Updates
- 2026/05/18: Upgrade to `liger_kernel==0.8.0`.
- 2026/03/07: Reasoning mode training for Qwen3‑VL and Qwen3.5.
- 2026/03/07: Support for Qwen3.5 Series.
- 2026/03/07: Support for Qwen3‑VL classification.

#HuggingFace #Qwen #FineTuning #Transformers #Multimodal

---

*Source: [2U1/Qwen-VL-Series-Finetune](https://github.com/2U1/Qwen-VL-Series-Finetune)*
