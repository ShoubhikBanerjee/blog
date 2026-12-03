---
title: "Updates on PreLat Cross-Family Interface and Decomposed Latent Attention"
slug: "updates-on-prelat-cross-family-interface-and-decomposed-latent-attention"
description: "Recent developments introduce PreLat, a cross-family interface for building messages directly from a sender's single question-conditioned prefill pass, alongside Decomposed Latent Attention (DLA)..."
date: 2026-12-03T18:10:09+05:30
tags: [ArtificialIntelligence, MachineLearning, LanguageModels, AIResearch]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Natural Language Processing"]
author: "Shoubhik Banerjee"
draft: false
---

# Updates on PreLat Cross-Family Interface and Decomposed Latent Attention

Recent developments introduce PreLat, a cross-family interface for building messages directly from a sender's single question-conditioned prefill pass, alongside Decomposed Latent Attention (DLA) methods designed to reduce inference memory overhead in looped language models.

## 🔍 Overview
- PreLat builds messages directly from a sender's single question-conditioned prefill pass using a Perceiver-style encoder and a receiver-specific linear reader.
- Decomposed Latent Attention (DLA) and its sliding-window variant (DLA-SW) address the inference memory overhead of storing key-value (KV) states in looped language models.

## 🧩 How it works
- PreLat uses a Perceiver-style encoder to compress prefill states into latent slots, while a receiver-specific linear reader maps them into the input embeddings of a frozen receiver from another family.
- PreLat is trained by distilling the receiver's answers under the sender's best written candidate.
- DLA stores the full-dimensional mean across loops and compresses remaining variation into low-dimensional contrast codes.
- DLA-SW retains exact KV states for recent tokens and completed compressed codes for distant history.

## ⚙️ Key details
- PreLat achieves 8.2-9.0x lower median single-request latency than 128-token text on multi-hop QA tasks (HotpotQA, MuSiQue, and 2WikiMultiHopQA).
- New models join PreLat at O(1) training cost by training only their own interface.
- DLA and DLA-SW are trained with task loss only, without additional reconstruction supervision.
- DLA reduces resident memory by 23.5% relative to LLA, and DLA-SW reduces resident memory by 15.2% relative to HLA.
- DLA variants improve task scores by 2.29 points on average across twelve paired comparisons.

#ArtificialIntelligence #MachineLearning #LanguageModels #AIResearch

---

*Source: [PreLat: Prefill States as Latent Messages Between Model Families](https://arxiv.org/abs/2612.02983v1)*
*Source: [DLA: Decomposed Latent Attention for Looped Language Models](https://arxiv.org/abs/2612.02990v1)*
