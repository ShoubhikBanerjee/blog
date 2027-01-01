---
title: "MLX Enables GPT-2 Training and Fine-tuning on Mac and Linux GPUs"
slug: "mlx-enables-gpt-2-training-and-fine-tuning-on-mac-and-linux-gpus"
description: "MLX now supports training OpenAI's GPT-2 models or custom GPT-style models from scratch, finetuning them, and sampling from OpenAI's pretrained GPT-2 checkpoints on Mac GPUs. The framework also..."
date: 2027-01-01T18:07:03+05:30
tags: [MLX, GPT2, LLM, MacGPU, CUDA, MachineLearning]
categories: ["AI", "Machine Learning", "Hardware Acceleration", "Natural Language Processing"]
image: "https://avatars.githubusercontent.com/u/22207345?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# MLX Enables GPT-2 Training and Fine-tuning on Mac and Linux GPUs

## 🔍 Overview
MLX now supports training OpenAI's GPT-2 models or custom GPT-style models from scratch, finetuning them, and sampling from OpenAI's pretrained GPT-2 checkpoints on Mac GPUs. The framework also extends to Linux systems equipped with NVIDIA GPUs.

## ⚙️ Key Details
* **Platform Support**: Runs on Mac GPUs and Linux with NVIDIA GPUs by installing `mlx[cuda12]`. Additional installation of `nvidia-cuda-runtime-cu12` and `nvidia-cuda-cccl-cu12` is required if the CUDA toolkit is missing, with `CUDA_HOME` pointing to a directory containing the necessary headers.
* **Baby GPT Training**: A 6-layer, 6-head, 384-dim model (30M parameters) with a 256-token context was trained on the "tiny shakespeare" dataset.
  * An M5 Max processes this model at 58K tokens/second, completing 600 iterations in under 4 minutes.
  * An RTX 5090 using MLX's CUDA backend achieves 185K tokens/second.
  * The best validation loss of 4.80 occurred at iteration 350, after which the model began to overfit due to the dataset size of 300K BPE tokens.
  * Only the best checkpoint is written to the output directory, with loss curves evaluated on 200 train and 200 val batches with dropout disabled.
* **GPT-2 Checkpoint Compatibility**: `sample.py` loads OpenAI GPT-2 checkpoints (`gpt2`, `gpt2-medium`, `gpt2-large`, `gpt2-xl`) from the Hugging Face Hub. The MLX model reproduces Hugging Face `transformers` GPT-2 logits to within 2e-4 on a logit scale of about 160.
* **Fine-tuning Performance**: Starting from the 124M GPT-2 checkpoint, fine-tuning on Shakespeare reduced the validation loss from 3.98 to 3.34 in 20 iterations.
* **Large-Scale Training**: Training a 124M GPT-2 model on OpenWebText requires preparing a dataset of approximately 54GB in the Hugging Face cache and 17GB of tokens.

## 🧩 How It Works
The training pipeline uses several specific technical implementations:

* **Gradient Handling**: Gradients are clipped to a norm of 1.0, and AdamW applies weight decay only to matmul weights and embeddings, excluding biases and LayerNorm scales, consistent with PyTorch.
* **Learning Rate**: Linear warmup transitions to cosine decay down to `min_lr`, similar to nanoGPT.
* **Batching**: Each micro-step of gradient accumulation draws a fresh batch, meaning `batch_size * gradient_accumulation_steps * context_size` tokens are processed per optimizer step.
* **Attention and Output**: Attention uses `mx.fast.scaled_dot_product_attention` with a causal mask for inference, while training with dropout requires an explicit attention matrix. The output projection is tied to the token embedding.
* **Sampling and Compilation**: Sampling utilizes a KV cache, and the training step is compiled with `mx.compile` (can be disabled with `--compile=False`).
* **Checkpointing**: A checkpoint is written when validation loss improves, or at every evaluation interval if `--always_save_checkpoint=True` is set. Resuming training includes optimizer state via `--init_from=resume`.

#MLX #GPT-2 #LLM #MacGPU #CUDA #MachineLearning

---

*Source: [vithursant/nanoGPT_mlx](https://github.com/vithursant/nanoGPT_mlx)*
