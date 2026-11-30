---
title: "Olmicro released: five open base models with hybrid architecture and 64K context"
slug: "olmicro-released-five-open-base-models-with-hybrid-architecture-and-64k-context"
description: "Olmicro is a suite of five fully open base language models ranging from 275 million to 2.7 billion parameters, designed for research and experimentation. The release allows researchers and developers..."
date: 2026-11-30T22:10:31+05:30
tags: [Olmicro, OpenSourceAI, LanguageModels, HybridArchitecture, LongContext, AIOpenness]
categories: ["AI", "Large Language Models", "Open Source AI", "Model Architecture", "AI Research"]
image: "https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/mj89xo31ZYOSi_sZPnyRM.png"
author: "Shoubhik Banerjee"
draft: false
---

# Olmicro released: five open base models with hybrid architecture and 64K context

Olmicro is a suite of five fully open base language models ranging from 275 million to 2.7 billion parameters, designed for research and experimentation. The release allows researchers and developers to study and adapt modern language models using modest compute resources.

## 🧩 How it works
All Olmicro models share a hybrid architecture that combines 80% recurrent Gated DeltaNet layers with 20% full-attention layers, building on the Olmo Hybrid architecture. This design reduces the memory required to work with long inputs and supports context lengths of up to 64,000 tokens. The models also dispense with positional encodings.

Training follows a three-stage recipe across all five sizes:
*   **Pretraining:** Covers 423 billion to 5.07 trillion tokens, depending on the model size.
*   **Mid-training:** Adds 100 billion curated tokens.
*   **Long-context extension:** Adds another 100 billion tokens to extend context to 64k tokens.

## ⚙️ Key details
The performance of Olmicro 2.7B matches strong open base models of similar size while training on substantially fewer tokens than most peers. Specifically, Olmicro 2.7B averages 56.5 across OlmoBaseEval’s five task clusters, roughly matching SmolLM3 3B at 56.7 while using less than half the training tokens (5.27 trillion versus 11.2 trillion). In this comparison, only Falcon-H1 scored higher than Olmicro at a similar compute budget.

Training times vary significantly by model size:
*   **Olmicro 275M:** Takes about a day on a single eight-GPU NVIDIA B300 node.
*   **Olmicro 2.7B:** Takes about a week on 16 such nodes.

Additionally, even the smallest Olmicro models can be post-trained to substantially improve their mathematical reasoning capabilities with relatively little compute. Many capabilities, such as answering multiple-choice questions well above chance and solving math and coding problems, are evident at 275M parameters, where older models like Pythia score at random chance.

## 🚀 Availability
The release opens the entire training process, including all five models, 1,707 intermediate checkpoints, training data, code, and evaluation results. Olmicro is the first of four releases in the "Beyond the Model" series, a week of fully open research releases designed to enable greater transparency and accountability in AI.

#Olmicro #OpenSourceAI #LanguageModels #HybridArchitecture #LongContext #AIOpenness

---

*Source: [Introducing Olmicro: Small, efficient hybrid models built in the open](https://huggingface.co/blog/allenai/olmicro)*
