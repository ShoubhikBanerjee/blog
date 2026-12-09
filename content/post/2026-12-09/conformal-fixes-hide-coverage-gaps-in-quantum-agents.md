---
title: "Conformal Fixes Hide Coverage Gaps in Quantum Agents"
slug: "conformal-fixes-hide-coverage-gaps-in-quantum-agents"
description: "Agents that fit models to simulated quantum experiments produce error bars that miss far more often than claimed. A standard conformal fix restores the average coverage while hiding large gaps..."
date: 2026-12-09T22:09:01+05:30
tags: [QuantumComputing, UncertaintyQuantification, AIAgents, Benchmarking, ConformalInference]
categories: ["AI", "Quantum Computing", "Uncertainty Quantification", "AI Agents", "Benchmarking"]
author: "Shoubhik Banerjee"
draft: false
---

# Conformal Fixes Hide Coverage Gaps in Quantum Agents

Agents that fit models to simulated quantum experiments produce error bars that miss far more often than claimed. A standard conformal fix restores the average coverage while hiding large gaps between groups. This finding was demonstrated on QLB-mini, a single-qubit system-identification task in the style of Quantum Lab Bench, which is a re-implementation rather than the original benchmark.

## 🔍 The Setup
In this task, an agent sees noisy counts and predicts outcome probabilities, each with a 90% interval, at 12 held-out settings. The agent's own intervals cover only 0.569 of the true values in-distribution and 0.163 on a harder card family.

## ⚙️ Calibration Results
Split conformal calibration brings the average coverage to 0.894, but this masks significant variance across conditions:
- Coverage is 1.000 on one card family and 0.756 on another.
- Under two of four shifts, coverage drops to 0.529 and 0.732.
- Learned local scales and conformalized quantile regression produce narrower intervals but lose coverage under shift.

Among the methods tested, only labelled data from the shifted condition, used for matched recalibration or adaptive conformal inference, brings coverage back near 0.90, at the cost of increased width.

## 🤖 Language-Model Agents
Language-model agents perform worse. With a prompt that does not name the hidden effects, their own intervals cover between 0.28 and 0.71 of true values. After calibration, their intervals are almost as wide as a constant predictor's.

## 💡 Implication
Benchmarks for agents should report coverage by subgroup and under shift to reveal these hidden gaps.

#QuantumComputing #UncertaintyQuantification #AIAgents #Benchmarking #ConformalInference

---

*Source: [Calibrated uncertainty for AI agents on a re-implemented qubit system-identification benchmark: a conformal study](https://arxiv.org/abs/2612.12317v1)*
