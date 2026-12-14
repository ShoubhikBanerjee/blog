---
title: "Open-Sourced AI Models Face Regulatory Scrutiny Amid New Releases"
slug: "open-sourced-ai-models-face-regulatory-scrutiny-amid-new-releases"
description: "Two federal bills led the conversation last week, rallying open-source supporters to action, while several major open-weight models were released or previewed by AI laboratories."
date: 2026-12-14T22:09:14+05:30
tags: [OpenSourceAI, Regulation, DeepSeek, ThinkingMachines, AI, DeepLearning]
categories: ["AI", "AI Policy", "Open Source Models", "Machine Learning", "System Architecture"]
image: "https://substackcdn.com/image/fetch/$s_!qqG5!,w_1200,h_675,c_fill,f_jpg,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff5840615-0010-4a1a-bf17-d942c4cda7e7_1024x768.png"
author: "Shoubhik Banerjee"
draft: false
---

# Open-Sourced AI Models Face Regulatory Scrutiny Amid New Releases

Two federal bills led the conversation last week, rallying open-source supporters to action, while several major open-weight models were released or previewed by AI laboratories.

## 🏛️ Regulatory Developments

Two specific pieces of legislation drove the recent debate regarding open-source AI:

| Bill Name | Status | Key Provisions |
| :--- | :--- | :--- |
| SAFE AI Act | In-discussion draft | Pushes liability for finetunes and modifications to original developers for models >10^26 FLOPs. Includes a mandatory safety framework potentially becoming a licensing regime through a permanently funded CAISI. |
| TRACE Act | Formally introduced in the House | Requires "know your customer" (KYC) for open-weight models downloaded from Hugging Face and GitHub. Automatically slots models from China and other "countries of concern" into this regime. |

The SAFE AI Act is noted as a more direct attack on the open model economy because open model makers often have less established DC presences or options for higher safety standards. Additionally, a ban on DeepSeek models within DoD contractors is filtering through the administration.

## 🧩 New Model Releases

Several significant open-model releases occurred during this period:

**DeepSeek-V4.1-Flash-1214**
- Released with an MIT open license.
- Features a 550B parameter Mixture-of-Experts (MoE) architecture.
- Improvements across key benchmarks place it as the second or third smartest open model, despite being meaningfully smaller.
- DeepSeek has been the most consistent open model builder in China this fall, while Kimi and Zhipu's GLM 5.4 saw slower adoption or were regarded as underwhelming.

**Thinkingmachines Inkling-2 Series**
- **Inkling-2-Small**: A multimodal, 594B-A17B model released under Apache 2.0, making it the strongest American open model with a non-restrictive license. It performs close to DeepSeek V4.1-Flash 1017 on many benchmarks.
- **Inkling-2-Mini**: A tiny 26.4B-A3.4B model designed for home devices.
- Both models utilize a **looped transformer** architecture, where middle layers run multiple times during inference to provide additional effective depth via extra compute. This is a convergence point for many labs.
- The base model for the Inkling-2 series (pre-mid-training) was also released.

**Ricursive AI Ripple-65B-Preview**
- A dense 65B model trained on 12T tokens by startup Ricursive AI, a newcomer to the open ecosystem.
- Built on the Olmo 3 recipe with team advancements.
- Received high download counts, notable for a large dense model that is generally harder for tinkerers to run.

![figure](https://substackcdn.com/image/fetch/$s_!mkoP!,e_trim:10:white/e_trim:10:transparent/h_116,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F858a68f7-2e7e-4dd3-bed1-631b36801ce2_1651x357.png)

![figure](https://substackcdn.com/image/fetch/$s_!Eaq8!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F82193b3c-be47-4a67-851d-d48e510e5931_3209x1361.png)

![figure](https://substackcdn.com/image/fetch/$s_!KE8R!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb8f52519-d8ab-4b50-a53b-6a37da22a39c_3030x1628.png)

#OpenSourceAI #Regulation #DeepSeek #ThinkingMachines #AI #DeepLearning

---

*Source: [Latest open artifacts (#26): New DeepSeek Today!, Thinking Machines on top, and finally getting Qwen 4 amid regulatory uncertainty](https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek)*
