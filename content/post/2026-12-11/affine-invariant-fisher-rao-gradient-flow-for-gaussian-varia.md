---
title: "Affine‑Invariant Fisher–Rao Gradient Flow for Gaussian Variational Inference"
slug: "affineinvariant-fisherrao-gradient-flow-for-gaussian-variational-inference"
description: "Researchers have investigated the Fisher–Rao (natural‑gradient) flow for Gaussian variational inference, establishing affine invariance and convergence guarantees."
date: 2026-12-11T22:18:39+05:30
tags: [variationalinference, gradientflow, FisherRao, bayesianlogisticregression]
categories: ["AI", "Machine Learning", "Probabilistic Modeling", "Optimization"]
author: "Shoubhik Banerjee"
draft: false
---

# Affine‑Invariant Fisher–Rao Gradient Flow for Gaussian Variational Inference

Researchers have investigated the Fisher–Rao (natural‑gradient) flow for Gaussian variational inference, establishing affine invariance and convergence guarantees.

## 🔍 Overview
- Gradient flows provide a common geometric approach to sampling and variational inference.
- The Fisher–Rao gradient flow, also known as the natural‑gradient flow, is studied for Gaussian variational inference.
- The flow is affine invariant: applying an invertible affine map to the target and the initial Gaussian transforms the whole trajectory accordingly, unlike standard Wasserstein gradient flows.

## 🧩 How it works
- For smooth, strongly log‑concave targets, global convergence is proved at a rate that depends only on the condition number in the best linear coordinates.
- Near the optimum, the convergence rate exhibits logarithmic rather than linear dependence on the condition number in fixed dimension, with sharp rates when dimension and condition number grow together.

## ⚙️ Key details
- Two natural affine‑invariant discretizations are derived:
  - Riemannian gradient descent.
  - Bregman proximal methods.
- Both discretizations have global convergence guarantees with exact or sampled Gaussian expectations.
- Variance reduction improves the sampling bounds.

## 📊 Experiments
- Experiments on synthetic targets and Bayesian logistic regression illustrate the theory.
- The results show practical advantages of the Fisher–Rao methods.

#variationalinference #gradientflow #FisherRao #bayesianlogisticregression

---

*Source: [Affine invariant convergence of Fisher--Rao gradient flows and their discretizations for Gaussian variational inference](https://arxiv.org/abs/2612.16109v1)*
