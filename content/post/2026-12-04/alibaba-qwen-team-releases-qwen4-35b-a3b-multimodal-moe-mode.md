---
title: "Alibaba Qwen Team Releases Qwen4-35B-A3B Multimodal MoE Model"
slug: "alibaba-qwen-team-releases-qwen4-35b-a3b-multimodal-moe-model"
description: "The Alibaba Qwen Team has released Qwen4-35B-A3B on Hugging Face, a natively multimodal Mixture-of-Experts model featuring a 1M token context window and Apache-2.0 licensing."
date: 2026-12-04T22:07:22+05:30
tags: [Qwen, MachineLearning, Multimodal, HuggingFace, MoE]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Computer Vision"]
image: "https://huggingface.co/blog/assets/qwen4/thumbnail.png"
author: "Shoubhik Banerjee"
draft: false
---

# Alibaba Qwen Team Releases Qwen4-35B-A3B Multimodal MoE Model

The Alibaba Qwen Team has released Qwen4-35B-A3B on Hugging Face, a natively multimodal Mixture-of-Experts model featuring a 1M token context window and Apache-2.0 licensing.

## 🔍 Overview
- Natively multimodal Mixture-of-Experts (MoE) model
- ~35B main parameters and ~3.8B active parameters per token
- ~20.5B Per-Layer N-gram Embedding (PLE) parameters (~56B total)
- Supports native text, image, and video inputs with text output
- 1M token native context window
- Licensed under Apache-2.0

## 🧩 How it works
The text decoder repeats the same four-layer pattern ten times:
- The first three layers use Gated DeltaNet, which updates a fixed-size memory as it reads each token.
- The fourth uses Qwen Sparse Attention (QSA), which lets the current token look back at individual tokens from anywhere in the context.
- An indexer groups tokens in groups of four, averages their keys, and picks up to 512 groups per query, granting up to 2,048 selected tokens plus up to three more at the end.
- Each token starts with four copies of its 2,048-dimensional embedding as four residual streams, mixed by learned gates before attention or MoE blocks.
- The second decoder layer houses a per-layer embedding table (PLE) with 20.5B parameters, where each token reads 16 rows (eight for the last two tokens, eight for the last three tokens).
- A vision transformer processes images in 16 × 16 patches (merging 2 × 2 spatial patches into one visual token) and samples videos at 2 frames per second in frame pairs.

## ⚙️ Key details
- Architecture: Multimodal MoE with 256 routed experts, ~35B parameters with ~3.8B active, plus ~20.5B per-layer n-gram embeddings
- Checkpoints: BF16, FP8, OMLX, GGUF quantized versions
- Inference: Multi-Token Prediction (MTP) drafter for GGUF and OMLX, adjustable reasoning_effort levels ("xhigh", "high", "low", "off")

## 🚀 Availability
Day-0 support is available across multiple platforms and tools:
- transformers
- llama.cpp / Llama App
- vLLM
- SGLang
- TRL
- Inference Providers
- Inference Endpoints
- Checkpoints on Hugging Face

## 💡 Why it matters
Qwen4-35B-A3B punches way above its size and class across various benchmarks, comparing favorably to the much larger Qwen 3.8 Flash Next and performing even better in some tasks.

![figure](https://huggingface.co/buckets/huggingface-projects/qwen-release-assets/resolve/qwen4-arch.png)

![figure](https://huggingface.co/buckets/huggingface-projects/qwen-release-assets/resolve/qwen-frontier-list-benchmarks.png)

#Qwen #MachineLearning #Multimodal #HuggingFace #MoE

---

*Source: [Welcome Qwen 4: Cutting-edge intelligence on-device](https://huggingface.co/blog/qwen4)*
