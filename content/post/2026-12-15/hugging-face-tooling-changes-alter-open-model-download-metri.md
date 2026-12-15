---
title: "Hugging Face Tooling Changes Alter Open Model Download Metrics"
slug: "hugging-face-tooling-changes-alter-open-model-download-metrics"
description: "Hugging Face has implemented tooling changes that have altered how model downloads are counted, resulting in a noticeable slowdown in reported download numbers for open models. Simultaneously, the..."
date: 2026-12-15T18:07:40+05:30
tags: [HuggingFace, OpenModels, AIInfrastructure, LLMs, ModelDownloads]
categories: ["AI", "Machine Learning", "Software Tools", "AI Development", "Open Source"]
image: "https://substackcdn.com/image/fetch/$s_!JuP8!,w_1200,h_675,c_fill,f_jpg,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F62d27714-28aa-4685-899e-65a5daf8e439_3240x1634.png"
author: "Shoubhik Banerjee"
draft: false
---

# Hugging Face Tooling Changes Alter Open Model Download Metrics

Hugging Face has implemented tooling changes that have altered how model downloads are counted, resulting in a noticeable slowdown in reported download numbers for open models. Simultaneously, the adoption of local model formats has surged, shifting the balance of influence across the open model ecosystem.

## 🔍 Overview

For several years, download counts from Hugging Face have served as the primary adoption metric for open models. Recent monitoring of popular Large Language Models (LLMs) reveals a general slowdown in these downloads, which aligns with specific changes in how the Hub tracks user interactions. While traditional download metrics have declined, there is a significant increase in the adoption of local model variants.

## 🧩 How it Works

Counting model downloads is a complex task because a single repository may contain multiple files in different formats (e.g., GGUF, PyTorch, TensorFlow). To prevent double-counting, the Hugging Face Hub uses specific "query files" to determine when a download has occurred. 

- **Default Behavior:** If no library is specified, the Hub uses `config.json` as the default query file.
- **Library Specifics:** For other libraries, the Hub examines files such as `pytorch_model.bin` or `adapter_config.json`.
- **Server-Side Counting:** No information is sent from the user's side for this check; the count happens server-side when the Hub serves files. Every HTTP request (GET or HEAD) to these query files is counted as a download.

## ⚙️ Key Details

Two core changes have impacted recent download statistics:

1.  **Implementation of `resolve_revision`:** Previously, loading a model with libraries like Transformers or vLLM always counted as a new download. Now, these commands pass a `resolve_revision` flag that checks for cached models on the infrastructure. If the model is already cached, it is no longer counted as a download. This change was implemented in vLLM on August 10th and in Transformers on September 30th. Since many downloads originate from automated systems like CI/CD pipelines, this has caused a 40-50% reduction in measured downloads for top models.
2.  **Web Traffic Caps:** Hugging Face has implemented a cap on web traffic for users. The system tracks downloads and web requests, throttling individuals or organizations that exceed their limits. This assessment is considered a smaller factor compared to the `resolve_revision` change.

## 📈 Local Model Adoption

On the other side of the equation, local model variants—defined as any of GGUF, MLX, AWQ, GPTQ, ONNX, LiteRT, or ModelOpt/NVFP4—have seen accelerated adoption throughout the year. Before 2026, downloads of these local variants were considered a rounding error in analysis. Currently, they represent a significant portion of usage, with December expected to be a record month for local model adoption.

The decline in traditional open language model downloads is expected to be gradual. This is because usage is spread across many libraries (vLLM, SGLang, Transformers, Diffusers), and it will take 6-12 months for the `resolve_revision` change to fully roll out, particularly as many libraries pin software versions for stability.

![figure](https://substackcdn.com/image/fetch/$s_!JuP8!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F62d27714-28aa-4685-899e-65a5daf8e439_3240x1634.png)

![figure](https://substackcdn.com/image/fetch/$s_!1ppF!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7b71b228-21df-4331-8f8a-340627a3028e_3060x2024.png)

![figure](https://substackcdn.com/image/fetch/$s_!bIcD!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd41c61f7-3662-4ccf-87ec-b8366535b7e7_3120x1514.png)

#HuggingFace #OpenModels #AIInfrastructure #LLMs #ModelDownloads

---

*Source: [Can you trust Hugging Face downloads as a metric of success?](https://www.interconnects.ai/p/can-you-trust-hugging-face-downloads)*
