---
title: "ProofKV Improves Multi-Hop Question Answering by Composing Complete Evidence Chains"
slug: "proofkv-improves-multi-hop-question-answering-by-composing-complete-evidence-chains"
description: "Traditional KV-cache eviction and prompt compression methods decide what a long-context model keeps by scoring tokens, chunks, or heads one at a time. However, multi-hop questions break this..."
date: 2026-12-10T18:17:30+05:30
tags: [ProofKV, LLMs, NaturalLanguageProcessing, MachineLearning]
categories: ["AI", "Machine Learning", "Natural Language Processing", "Artificial Intelligence"]
author: "Shoubhik Banerjee"
draft: false
---

# ProofKV Improves Multi-Hop Question Answering by Composing Complete Evidence Chains

Traditional KV-cache eviction and prompt compression methods decide what a long-context model keeps by scoring tokens, chunks, or heads one at a time. However, multi-hop questions break this assumption because the correct answer requires every link of an evidence chain. For example, on the MuSiQue dataset, SnapKV keeps 90.5% of gold-evidence tokens across its caches yet answers at just a 14.3 F1 score because no cache holds a complete chain.

## 🧩 How it works

ProofKV introduces a new approach to managing long-context data:
* **Reusable Index:** It reads a document once into a reusable evidence index.
* **Evidence Chains:** It composes evidence chains for each question with a small scorer.
* **Budget-Aware Prefilling:** It prefills the decoder only over the chains that fit a specified KV-byte budget.

## ⚙️ Key details

Evaluation shows that ProofKV significantly improves token efficiency, accuracy, and speed:
* **Complete Chain Retention:** On a held-out MuSiQue test (n=500), 46.0% of questions keep a complete gold chain at 512 tokens, compared to 27.0% when the same scorer ranks spans independently.
* **State-of-the-Art Performance:** Across five structured-evidence QA tasks with two decoders and exact caps of 128, 256, and 512 tokens, ProofKV is the best compact method in every configuration. It achieves a +13.32 F1 improvement over independent ranking using the same scorer, and a +19.33 F1 improvement over LLMLingua-2 at identical token counts. These gains also hold on a 14B decoder.
* **Sensitivity to Chain Links:** Removing a single link at equal bytes costs between 10.6 and 15.6 F1 across the MuSiQue, HotpotQA, and 2WikiMultiHopQA benchmarks.
* **Faster Serving:** Reusing the index across queries makes end-to-end serving 1.16x to 1.84x faster than utilizing the full context.

#ProofKV #LLMs #NaturalLanguageProcessing #MachineLearning

---

*Source: [ProofKV: Compiling Complete Evidence Chains into Reusable KV Memory for Structured-Evidence QA](https://arxiv.org/abs/2612.14415v1)*
