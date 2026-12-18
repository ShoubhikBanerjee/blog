---
title: "Mitigating Cross-Modal Numerical Anchoring in Vision‑Language Models"
slug: "mitigating-cross-modal-numerical-anchoring-in-visionlanguage-models"
description: "When a vision‑language model (VLM) is shown an irrelevant image containing a digit alongside a numeric question, the model’s numeric answer shifts toward that digit."
date: 2026-12-18T18:32:31+05:30
tags: [AI, VLM, ComputerVision, MachineLearning]
categories: ["AI", "Artificial Intelligence", "Machine Learning", "Computer Vision"]
author: "Shoubhik Banerjee"
draft: false
---

# Mitigating Cross-Modal Numerical Anchoring in Vision‑Language Models

When a vision‑language model (VLM) is shown an irrelevant image containing a digit alongside a numeric question, the model’s numeric answer shifts toward that digit.

## 🔍 Overview
- The phenomenon is called cross‑modal numerical anchoring.
- It occurs across six VLMs and five numeric VQA datasets.
- The per‑model mean signed direction‑follow rate (SDF) ranges from 3 % to 24 %.

## 📊 Impact
- The effect grows stronger as the model’s confidence in the base answer decreases.
- Multi‑image inputs in retrieval‑augmented QA, multi‑screenshot analysis, and VLM‑as‑judge routinely contain irrelevant numeric content.

## 🧩 Mechanism
- Masking only the digit pixels of the anchor image, while leaving the rest of the image intact, recovers the non‑anchored answer.
- This isolates the digit pixels as the causal channel, with the effect concentrated at low confidence.

## ⚙️ Mitigation
- A calibration signal is derived from the anchored‑masked contrast.
- At a single per‑model integration site, a low‑rank subspace spanning the anchoring directions is estimated and removed via projection at inference time.
- On LLaVA‑OneVision‑7B, the projection reduces anchoring by ΔSDFₐ = −1.64 pp (–30 % relative), without degrading accuracy on non‑anchored inputs or average performance on six capability benchmarks (within ±1 pp).

## 💡 Why it matters
- The mitigation eliminates a systematic bias without harming overall model performance.
- It demonstrates that a simple contrast‑based calibration can address cross‑modal interference in VLMs.

#AI #VLM #ComputerVision #MachineLearning

---

*Source: [Anchored by an Afterthought: Cross-Modal Numerical Anchoring in VLMs](https://arxiv.org/abs/2612.28088v1)*
*Source: [Beyond Object-Centric Explanations: A Mechanistic View of Spatial Reasoning in Vision-Language Models](https://arxiv.org/abs/2612.27517v1)*
*Source: [Zero-Shot Document Image Quality Assessment from a Vision-Language Model's Internal States](https://arxiv.org/abs/2612.27669v1)*
*Source: [Knowing Why Not to Answer: Evaluating Diagnostic Abstention of Video Agents over Long Egocentric Recordings](https://arxiv.org/abs/2612.27759v1)*
