---
title: "New Open LLM Architectures: The Shift Towards Sparse Attention Hybrids"
slug: "new-open-llm-architectures-the-shift-towards-sparse-attention-hybrids"
description: "In the second half of 2026, a notable shift has occurred in Large Language Model (LLM) architecture, with a 50/50 split emerging between models that are 'some full attention' hybrids and those that..."
date: 2026-12-19T22:07:48+05:30
tags: [OpenWeights, LLM, SparseAttention, ModelArchitecture, LongContext]
categories: ["AI", "Machine Learning", "LLM Architectures", "Open Source", "Artificial Intelligence"]
image: "https://substackcdn.com/image/fetch/$s_!lb_1!,w_1200,h_675,c_fill,f_jpg,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1050617f-6dc3-46d0-8dec-0d3981fd9605_2912x1632.png"
author: "Shoubhik Banerjee"
draft: false
---

# New Open LLM Architectures: The Shift Towards Sparse Attention Hybrids

In the second half of 2026, a notable shift has occurred in Large Language Model (LLM) architecture, with a 50/50 split emerging between models that are "some full attention" hybrids and those that do not use full attention at all. This trend follows a 2025 transition where many full attention models were joined by "some full attention" hybrids.

## 🧩 Architecture Details
The recent release of ten open LLM architectures highlights a variety of attention mechanisms and module combinations:

| Model | Parameters | Architecture Details |
|---|---|---|
| Kolibri-1 | 78B | Classic Grouped Query Attention (GQA) and Sliding Window Attention (SWA) |
| Ling 3.1 Flash | 560B | Kimi Delta Attention and gated Multi-head Latent Attention (MLA) inspired by DeepSeek |
| Muse Spark Open | 816B | Classic GQA + SWA with an added LatentMoE |
| Nemotron 3.5 Super VL | 120B | Mamba-2 layers combined with eight attention layers; LatentMoE |
| Dory1.0 | 4B | Looped transformer design |
| Reflection Beam | 501B | GQA + SWA architecture |
| Recursive Flint | 40B | Standard MoE with GQA and SWA (from company "Recursive") |
| MiniMax M3.1-Flash | 428B | MiniMax Sparse Attention module |
| LFM3 | 1.7B | Hybrid mixing short convolutions and attention |
| Mistral Large 4 | 1T | Combines MLA with sparse attention |

## 💡 Implications for Long Context and Agents
The move away from full attention in a portion of the model landscape is driven by the need to make long contexts cheaper to use. The main implications include:
- **Reduced Computation:** Sparse attention and similar methods select tokens or blocks from the context, performing expensive attention operations only on that subset, while still retrieving information from distant positions.
- **Lower Memory Retention:** Some architectures utilize recurrent layers, such as Gated DeltaNet, to maintain a fixed-size state rather than storing the full context.
- **Use Case Suitability:** These architectures are more suitable for long documents, conversations, large code bases, and agent use cases that rely on a high volume of tool calls.

## 📈 The State of Pre-Training
Transparency from a closed lab, specifically OpenAI, backs the fact that pre-training is not plateauing. While pre-training is not plateauing, it is described as "boring," with the primary focus shifting to Reinforcement Learning with Verifiable Rewards (RLVR) for reasoning and agent harnesses. Pre-training's role is to equip the model with knowledge.

It is noted that US open-weight models and Chinese open-weight models are mutually beneficial; US models would not be as good without Chinese models and vice versa. Additionally, proprietary models are improved and made cheaper by the existence of open-weight models.

![figure](https://substackcdn.com/image/fetch/$s_!VnmR!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa2af4d4b-07fb-4ebc-b399-e968391f86d9_4644x4644.png)

![figure](https://substackcdn.com/image/fetch/$s_!RZYP!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3688b808-178a-4808-a5a5-3312b71c895c_2002x1384.png)

![figure](https://substackcdn.com/image/fetch/$s_!O_3A!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff3912cff-1256-43f6-b61a-0d7a9728dcd9_1842x770.png)

#OpenWeights #LLM #SparseAttention #ModelArchitecture #LongContext

---

*Source: [Looped Transformers, Qwen4 on the DGX Spark, and the Open-Weight Gap](https://magazine.sebastianraschka.com/p/roundup-looped-transformers-qwen4)*
