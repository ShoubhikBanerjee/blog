---
title: "FreeLong improves speculative decoding acceptance on long inputs"
slug: "freelong-improves-speculative-decoding-acceptance-on-long-inputs"
description: "Researchers have identified a significant limitation in widely used speculative decoding drafters: their acceptance rates drop sharply on long inputs. To address this, they proposed FreeLong, a..."
date: 2026-12-03T22:10:54+05:30
tags: [SpeculativeDecoding, LLM, Inference, Efficiency]
categories: ["AI", "Large Language Models", "Inference Optimization", "Machine Learning"]
author: "Shoubhik Banerjee"
draft: false
---

# FreeLong improves speculative decoding acceptance on long inputs

Researchers have identified a significant limitation in widely used speculative decoding drafters: their acceptance rates drop sharply on long inputs. To address this, they proposed FreeLong, a training-free and lossless method that restores much of the lost acceptance.

## 🔍 Overview
The effectiveness of a drafter depends heavily on the distance between the target model and the text it needs to draft. While a drafter maintains acceptance when the needed text lies within its effective range—the farthest distance met in training—its performance drops significantly once that text lies farther back. This proximity law was observed in EAGLE-3, DFlash, and DSpark drafters across several target models.

## 🧩 How it works
FreeLong applies a placement principle by moving the needed text into the drafter's effective range. The method operates without requiring new training:
- The target model uses its own attention mechanism to pick the needed sentences.
- The drafter reads only these selected sentences and the most recent tokens.
- This creates a compact working set of 2,000 tokens.

## ⚙️ Key details
Across ten released drafters at 32K and 128K tokens, FreeLong significantly boosts performance:
- Acceptance rates increased to 1.8–2.6 times that of the original drafters on the RULER benchmark.
- Acceptance rates increased to 1.2–2.6 times that of the original drafters on the AgentLongBench benchmark.
- In the SGLang implementation, decoding is 1.6–6.6 times faster than the target model alone.
- Decoding is also 1.2–2.3 times faster than using the original drafters.

#SpeculativeDecoding #LLM #Inference #Efficiency

---

*Source: [Far, Not Just Long: What Limits Long-Context Speculative Decoding](https://arxiv.org/abs/2612.03576v1)*
