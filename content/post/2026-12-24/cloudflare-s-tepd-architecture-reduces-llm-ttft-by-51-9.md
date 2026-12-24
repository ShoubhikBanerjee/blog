---
title: "Cloudflare's TEPD Architecture Reduces LLM TTFT by 51.9%"
slug: "cloudflare-s-tepd-architecture-reduces-llm-ttft-by-51-9"
description: "Cloudflare introduced the tokenize-encode-prefill-decode (TEPD) disaggregation architecture to address performance challenges in serving frontier open-weight large language models on Workers AI. This..."
date: 2026-12-24T06:07:46+05:30
tags: [Cloudflare, WorkersAI, LLMs, Multimodal, Infrastructure]
categories: ["AI", "Machine Learning", "Cloud Computing", "AI Infrastructure", "Computer Vision"]
image: "https://blog.cloudflare.com/_emdash/api/media/file/01MAJ6HV0WYQWZKG79CXS8XZ7X.png"
author: "Shoubhik Banerjee"
draft: false
---

# Cloudflare's TEPD Architecture Reduces LLM TTFT by 51.9%

Cloudflare introduced the tokenize-encode-prefill-decode (TEPD) disaggregation architecture to address performance challenges in serving frontier open-weight large language models on Workers AI. This approach separates tokenization and vision encoding into independently scalable services, significantly improving time to first token (TTFT) and throughput for multimodal requests.

## 🔍 Overview
Cloudflare Workers AI hosts serverless endpoints for frontier open-weight LLMs, including GLM 5.3, Inkling 2 Small, Gemma 4 26B, and DeepSeek-V4.1-Flash-1214. As these models increasingly support multimodal inputs natively, serving them at scale introduced specific bottlenecks. Traditional inference pipelines often run tokenization on the CPU, which can contribute significantly to TTFT, particularly when large requests compete for tokenization resources. Additionally, multimodal input preprocessing and vision encoders compete with the language model for GPU resources, reducing the memory available for the KV cache and potentially causing out-of-memory errors when processing large inputs.

## 🧩 How it works
The TEPD architecture decouples preprocessing stages from the core inference stages:

- **Text Processing**: The system formats messages and parameters into a prompt using the model’s chat template. A CPU-based tokenizer breaks the text into tokens, each assigned a numerical ID. Images are represented by special placeholders.
- **Vision Processing**: An image processor resizes and normalizes images into a consistent tensor format and determines reserved token positions. A GPU-based vision encoder then converts the processed image into a sequence of embeddings. These vision embeddings have the same dimensionality as text embeddings, allowing them to be inserted into their reserved positions to form a single sequence.
- **Inference**: During prefill, the model uses attention to relate input parts and stores intermediate keys and values in the KV cache. During decode, the model reuses these representations without reprocessing the entire prompt.

## ⚙️ Key details
Cloudflare implemented this architecture to enable precise KV cache-aware routing without session affinity hints and to skip redundant image preprocessing on cached requests. The implementation details include:

- The tokenizer service runs entirely on CPUs.
- Just four single-GPU encoder replicas support the entire production deployment for DeepSeek-V4.1-Flash-1214.
- Decoupling stages across different pods allows requests to be processed in parallel, with each pool scaled independently to match traffic.

A three-tier caching strategy supports this workflow:

| Cache Type | Function |
| :--- | :--- |
| Image Metadata Cache | Avoids resizing and normalizing the same image again |
| Image Embeddings Cache | Avoids running the image through the vision encoder again |
| KV Cache | Avoids repeating prefill computation for already processed conversation history |

While Cloudflare uses Mooncake to share the KV cache across prefill pods, the image processor and vision encoder caches are local to individual pods. Previously, requests routed to a different pod could incur the cost of redundant preprocessing, significantly increasing TTFT for requests with many large images. TEPD disaggregation resolves this by allowing independent scaling and cache-aware routing.

## 🚀 Performance
In production, the TEPD architecture resulted in significant performance gains for DeepSeek-V4.1-Flash-1214:

- Reduced p95 TTFT by 51.9%.
- Served 24.2% more prompt tokens per second.

#Cloudflare #WorkersAI #LLMs #Multimodal #Infrastructure

---

*Source: [Beyond prefill-decode: scaling open-weight multimodal LLMs with TEPD disaggregation](https://blog.cloudflare.com/tepd-disaggregation/)*
