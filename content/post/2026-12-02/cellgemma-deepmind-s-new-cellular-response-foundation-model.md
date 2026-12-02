---
title: "CellGemma: DeepMind’s New Cellular Response Foundation Model"
slug: "cellgemma-deepminds-new-cellular-response-foundation-model"
description: "Today, we are introducing CellGemma, Google DeepMind's next-generation open foundation model for predicting cellular responses to candidate treatments."
date: 2026-12-02T06:14:58+05:30
tags: [DeepMind, CellGemma, AI, CancerResearch]
categories: ["AI", "Artificial Intelligence", "Biological Sciences", "Health Care"]
image: "https://storage.googleapis.com/gweb-uniblog-publish-prod/images/CellGemma-V2.width-1300.png"
author: "Shoubhik Banerjee"
draft: false
---

# CellGemma: DeepMind’s New Cellular Response Foundation Model

Today, we are introducing CellGemma, Google DeepMind's next-generation open foundation model for predicting cellular responses to candidate treatments.

## 🔍 Overview
- Open foundation model for predicting how human cells react to medicines.
- Enables virtual screening of thousands of drugs and gene targets.
- Prioritizes the most promising treatment strategies.

## 🧩 How it works
- Trained on more than 564 million cell states.
- Built on the Gemma 4 E4B architecture, with a footprint small enough to run on a single modern workstation GPU.
- Uses nearly 20 000 dedicated gene tokens, treating each human gene as a single unit.
- Pairs each "cell sentence" with deep biological context, reading molecular structures for chemicals and local protein networks for gene and cytokine targets.
- Generates a compact list of genes that shift upward or downward relative to the expected average response.
- Beats the population average across all 32 benchmark evaluations for predicting gene‑activity changes.

## ⚙️ Key details
- At one‑sixth the size of the previous 27B model.
- Captures nearly 50 % more true biological signal than a simple statistical average.
- Predicts responses across four major types of biological interventions.
- Models combinations of genetic changes simultaneously to explore gene interactions.

## 🚀 Availability
- Requires only a single modern GPU; no expensive cloud clusters needed.
- Biological scientists worldwide can run large‑scale virtual screens quickly, privately and affordably.

## 💡 Why it matters
- Addresses the complexity of drug actions across pathways and cell‑type context.
- Reduces reliance on intuition and costly lab trial‑and‑error.
- Enables large‑scale virtual screens that previously were impractical.
- In collaboration with academic partners, CellGemma’s predictions were tested in the lab.
- Identified candidate drugs that sensitize previously resistant tumor cells to CAR T immunotherapy.
- In a study targeting the GPNMB antigen, CellGemma ran over a million simulations combining a genome‑wide screen of nearly 20,000 human genes and a chemical screen of 15,000 drugs.
- Prioritized drugs increased GPNMB protein expression on thyroid cancer cell lines with low or undetectable GPNMB.

| Screen Type | Size |
|-------------|------|
| Genomic (human genes) | nearly 20,000 |
| Chemical (drugs) | 15,000 |

![figure](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/CellGemma-V2.width-200.format-webp.webp)

#DeepMind #CellGemma #AI #CancerResearch

---

*Source: [CellGemma: Predicting cell responses to help accelerate cancer research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)*
