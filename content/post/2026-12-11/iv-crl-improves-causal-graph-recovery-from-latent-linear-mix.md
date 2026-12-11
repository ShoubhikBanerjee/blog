---
title: "IV-CRL Improves Causal Graph Recovery from Latent Linear Mixtures"
slug: "iv-crl-improves-causal-graph-recovery-from-latent-linear-mixtures"
description: "A new estimator, IV-CRL, has been shown to reliably recover directed causal graphs from linear mixtures of latent variables, even when confounding is present."
date: 2026-12-11T22:18:39+05:30
tags: [CausalInference, InstrumentalVariables, GraphLearning, Genomics, Simulation]
categories: ["AI", "Machine Learning", "Causal Inference", "Statistical Methods", "Biology"]
author: "Shoubhik Banerjee"
draft: false
---

# IV-CRL Improves Causal Graph Recovery from Latent Linear Mixtures

A new estimator, IV-CRL, has been shown to reliably recover directed causal graphs from linear mixtures of latent variables, even when confounding is present.

## 🔍 Overview
- Studies how instrumental variables (IVs) identify a causal graph from linear mixtures of latent variables.
- Each IV directly affects one unknown latent variable, and every latent variable has at least one IV.
- Proportional effects across measurements identify IVs that share a target.

## 🧩 How it Works
- If every mixture of two or more loading columns has more nonzero entries than each contributing column, sparsity identifies the loadings.
- Acyclicity matches the identified loadings to their targets.

## ⚙️ Key Details
- The graph is identifiable even under unmeasured confounding.
- Graph selection consistency is established under additional conditions.
- With probability tending to one, IV-CRL ranks every true edge above every absent edge and recovers the exact directed graph by thresholding.

## 🚀 Performance
- In simulations calibrated to gene expression data, the ordering often survived modest departures from exact sparsity.
- In Gaussian chain simulations, IV-CRL recovered the correct skeleton more often than FOFC/MIMBuild and RLCD, which used measurements alone.
- In a separate benchmark, IV-CRL recovered the directed graph more often than TMLearn when the latent disturbances were correlated.

## 💡 Why it matters
- Provides reliable graph recovery in the presence of unmeasured confounding.
- Outperforms existing methods that rely solely on measurements.

#CausalInference #InstrumentalVariables #GraphLearning #Genomics #Simulation

---

*Source: [Instrumental-Variable Causal Representation Learning with Correlated Disturbances](https://arxiv.org/abs/2612.16087v1)*
