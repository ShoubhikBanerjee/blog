---
title: "Noise laws for sampling sparse entmax probabilities identified"
slug: "noise-laws-for-sampling-sparse-entmax-probabilities-identified"
description: "A new development establishes conditions under which sparse entmax probabilities can be sampled using an argmax operation with a specific joint noise law. This work extends the known property that..."
date: 2026-12-11T22:18:39+05:30
tags: [Entmax, Sparsemax, Sampling, ProbabilisticModels, NoiseLaws]
categories: ["AI", "Probabilistic Modeling", "Optimization", "Machine Learning Theory", "Statistical Inference"]
author: "Shoubhik Banerjee"
draft: false
---

# Noise laws for sampling sparse entmax probabilities identified

A new development establishes conditions under which sparse entmax probabilities can be sampled using an argmax operation with a specific joint noise law. This work extends the known property that standard softmax probabilities follow an argmax after independent Gumbel perturbations to sparse alternatives.

## 🔍 Overview
The research investigates when sparse entmax probabilities can be sampled by an argmax using one score-independent joint noise law. This framework allows for dependence and singularity, moving beyond the independent noise structures typical of standard softmax sampling.

## 🧩 How it works
The study identifies specific noise laws that allow sampling for various entmax variants:
- **Sparsemax**: Admits a sampling law through three alternatives.
- **1.5-entmax**: Admits a sampling law through four alternatives.
- **General residual power r ≥ 1**: Every entmax map with at most three alternatives has a representation, while none with ⌊r⌋+3 or more alternatives does.

The proof for the four-alternative case establishes nonnegative probability increments across changes of active support. The primary obstruction to sampling for larger sets comes from a finite box at support entry, which results in a strictly positive uniform error for any fixed additive law.

## ⚙️ Key details
For sparsemax specifically, the research provides:
- A sampler on the edges of a simplex.
- Proof that independent identically distributed noise is ruled out in the binary case.
- Proof that pairwise independence is ruled out in the ternary case.
- A four-choice uniform error lower bound of 1/64 for one choice probability.

#Entmax #Sparsemax #Sampling #ProbabilisticModels #NoiseLaws

---

*Source: [When can entmax be sampled by additive score noise?](https://arxiv.org/abs/2612.17151v1)*
