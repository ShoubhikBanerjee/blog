---
title: "Alibaba Releases Qwen4-35B-A3B and MiniMax Unveils M4"
slug: "alibaba-releases-qwen4-35b-a3b-and-minimax-unveils-m4"
description: "Alibaba released Qwen4-35B-A3B, a native multimodal MoE model licensed under Apache 2.0, while MiniMax released its new flagship model, M4."
date: 2026-12-05T18:06:40+05:30
tags: [Alibaba, Qwen4, MiniMax, MoE, OpenSourceAI]
categories: ["AI", "Large Language Models", "Model Architecture", "Benchmarks", "Hardware Optimization"]
image: "https://latent.space/og/card/post/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/3eb35d7b08f7ecc9afa3883c9d7250632d5f218073b4c897eb0e2d5406c25af8.png"
author: "Shoubhik Banerjee"
draft: false
---

# Alibaba Releases Qwen4-35B-A3B and MiniMax Unveils M4

Alibaba released Qwen4-35B-A3B, a native multimodal MoE model licensed under Apache 2.0, while MiniMax released its new flagship model, M4. 

## 🧩 How it works
* **Qwen4-35B-A3B Architecture**: 
    * 35B total parameters with 3B active parameters.
    * 1M-token native context.
    * 256 experts with 8 active per token.
    * Gated DeltaNet runs in 30 of 40 layers; Qwen Sparse Attention in the other 10.
    * Includes a 20B n-gram embedding and a 2B MTP module, totaling 57B parameters according to Artificial Analysis.
* **MiniMax M4 Architecture**:
    * 2.74T total parameters with 66B active.
    * Uses sparse attention in all 68 attention layers.

## ⚙️ Key details
| Model | Intelligence Index | Benchmark Scores | Cost per Task |
| :--- | :--- | :--- | :--- |
| Qwen4-35B-A3B | 25 | Terminal-Bench 4.1: +16, CritPt v2: +10, HLE-Diamond: -4 | $0.55 |
| MiniMax M4 | 47 | Terminal-Bench 4.1: 56% | $1.74 |

* **Qwen4-35B-A3B Comparisons**: 
    * Beats dense Qwen3.8-27B and matches Qwen3.8-Flash-Next at roughly one-third the size.
    * 5 points ahead of Inkling 2 Mini, Nanbeige4.3-33B, and Qwen3.8-27B on the Intelligence Index.
    * Ranks #11 among open models and #46 overall with 1087 points.
    * Matches Qwen3.8-Max (1088 points) but costs $0.10 vs $1.67 median per task.
    * Reports 61.8 vs 58.7 for Qwen3.8-Flash-Next on DeepSWE, though trails Flash-Next on Terminal-Bench.
* **Qwen4-35B-A3B Performance**: 
    * On DGX Spark with llama.cpp at Q4_K_M: ~55 tok/s vs 11.5 for Qwen3.8-27B (4.8x speed).
    * Peak RAM: 32.5 GB vs 20.2 GB for Qwen3.8-27B.
    * MTP works best with 2 draft tokens on Spark (~34% speedup) and 3 on M5 silicon.
    * GGUFs run in 18 GB of RAM; UD-Q4_K_XL scores 95.0% vs 95.3% for BF16 on a 300-question mix.
    * 12 GB VRAM quant is available for vLLM.
* **MiniMax M4 Performance**:
    * Ties Kimi K3.1 Pro on Intelligence Index.
    * Terminal-Bench 4.1 score rose from 2% to 56%.

## 💰 Pricing
* **Qwen4-35B-A3B**:
    * Input: $0.06 per 1M tokens.
    * Cache-hit: $0.003 per 1M tokens.
    * Output: $0.36 per 1M (Artificial Analysis) or $0.48 (Arena).

## 🚀 Availability
* **Qwen4-35B-A3B**:
    * Validated on single B300, GB200, and H200 GPUs, plus AMD MI355X with MXFP4 experts.
    * N-gram table resides in host RAM for vLLM.
    * Support shipped for transformers, llama.cpp, oMLX (Hugging Face), and Ollama.
    * TRL supports SFT, DPO, GRPO, and distillation.
    * A SkyRL + vLLM + Megatron stack produced bitwise-identical rollout and trainer logprobs with 0 mismatches out of 682,536 across 10 DAPO steps.

![figure](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/d678e379-25bb-4fee-abfc-955aba34ffb0/image.png?t=1796439138)

#Alibaba #Qwen4 #MiniMax #MoE #OpenSourceAI

---

*Source: [Anthropic joins OpenAI and MAI to shows its Pretraining Curve. — Latent Space](https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/)*
