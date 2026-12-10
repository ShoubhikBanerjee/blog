---
title: "Residual Accuracy of Open-Weight Models on Hard Math Benchmarks"
slug: "residual-accuracy-of-open-weight-models-on-hard-math-benchmarks"
description: "A recent analysis measured how often open‑weight language models solve math problems after the reference model has already failed."
date: 2026-12-10T22:09:02+05:30
tags: [AIEvaluation, MathBenchmarks, ResidualAccuracy]
categories: ["AI", "Machine Learning", "Evaluation Metrics", "Mathematics"]
author: "Shoubhik Banerjee"
draft: false
---

# Residual Accuracy of Open-Weight Models on Hard Math Benchmarks

A recent analysis measured how often open‑weight language models solve math problems after the reference model has already failed.

## 🔍 Overview
- A hard benchmark is built by **keeping only problems a reference model fails**.
- When the model samples its answers, a single failure provides **weak evidence** of difficulty.
- The study evaluated **four open‑weight models** on up to **2,400 integer‑key math problems**.

## 📊 Methodology
- Failures are counted at **4k‑8k token budgets**, where most failures are caused by truncations.
- **Residual accuracy** is defined as the reference model’s accuracy on the kept set when given fresh attempts.
- After *n* failed attempts, residual accuracy follows the **discrete hazard of the pass@k curve** and can be estimated by:
  - a ratio of unbiased pass@k estimates, or
  - a **zero‑inflated Beta‑binomial (ZIBB) fit**.
- **Formula‑free estimates** on fresh attempts from new seeds (three models) are within **0.006** of the measured values.

## 📈 Findings
- Residual accuracy on mixed pools remains **15‑24%**.
- One model reaches **34%** on the **MATH‑500** subset.
- After **four failed attempts**, accuracy drops to **4‑5%** (sometimes reported as 10%).
- **Filtering below the evaluation token budget** raises residual accuracy after a single failure at 4k tokens.
- Two “thinking” models score **41‑45%** at **8k tokens**.
- With matched settings, **four to five failed attempts** achieve a **5%** residual accuracy point estimate on mixed pools; **four to eight attempts** are needed if the upper bound of a nominal 95% interval must stay ≤ 5%.
- At **32k tokens** (16k for one model, two seeds each), point estimates are **6‑7%**.
- The “rule rise” is clear for **one of three models** and persists even with **thinking disabled** and for a **32B model** at 4k tokens, temperature 1.0, and 16k‑32k tokens.
- Smaller targets depend on problems with small but non‑zero solve rates; **8‑16 attempts cannot resolve** them, while **128 attempts** are needed for rarely solved problems.
- Partly model‑based hybrid estimates of the **1 % rule** have nominal 95% intervals (coverage unchecked) that include the ZIBB’s extrapolation.

## 🧩 Implications
- The analysis quantifies how many additional attempts are required to push residual accuracy below a given threshold.
- The observed **1 % rule** (roughly one successful solve per 100 attempts) holds across token budgets, temperatures, and model sizes, but only for the specific reference model and problem pools studied.
- Estimation techniques (ratio of pass@k, ZIBB, formula‑free) provide reliable predictions without exhaustive sampling.


#AIEvaluation #MathBenchmarks #ResidualAccuracy

---

*Source: [How Many Failures Make a Problem Hard? Sampling-Aware Filter-by-Failure Benchmark Construction](https://arxiv.org/abs/2612.14233v1)*
