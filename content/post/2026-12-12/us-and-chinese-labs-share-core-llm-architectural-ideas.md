---
title: "US and Chinese Labs Share Core LLM Architectural Ideas"
slug: "us-and-chinese-labs-share-core-llm-architectural-ideas"
description: "A recent analysis of Large Language Model (LLM) architectures reveals significant overlap in design components between US and Chinese open-weight models. The evidence suggests that the progress of..."
date: 2026-12-12T18:07:32+05:30
tags: [LLM, OpenSource, AI, MachineLearning, China, USA]
categories: ["AI", "Large Language Models", "AI Research", "Deep Learning", "Open Source"]
image: "https://substackcdn.com/image/fetch/$s_!B2RK!,w_1200,h_675,c_fill,f_jpg,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa8592ecc-e30b-4597-b341-5c0dca72be6e_4000x3520.png"
author: "Shoubhik Banerjee"
draft: false
---

# US and Chinese Labs Share Core LLM Architectural Ideas

A recent analysis of Large Language Model (LLM) architectures reveals significant overlap in design components between US and Chinese open-weight models. The evidence suggests that the progress of open-weight models in the US would not have been achieved to the same degree without contributions from Chinese models, and vice versa. Furthermore, proprietary models are noted to be less effective and expensive without the advancements driven by open-weight systems.

## 🧩 How it Works
The analysis focuses on architectural components rather than training techniques, as most labs do not share training methods, making it difficult to properly credit specific models. The study maps connections between models using specific notation:
*   **Solid arrows:** Indicate that a later team explicitly cited earlier work or documented the component in their technical report.
*   **Dotted lines:** Indicate the same idea was found in two models, but a direct connection could not be established.

### Key Architectural Components
*   **Rotary Position Embeddings (RoPE):** A mechanism for adding explicit positional information into the attention mechanism. It ensures that the relative distance between tokens remains consistent even if the absolute positions change (e.g., adding a system prompt at the beginning of a sequence).
*   **Short Convolutions:** Applied to queries, keys, and values in models like Primer and Kimi Linear. While these models share this component, the Kimi Linear authors cited Gated DeltaNet for this specific usage.
*   **Sliding-Window Attention:** Used by Xiaomi in MiMo-V2-Flash, citing Longformer for this component.
*   **Looped Transformers:** A niche design from 2018 that has recently gained popularity, scheduled for later discussion in the source material.

## 📊 Data and Methodology
The visualizations in the analysis track the timeline of these ideas. The connections are not exhaustive; the focus is on drawing lines from the earliest appearance of a component in a paper or open-weight model to its adoption on the other side of the US-China divide. The article notes that European models are also covered in the full piece, addressing user inquiries about their inclusion.

## 💡 Why It Matters
The interdependence of architectural ideas highlights that innovation in LLMs is a collaborative global effort. By mapping citations and shared components, the analysis clarifies how specific design choices propagate across different research communities, influencing the capability and cost structure of modern AI models.

![figure](https://substackcdn.com/image/fetch/$s_!xQ0c!,e_trim:10:white/e_trim:10:transparent/h_108,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5083e6d3-fbc9-4870-95b9-6e85d02f62a6_9366x2023.png)

![figure](https://substackcdn.com/image/fetch/$s_!5DnV!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa927192a-eb01-4535-a0aa-30e3434234c0_3490x794.png)

#LLM #OpenSource #AI #MachineLearning #China #USA

---

*Source: [How US and Chinese LLMs Build on Each Other](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on)*
