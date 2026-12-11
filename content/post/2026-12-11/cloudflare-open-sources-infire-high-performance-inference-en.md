---
title: "Cloudflare open-sources Infire, high-performance inference engine"
slug: "cloudflare-open-sources-infire-high-performance-inference-engine"
description: "Cloudflare has open-sourced Infire, its high-performance inference engine, to share what it learned and collaborate with others interested in type-safe, memory-safe, high-performance inference."
date: 2026-12-11T22:18:39+05:30
tags: [AI, InferenceEngine, Cloudflare, GPU, OpenSource]
categories: ["AI", "Machine Learning", "AI Infrastructure", "Open Source"]
image: "https://blog.cloudflare.com/_emdash/api/media/file/01M9EA2KRJAMD7JVSNAS3FBEEX.png"
author: "Shoubhik Banerjee"
draft: false
---

# Cloudflare open-sources Infire, high-performance inference engine

Cloudflare has open-sourced Infire, its high-performance inference engine, to share what it learned and collaborate with others interested in type-safe, memory-safe, high-performance inference.

## 🔍 Overview
- Cloudflare introduced Infire last year as a solution to growing AI demand and GPU capacity needs.
- The engine was built to maximize throughput per GPU, allowing for fewer GPUs without sacrificing latency.
- Infire is open-sourced as a reference implementation, built in Rust for better control over batching, memory use, and CUDA kernels.

## 🧩 How it works
- Infire loads model weights onto GPUs, batches requests, manages the KV cache, and runs computations to generate output tokens.
- It supports models like Llama 4 Scout and Kimi K2.5, which require multiple GPUs for distribution of weights and computation.
- Kimi K2.5 uses Multi-head Latent Attention (MLA) as its attention mechanism, caching compact latent KV vectors and positional keys.
- Infire improves pipeline parallelism by interleaving requests for concurrent GPU stage work.

## ⚙️ Key details
- Infire achieved up to ~44% faster prefill and ~14% faster decode than SGLang 0.5.18 for Kimi K2.7 Code on 8x H200 GPUs.
- Its disaggregated setup includes a router, prefill server, and decode server, with RDMA-capable network interfaces.
- Prefill and decode servers run on dedicated machines with different topologies: TP4 / PP2 and TP8 / PP1 respectively.

## 🚀 Availability
- Infire is available as an open-source reference implementation at [https://github.com/cloudflareresearch/infire](https://github.com/cloudflareresearch/infire).

## 💡 Why it matters
- Infire's disaggregated architecture reduced p90 time per token by roughly 3x after Workers AI shifted production traffic to disaggregated serving.
- The open-sourcing of Infire aims to share knowledge and collaborate on high-performance inference.

![figure](https://blog.cloudflare.com/images/placeholder__cloudflare.png)

#AI #InferenceEngine #Cloudflare #GPU #OpenSource

---

*Source: [Open-sourcing Infire: Lessons from building an inference engine in Rust](https://blog.cloudflare.com/open-sourcing-infire/)*
