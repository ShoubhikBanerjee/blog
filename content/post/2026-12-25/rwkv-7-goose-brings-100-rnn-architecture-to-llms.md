---
title: "RWKV-7 'Goose' Brings 100% RNN Architecture to LLMs"
slug: "rwkv-7-goose-brings-100-rnn-architecture-to-llms"
description: "RWKV-7 'Goose' has been released as a 100% RNN, linear-time, constant-space, attention-free architecture for large language models and multimodal applications, eliminating the need for a KV-cache."
date: 2026-12-25T12:08:06+05:30
tags: [RWKV, LLM, RNN, LinearTime, OpenSource]
categories: ["AI", "Machine Learning", "Language Models", "Neural Network Architecture", "Open-Source AI"]
image: "https://avatars.githubusercontent.com/u/33809201?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# RWKV-7 'Goose' Brings 100% RNN Architecture to LLMs

RWKV-7 "Goose" has been released as a 100% RNN, linear-time, constant-space, attention-free architecture for large language models and multimodal applications, eliminating the need for a KV-cache.

## 🔍 Overview

- RWKV (pronounced RwaKuv) is an RNN with strong LLM performance that can also be directly trained like a GPT transformer (parallelizable).
- RWKV-7 "Goose" combines the strengths of RNN and transformer: great performance, linear time, constant space (no KV-cache), fast training, infinite context length, and free sentence embedding.
- RWKV is a Linux Foundation AI project, making it entirely free.
- The RWKV runtime is already in Windows and Office.
- The RWKV website (rwkv.com) hosts 230+ papers training various RWKV models.

## 🧩 How It Works

- RWKV-7 is a meta-in-context learner: it test-time-trains its state on the context via in-context gradient descent at every token.
- The architecture uses different init, weight decay, and learning rate settings for each parameter, making it readily scalable and spike-free.
- PreLN LayerNorm is used instead of RMSNorm.
- Weight decay is applied only to large matrix parameters (projections), not to all parameters.
- The FLA RWKV-7 implementation is not yet aligned with the reference implementation and shows considerably worse performance.

## ⚙️ Key Details

| Model | Config | Parameters | State Parameters |
|---|---|---|---|
| RWKV-7 | V65536-L24-D1024 | 450.767872 M | 1.622016 M (constant) |
| Qwen3.5 | V248320-L24-D1024 | 752.393024 M | 5.050368 + 6.144×(T/1000) M (grows with context) |

RWKV-7 7.2B inference on RTX 5090 (fp16, always constant speed and VRAM):

- 145+ token/s — bsz 1 decoding
- 9650+ token/s — bsz 320 decoding
- 10250+ token/s — bsz 960 decoding
- 11289 token/s — bsz 1 prefill

Training (RWKV-7 7.2B bf16 on 4×8×H100, ctx 57344, DeepSpeed ZeRO-2 + gradcp): 305k tokens/s, 41.6% MFU. The default reference config requires only 1 GPU with 7 GB VRAM.

## 🚀 Availability

- RWKV Chat (local inference for mobile/desktop): rwkv.halowang.cloud
- RWKV App: github.com/RWKV-APP/RWKV_APP
- Mobile inference library: github.com/MollySophia/rwkv-mobile
- Reference implementation: github.com/BlinkDL/RWKV-LM/tree/main/RWKV-v7/train_temp
- Eval code (MMLU, MATH500, GPQA diamond, etc.): github.com/BlinkDL/Albatross/tree/main/faster3a_2605

## 💡 Why It Matters

- Constant space means no KV-cache grows with sequence length, keeping VRAM usage flat regardless of context size.
- Linear-time processing and constant decoding speed make it well suited for long-context and on-device workloads.
- As a Linux Foundation project, the model and runtime are free to use.
- The ability to train locally with as little as one 7 GB GPU lowers the barrier to experimentation.

#RWKV #LLM #RNN #Linear-Time #Open-Source

---

*Source: [BlinkDL/RWKV-LM](https://github.com/BlinkDL/RWKV-LM)*
