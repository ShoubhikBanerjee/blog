---
title: "TESS: Template-Enhanced Speculative Sampling for High-Performance LLM Inference"
slug: "tess-template-enhanced-speculative-sampling-for-high-performance-llm-inference"
description: "Autoregressive decoding in large language models leads to high costs and slow inference speeds. To address this, researchers have proposed TESS (Template-Enhanced Speculative Sampling), an approach..."
date: 2026-12-10T22:09:02+05:30
tags: [LLM, Inference, SpeculativeSampling, vLLM, MachineLearning]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Natural Language Processing"]
author: "Shoubhik Banerjee"
draft: false
---

# TESS: Template-Enhanced Speculative Sampling for High-Performance LLM Inference

Autoregressive decoding in large language models leads to high costs and slow inference speeds. To address this, researchers have proposed TESS (Template-Enhanced Speculative Sampling), an approach that speeds up inference without any extra training or memory overhead.

## 🧩 How it works
- Observes that in many fields, such as finance and medicine, a large portion of the output is fixed and follows a specific template.
- Uses fixed sections as draft tokens and verifies them in a single forward pass with the target model.
- Features a matching-based design that provides users with the flexibility to define custom suggested tokens, extending acceleration to partially predictable outputs.
- Implemented within the vLLM engine to provide a simple solution that works alongside existing tools.

## 🚀 Availability
- Submitted on 9 Dec 2026 under the title "TESS: Template-Enhanced Speculative Sampling for High-Performance LLM Inference."

## 💡 Why it matters
- Experiments on Llama-3.1, DeepSeek R1, and Qwen3 show that TESS achieves a speedup of 1.1x to 4.6x.
- Acceleration improves as the template contains more fixed content.
- On general benchmarks like SOB, TESS provides a basic speed increase of about 50%.
- In cases with a low ratio of fixed content, TESS maintains a close level of performance to EAGLE-3, and significantly outperforms it as the number of fixed fields increases.

#LLM #Inference #SpeculativeSampling #vLLM #MachineLearning

---

*Source: [HiDraft: Long Context Speculative Decoding with Hierarchical Drafter KV](https://arxiv.org/abs/2612.14420v1)*
*Source: [TESS: Template-Enhanced Speculative Sampling for High-Performance LLM Inference](https://arxiv.org/abs/2612.14213v1)*
