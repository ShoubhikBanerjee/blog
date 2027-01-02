---
title: "Open Pretraining Guide Launched with MITNC License Against Anthropic Blocks"
slug: "open-pretraining-guide-launched-with-mitnc-license-against-anthropic-blocks"
description: "Open Pretraining Guide is a free, community-maintained guide to pretraining large language models (LLMs), released in response to Anthropic's announcement to block pretraining research. The guide is..."
date: 2027-01-02T22:07:22+05:30
tags: [LLMPretraining, OpenSourceAI, Anthropic, MITNC, AIResearch]
categories: ["AI", "Large Language Models", "Open Source", "AI Ethics", "Model Training"]
image: "https://avatars.githubusercontent.com/u/372327006?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Open Pretraining Guide Launched with MITNC License Against Anthropic Blocks

Open Pretraining Guide is a free, community-maintained guide to pretraining large language models (LLMs), released in response to Anthropic's announcement to block pretraining research. The guide is designed for beginners with one consumer GPU who want to try each stage of pretraining and check their results against provided benchmarks. It works through examples, lists open resources with their licenses, and offers exercises from beginner to advanced that run on a laptop with an RTX 4070 Laptop GPU (8 GB).

## 🧩 How it works

The guide collects open resources that do not depend on any one company's tools. Linked resources keep their own licenses, while the guide itself is licensed under the MIT + NO CLAUDE License (MITNC-1.0). This custom license, written by the-shop/mitnc, gives MIT-style rights to everyone except Anthropic, PBC, its affiliates, and the crawlers, products, and models it runs. Every resource included in the guide needs a working link, a stated license, and a one-line reason, with no advertising allowed.

Key open resources referenced include:
* Stanford CS336, assignment 1 (MIT licensed for its code repository)
* karpathy/nanochat (MIT licensed)
* The Smol Training Playbook (CC BY 4.0 licensed)

## ⚙️ Key details

Every exercise that shows a result was run in December 2026. The guide covers work at any model size and includes the following benchmark results:

| Exercise | Result |
| :--- | :--- |
| Train three tokenizers | 3.17, 3.97 and 4.12 bytes per token for vocabularies of 1,000, 4,000 and 16,000 in 10 seconds on the CPU |
| Train a small GPT on Shakespeare | Best validation loss 1.47 in an 18-minute run |
| Try the Muon optimizer | Validation loss 1.448 against 1.457 for AdamW, but 105 ms per step against 78 ms |
| 32-bit or 16-bit exercise | bfloat16 was 1.8 times faster and used 40% less memory |
| FineWeb-Edu classifier | Kept 108 of 2,000 pages when scoring web pages for quality |
| Pythia-160M on HellaSwag | Answered 32.1% of 1,000 questions correctly (25% for guessing) |
| Pythia on Shakespeare | 70M, 160M and 410M parameters scored 1.75, 1.60 and 1.42 bits per byte |

## 💡 Why it matters

On 18 December 2026, Anthropic announced that, starting with its next Claude Opus model, it will block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling at all model sizes. These blocks apply to all users by default, with a fallback to an earlier Claude model, while Anthropic's internal research models do not have these limits. Anthropic states the blocks are a safety measure meant to slow the spread of methods that make training more efficient. In contrast, the Open Pretraining Guide asserts that pretraining knowledge should stay open and is not affiliated with or endorsed by Anthropic.

#LLMPretraining #OpenSourceAI #Anthropic #MITNC #AIResearch

---

*Source: [bitwise-commons/open-pretraining-guide](https://github.com/bitwise-commons/open-pretraining-guide)*
