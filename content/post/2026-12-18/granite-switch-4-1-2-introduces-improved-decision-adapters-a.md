---
title: "Granite Switch 4.1.2 Introduces Improved Decision Adapters and Agentic Routing"
slug: "granite-switch-4-1-2-introduces-improved-decision-adapters-and-agentic-routing"
description: "In October, IBM released Granite Switch 4.1.0 and 4.1.1, demonstrating how decision, guardian, and speech capabilities can be combined without retraining the base model. The latest release, Granite..."
date: 2026-12-18T22:09:11+05:30
tags: [GraniteSwitch, AIAdapters, IBM, ModelRouting, LLMOptimization]
categories: ["AI", "Generative AI", "Model Optimization", "AI Agents", "Natural Language Processing"]
image: "https://cdn-uploads.huggingface.co/production/uploads/662836b742709fe826510597/NJ8ktkGyLA3eZ5bAJjnkQ.png"
author: "Shoubhik Banerjee"
draft: false
---

# Granite Switch 4.1.2 Introduces Improved Decision Adapters and Agentic Routing

In October, IBM released Granite Switch 4.1.0 and 4.1.1, demonstrating how decision, guardian, and speech capabilities can be combined without retraining the base model. The latest release, Granite Switch 4.1.2, focuses on improved performance for the Decision adapter and explores how small Switch models and closed frontier models can work together. This update retrained Decision adapters for Granite 4.1 8B and 30B with a new objective that rewards ranking the correct option first and aligning probabilities with actual model confidence.

## 🔍 Overview

Granite Switch 4.1.2 shows significant gains in the Jev Decision Index across all categories. The 30B LoRA improved its overall score from 53.8 to 67.6, while the 8B LoRA jumped from 48.2 to 64.4, with similar improvements seen in aLoRA versions. The model now leverages vLLM’s newly supported `/v1/systemone` endpoint, allowing users to send a state and labelled questions to receive calibrated probabilities for every option without prompt engineering or custom readout code.

## 🧩 How it works

The update supports the composition of multiple adapters into a single model running on one GPU. The AskIBM team tested this approach using three specific adapters:

- **Quick-action adapter**: Spots requests that can skip routing entirely, such as opening an IT ticket or looking up a manager.
- **Router adapter**: Decides whether to answer directly from search results or hand off to specialist agents.
- **Guardrail adapter**: Screens each message for prompt-injection attempts.

These adapters share a prompt cache, meaning the conversation is processed once rather than separately for each. Adding these adapters increased the model footprint by only about 3.5%.

## ⚙️ Key details

In lab tests, a full turn with all three adapters took 3.65 seconds at the median, more than twice as fast as the 8.5-second median routing call for Claude Sonnet 5. On 1,000 real turns unseen in training, the router adapter made the same answer-or-route decision as Claude 85% of the time. For quick actions, the Decision adapter achieved 87% accuracy after fine-tuning on AskIBM data, matching the performance of the dedicated classifier currently in production.

| Metric | Value |
| :--- | :--- |
| Median latency (3 adapters) | 3.65 seconds |
| Median latency (Claude routing) | 8.5 seconds |
| Router agreement with Claude | 85% |
| Quick-action accuracy (post-finetuning) | 87% |

## 💡 Why it matters

Granite Switch 4.1.2 now comes pre-loaded with adapters designed for agentic functions. When exposed as an MCP server, any model can use its native tool-calling capabilities to ask Granite Switch to run these functions during an agentic loop. In testing on the MT-RAG-UN benchmark, which features hard cases like ambiguous questions, agents using Granite Switch improved on all three measures. Notably, the agent asked a clarifying question in 67 of 78 ambiguous conversations, compared to 31 when working alone.

![figure](https://cdn-uploads.huggingface.co/production/uploads/6484ca4d5ff9a3d2ee52a83b/jdvN-Fbs6ZoXSVVo8BdXb.png)

![figure](https://cdn-uploads.huggingface.co/production/uploads/6484ca4d5ff9a3d2ee52a83b/jwTvCjnX4aityeNQf75Vs.png)

#GraniteSwitch #AIAdapters #IBM #ModelRouting #LLMOptimization

---

*Source: [Granite Switch 4.1.2: Augmenting Frontier Models with Granite Switch](https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2)*
