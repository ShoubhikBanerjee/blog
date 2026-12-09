---
title: "Amazon Ergo open-weights model optimized for NVIDIA hardware"
slug: "amazon-ergo-open-weights-model-optimized-for-nvidia-hardware"
description: "Amazon has released Amazon Ergo, a new open-weights model from Amazon Frontier Model Research designed specifically for software engineering and long-running agentic workflows. The release includes..."
date: 2026-12-09T22:09:01+05:30
tags: [AmazonErgo, OpenWeights, AgenticAI, NVidia, SoftwareEngineering]
categories: ["AI", "Large Language Models", "GPU Optimization", "AI Agents", "Developer Tools"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/09/open-model-unbox-660x370.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon Ergo open-weights model optimized for NVIDIA hardware

Amazon has released Amazon Ergo, a new open-weights model from Amazon Frontier Model Research designed specifically for software engineering and long-running agentic workflows. The release includes detailed optimization work by NVIDIA engineers to improve execution on specific GPU architectures.

## 🧩 How it works

Amazon Ergo utilizes a Mixture of Experts (MoE) architecture that allows for high capacity with low active compute. 

*   The model contains 1.1 trillion total parameters, with 55 billion active parameters per token.
*   It features a context window of up to 1 million tokens.
*   The architecture consists of 64 layers.
*   Three out of every four layers use sliding-window attention over the most recent 512 tokens, while every fourth layer attends across the full context.
*   After one dense layer, each of the remaining 63 layers routes every token to 8 of 256 experts, plus one shared expert.
*   Only about 5% of the model’s parameters are active for any given token.

A companion draft model, Ergo DSpark, features about 3 billion parameters. It proposes several tokens at a time for the main model to verify, which can increase per-user speed at low to moderate concurrency.

## ⚙️ Key details

NVIDIA engineers collaborated with RadixArk and the SGLang team to reduce GPU execution overhead, improve communication across GPUs during expert execution, and reuse cached context across agent turns. Key optimization techniques include:

*   **MegaMoE**: Combines token dispatch, expert computation, and output combination in a single fused GPU kernel over NVIDIA NVLink.
*   **Hierarchical KV caching**: Retains reusable context in GPU and host memory.
*   **Prompt-encoding caching**: Avoids repeatedly tokenizing unchanged conversation history.

On an agentic coding workload, the model migrates a legacy application to a new framework version by updating code across many tool calls until the test suite passes. This was demonstrated running on 8 NVIDIA B200 GPUs.

| Platform | Throughput per GPU | Notes |
| :--- | :--- | :--- |
| Vera Rubin NVL72 | Up to 89,500 tokens/sec | Includes input, cached input, and output tokens |
| GB300 NVL72 | Up to 58,500 tokens/sec | Uses tuned SGLang configurations |

At high per-user token rates, Vera Rubin NVL72 delivers up to 10x the throughput per GPU and 6x the tokens per dollar compared with GB300 NVL72.

## 🚀 Availability

Amazon Ergo is available under the Amazon Ergo Open-Weights License. It supports agentic coding and long-horizon agent tasks. Deployment support is available through various software stacks:

*   **SGLang**: Supports Ergo on platforms including NVIDIA Vera Rubin NVL72 and NVIDIA Blackwell. The SGLang Ergo cookbook generates ready-to-run launch commands for supported platforms and deployment sizes, with options for speculative decoding and caching.
*   **vLLM**: The vLLM Ergo recipe provides deployment instructions and serving configurations for NVIDIA Blackwell GPUs, facilitating integration into existing vLLM environments.
*   **NVIDIA NIM**: An experimental NVIDIA SGLang Model-Free NIM container for Amazon Ergo packages the serving software to reduce setup work.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/amazon-ergo-throughput-vera-rubin-gb300.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/amazon-ergo-tokens-per-dollar-vera-rubin-gb300.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/09/open-model-unbox-1024x576.jpg)

#AmazonErgo #OpenWeights #AgenticAI #NVidia #SoftwareEngineering

---

*Source: [Scale Coding Agents with Amazon Ergo on NVIDIA Vera Rubin and NVIDIA Blackwell | NVIDIA Technical Blog](https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/)*
