---
title: "ReDefiNER introduces rule-defined named entity recognition with a 0.8B model"
slug: "redefiner-introduces-rule-defined-named-entity-recognition-with-a-0-8b-model"
description: "A new rule-defined named entity recognition model, ReDefiNER, has been introduced."
date: 2026-12-10T18:17:30+05:30
tags: [NER, RuleBased, ReDefiNER, MachineLearning]
categories: ["AI", "Natural Language Processing", "Machine Learning", "Artificial Intelligence", "Computational Linguistics"]
author: "Shoubhik Banerjee"
draft: false
---

# ReDefiNER introduces rule-defined named entity recognition with a 0.8B model

A new rule-defined named entity recognition model, ReDefiNER, has been introduced.

## 🔍 Overview
- 0.8B‑parameter non‑generative model.
- Extracts and labels exact character spans according to a plain‑English rulebook.
- Handles entity types, span boundaries, and overlapping types as defined by the rulebook.

## 🧩 How it works
- A Qwen3.5‑0.8B backbone encodes the rulebook once, inserting a marker after each entity‑type section; the encoded states are reused for all subsequent texts.
- Each input text is presented twice; under causal attention the second copy has seen the full text.
- A span head scores all spans of up to 16 tokens in the second copy.
- A label head matches every span with the marker states.
- The rulebook can be edited at inference time without changing model weights, though adherence depends on the rule.

## ⚙️ Key details
| Component | Description |
|---|---|
| Model | ReDefiNER (0.8B parameters, non‑generative) |
| Backbone | Qwen3.5‑0.8B |
| Rulebook encoding | Encoded once with markers per type |
| Span length limit | Up to 16 tokens |
| License | Apache‑2.0 |

## 📈 Performance
- Unweighted mean F1 of 59.8 on GoLLIE's 13 NER datasets, compared to 58.1 reported for GoLLIE 34B.
- On six CrossNER/MIT sets not used for checkpoint selection, ReDefiNER scores 48.0 versus 55.7.
- When rulebooks are revised on development data, the 13‑set mean rises to 67.9 with the same weights.
- Rules that conflict with common entity‑type associations (e.g., "only revenue amounts, not every amount") often fail.

## 🚀 Availability
- Weights, code, and all rulebooks are released under the Apache‑2.0 license.

#NER #RuleBased #ReDefiNER #MachineLearning

---

*Source: [ReDefiNER: Rule-Defined Named Entity Recognition](https://arxiv.org/abs/2612.14592v1)*
