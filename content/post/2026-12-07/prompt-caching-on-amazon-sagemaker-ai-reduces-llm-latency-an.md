---
title: "Prompt Caching on Amazon SageMaker AI Reduces LLM Latency and Costs"
slug: "prompt-caching-on-amazon-sagemaker-ai-reduces-llm-latency-and-costs"
description: "AWS demonstrated how to use prompt caching with large language models on Amazon SageMaker AI using the SGLang Deep Learning Container and RadixAttention. This approach reuses intermediate key/value..."
date: 2026-12-07T22:12:04+05:30
tags: [AmazonSageMaker, PromptCaching, LLM, SGLang, AWS, Inference]
categories: ["AI", "Machine Learning", "Cloud Computing", "Generative AI", "Performance Optimization"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/23/ML-21433-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# Prompt Caching on Amazon SageMaker AI Reduces LLM Latency and Costs

AWS demonstrated how to use prompt caching with large language models on Amazon SageMaker AI using the SGLang Deep Learning Container and RadixAttention. This approach reuses intermediate key/value state for shared prompt prefixes to lower time-to-first-token and increase throughput.

## 🔍 Overview

Prompt caching allows an inference engine to keep the intermediate key/value (KV) state computed for a prompt prefix and reuse it on later requests that begin the same way. A cache hit skips the prefill work for the shared prefix, which lowers time-to-first-token (TTFT) and frees GPU capacity for more requests. This is particularly relevant for agentic systems where the prompt consists of system instructions, tool schemas, and few-shot examples (typically 2,000 to 20,000 tokens) followed by a user turn.

## 🧩 How it works

The setup utilizes SGLang's RadixAttention, which keeps cached KV in a radix tree keyed by token sequence. With a default page size of 1, matching is per token, allowing even partial matches of a shared prefix to be reused. This differs from vLLM Automatic Prefix Caching, which hashes fixed-size KV blocks (16 tokens by default); because vLLM only reuses full blocks that match, up to one block of the shared prefix may be recomputed.

| Feature | SGLang RadixAttention | vLLM Automatic Prefix Caching |
| :--- | :--- | :--- |
| Data Structure | Radix tree keyed by token sequence | Hashes of fixed-size KV blocks |
| Matching Granularity | Per token (default page size 1) | Fixed-size blocks (16 tokens by default) |
| Partial Matches | Reused | Not reused (up to one block recomputed) |
| Eviction | Not specified in evidence | Works per block |

## ⚙️ Key details

Benchmarks were performed on a single-GPU `ml.g5.xlarge` instance (24 GB GPU memory) using `DeepSeek-R1-Distill-Qwen-1.5B` and `DeepSeek-R1-Distill-Qwen-7B` deployed to SageMaker AI real-time endpoints. The following results compare performance with the cache on versus off:

*   **TTFT Reduction:** On a cache hit, TTFT dropped 86.3% for the 7B model with a 2,048-token shared prefix (from 530.3 ms to 72.6 ms) and 96.4% at 8,192 tokens.
*   **End-to-End Latency:** Including 32 decoded tokens, latency dropped 29.8% at 2,048 tokens and 64.6% at 8,192 tokens.
*   **Throughput:** Under concurrent load, one 7B endpoint sustained 6.26 requests/s with the cache on, compared to 1.56 requests/s with it off.
*   **Cost Efficiency:** The cache enabled 4.0x more requests per instance-hour. At full utilization, the cost dropped from $251.17 to $62.48 per million requests.

## 🚀 Availability

This workflow is supported by the AWS SGLang Deep Learning Container, specifically the SageMaker AI variant `sglang:server-sagemaker-cuda`. Users can set up an Amazon SageMaker Studio JupyterLab space (using a CPU instance such as `ml.t3.medium`) or another Python 3.10+ environment with `boto3` in the same AWS Region as the endpoints. The full setup and run process takes about 60 minutes, including approximately 10 minutes for endpoint deployment.

## 💡 Why it matters

By leveraging prefix caching, developers can significantly reduce inference costs and latency for LLM applications, particularly those involving long, static context. A single `ml.g5.xlarge` endpoint costs $1.408 per hour in us-east-1 (on-demand). The demonstrated full run used four endpoints for about 50 minutes, totaling approximately $5 in cost, illustrating the efficiency gains available through optimized KV cache management.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/23/ML-21433-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/23/ML-21433-2.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/23/ML-21433-3.png)

#AmazonSageMaker #PromptCaching #LLM #SGLang #AWS #Inference

---

*Source: [How to use prompt caching for LLMs on Amazon SageMaker AI | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/how-to-use-prompt-caching-for-llms-on-amazon-sagemaker-ai/)*
