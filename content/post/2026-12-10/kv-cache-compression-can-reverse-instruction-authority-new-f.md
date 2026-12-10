---
title: "KV-Cache Compression Can Reverse Instruction Authority, New Fix Called AuthorityKV"
slug: "kv-cache-compression-can-reverse-instruction-authority-new-fix-called-authoritykv"
description: "An unexpected side effect of KV‑cache compression is that it can unintentionally reorder a prompt’s instruction hierarchy. The compression keeps only the prompt tokens a scorer finds most recent or..."
date: 2026-12-10T22:09:02+05:30
tags: [KVCache, AI, InstructionTuning, Safety]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "AI Safety", "Natural Language Processing"]
author: "Shoubhik Banerjee"
draft: false
---

# KV-Cache Compression Can Reverse Instruction Authority, New Fix Called AuthorityKV

An unexpected side effect of KV‑cache compression is that it can unintentionally reorder a prompt’s instruction hierarchy. The compression keeps only the prompt tokens a scorer finds most recent or most salient and evicts the rest, but a prompt is not a flat list of tokens: system and developer instructions must override conflicting text from users, tools, and retrieved documents. When the cache is compressed, the model may follow the lower‑authority instruction instead of the governing instruction.

## 🔍 Overview
The compression‑induced authority reversal occurs when a model that respects the governing instruction with its full cache starts to follow a conflicting, lower‑authority instruction after the cache is compressed.

## 🧩 How it works
* KV‑cache compression keeps the most recent or most salient prompt tokens and evicts the rest.
* A prompt contains system and developer instructions that should override conflicting text.
* Compression can break this order, causing an authority reversal.

## ⚙️ Key details
* Across three instruction‑tuned models and three widely used compressors, 2,055 of 7,200 decisions that the uncompressed models get right are reversed.
* AuthorityKV is a training‑free rule that plugs into any score‑based compressor at an unchanged budget:
  - Protected spans are kept first.
  - Demoted spans are evicted first.
  - The original scorer ranks everything in between.
* Effectiveness:
  - Using only chat roles and source provenance, the orchestrator removes 91 % of the reversals.
  - Adding a sentence‑level injection detector (no annotation) removes 97 %.
  - With annotated span boundaries, all reversals are eliminated.
* The rule also raises system‑prompt compliance on System‑IFEval and stops injected instructions on LongBench while keeping the answer in the cache.
* Results hold on a 14 B model and under two tie‑breaking rules.

## 💡 Why it matters
AuthorityKV restores the intended instruction hierarchy without changing the compression budget or retraining the model. It improves safety by preventing lower‑authority instructions from overriding system directives and reduces the risk of unintended behavior in deployed language‑model applications.

#KVCache #AI #InstructionTuning #Safety

---

*Source: [AuthorityKV: Preventing Authority Reversals in KV-Cache Compression](https://arxiv.org/abs/2612.14376v1)*
