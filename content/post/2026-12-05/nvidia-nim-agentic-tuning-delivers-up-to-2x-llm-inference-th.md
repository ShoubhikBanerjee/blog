---
title: "NVIDIA NIM Agentic Tuning Delivers Up to 2x LLM Inference Throughput"
slug: "nvidia-nim-agentic-tuning-delivers-up-to-2x-llm-inference-throughput"
description: "NVIDIA has released updated tuning configurations for NVIDIA NIM microservices, achieving up to 2x output-token throughput per GPU on open models compared to default open-source engine..."
date: 2026-12-05T06:14:28+05:30
tags: [NVIDIA, NIM, LLMInference, Optimization, GPU]
categories: ["AI", "Machine Learning", "System Optimization", "Hardware"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2024/11/nim-microservices-fine-tuning-featured-660x370.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA NIM Agentic Tuning Delivers Up to 2x LLM Inference Throughput

NVIDIA has released updated tuning configurations for NVIDIA NIM microservices, achieving up to 2x output-token throughput per GPU on open models compared to default open-source engine configurations. These optimizations were developed using an agentic, measurement-gated workflow and are now available on NVIDIA Blackwell and NVIDIA Hopper GPUs. The performance gains are validated against specific latency and reliability constraints, ensuring that throughput improvements do not compromise service quality at the operating point.

## 🔍 Benchmark Methodology
The evaluation focused on maximizing average output-token throughput per GPU under strict latency and reliability limits. The benchmarking process utilized NVIDIA Dynamo AIPerf to test two specific traffic workloads:
*   **Agentic workloads:** Approximately 64K input tokens and 400 output tokens.
*   **Multiturn chat workloads:** Approximately 8K input tokens and 1K output tokens.

To ensure a controlled comparison, the model checkpoint, precision, tensor parallelism (TP), and context length were fixed so that only the runtime configuration varied. Operating points were required to meet the following thresholds in every repeated run:
*   Mean inter-token latency (ITL) of 20 ms or lower.
*   Mean time to first token (TTFT) of 10 s or lower.
*   Fewer than 1% request errors.

## ⚙️ Tuning Techniques and Results
The tuning process adjusted variables such as KV cache data type, batched token budgets, CUDA graph capture sizes, kernel backends, and speculative decoding to match the model’s architecture, GPU hardware, and traffic workload. Across 37 models benchmarked on NVIDIA B200, H200, and GB300 NVL72 systems, NIM tuning delivered a geometric mean of 1.39x throughput over the default open-source engine.

Specific model performance highlights include:

| Model | Configuration | Throughput Gain | ITL | TTFT | Base vLLM Recipe |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Gemma 4 26B A4B | 1x H200 (TP1, BF16) | 2.0x | 14.5 ms | 1.2 s | 258 tok/s/GPU |
| Llama-3.1-8B-Instruct | GB300 NVL72 (TP1, NVFP4) | 1.96x | 15.4 ms | 334 ms | 1027 tok/s/GPU |
| Nemotron 3.5 Lightning 30B | 1x B200 (TP1, BF16) | 1.88x | 11.8 ms | 1.5 s | 3035 tok/s/GPU |
| GPT-OSS-120B | 1x B200 (TP1, MXFP4 KV) | 1.82x | 7.1 ms | 278 ms | 1291 tok/s/GPU |

Hardware and model architecture significantly influence the bottleneck. For instance, Mistral Small 4 saw a 1.63x gain on B200 but no gain on H200, while Nemotron 3 Super gained more on H200 (1.71x) than B200 (1.47x). B200’s higher memory bandwidth benefits dense models through larger batching headroom, whereas H200 environments benefit MoE models more from speculative decoding.

## 💡 Impact of Speculative Decoding
Speculative decoding techniques, including Multi-token prediction (MTP), EAGLE3, and DSpark draft models, allow the engine to emit multiple accepted tokens per decode step. This enables the system to support higher concurrency within the same ITL budget, increasing tokens per GPU. Even without speculative decoding, gains were observed through other optimizations. For example, Llama 3.1 8B Instruct achieved 1.96x on GB300 and 1.84x on B200 using FP8 KV cache, which halves storage relative to BF16 to allow larger batches, alongside compiler fusions and larger CUDA graph captures to reduce launch overhead.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2024/11/nim-microservices-fine-tuning-featured-1024x576.jpg)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/nim-tuning-125118-figure-1.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/nim-tuning-125118-figure-2.webp)

#NVIDIA #NIM #LLMInference #Optimization #GPU

---

*Source: [How NVIDIA NIM Tuning Delivers 2x Throughput for Open Models | NVIDIA Technical Blog](https://developer.nvidia.com/blog/how-nvidia-nim-tuning-delivers-2x-throughput-for-open-models/)*
