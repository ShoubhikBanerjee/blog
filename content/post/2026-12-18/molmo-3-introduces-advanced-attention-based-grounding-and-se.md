---
title: "Molmo 3 Introduces Advanced Attention-Based Grounding and Segmentation Architecture"
slug: "molmo-3-introduces-advanced-attention-based-grounding-and-segmentation-architecture"
description: "Molmo 3 introduces a new architectural approach to grounding, utilizing attention-based pointing and segmentation heads to create points and masks within a standard Vision Language Model (VLM)..."
date: 2026-12-18T06:20:06+05:30
tags: [Molmo3, ComputerVision, VLM, MachineLearning]
categories: ["AI", "Machine Learning", "Computer Vision", "Artificial Intelligence"]
image: "https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/u2YP8FnS0RgYVvNUfoFPG.png"
author: "Shoubhik Banerjee"
draft: false
---

# Molmo 3 Introduces Advanced Attention-Based Grounding and Segmentation Architecture

Molmo 3 introduces a new architectural approach to grounding, utilizing attention-based pointing and segmentation heads to create points and masks within a standard Vision Language Model (VLM) framework.

## 🧩 How it works

The model architecture combines a language model, a vision transformer (ViT), and a connector. Processing occurs in several distinct stages:

* **Vision Processing:** The ViT processes images into features for each 14x14 patch. The connector pools these to build features covering 28x28 patches, which are passed to the language model as visual tokens.
* **Pointing Mechanism:** The model points using a coarse-to-fine approach by emitting a sequence of tokens: <|PATCH|>, <|SUBPATCH|>, and <|LOCATION|>. This activates a pointing head that builds a query vector to score keys via dot-product attention.
* **Segmentation:** The model generates masks by emitting a <|PATCH|> token followed by a <|MASK|> token. This activates a mask head that creates queries across patch, subpatch, and location levels to produce a final segmentation mask.

## ⚙️ Key details

The model utilizes specific grounding tokens added to the vocabulary to facilitate its capabilities:

| Token | Purpose |
| :--- | :--- |
| <|PATCH|> | Pointing / Coarse-grained anchor |
| <|SUBPATCH|> | Pointing |
| <|LOCATION|> | Pointing |
| <|MASK|> | Segmentation |

Additional technical components include:

* **Keys:** The system uses patch keys (28x28), subpatch keys (14x14), and location keys (3.5x3.5 regions) for scoring.
* **Processing Pipeline:** The pipeline includes pre-processing (tokenizer/chat template), embedding (multimodal and input IDs), the forward pass (language model with KV cache), logit computation, and post-processing (de-tokenization).
* **Embeddings:** RoPE embeddings are used for query and key vectors to mark relative distance from generated points.

![figure](https://www.datocms-assets.com/64837/1797437069-molmo3-vllm-six-steps-cover.png)

![figure](https://www.datocms-assets.com/64837/1797288140-molmo3-vllm-1.png)

#Molmo3 #ComputerVision #VLM #MachineLearning

---

*Source: [Adding segmentation and text-free pointing to vLLM for Molmo 3](https://huggingface.co/blog/allenai/molmo3-vllm)*
