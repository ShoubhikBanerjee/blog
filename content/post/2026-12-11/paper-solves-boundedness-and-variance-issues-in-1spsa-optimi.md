---
title: "Paper Solves Boundedness and Variance Issues in 1SPSA Optimization"
slug: "paper-solves-boundedness-and-variance-issues-in-1spsa-optimization"
description: "A new paper addresses two longstanding obstacles in the single-observation simultaneous perturbation stochastic approximation (1SPSA) method: the assumption of bounded estimates and the growth of..."
date: 2026-12-11T22:18:39+05:30
tags: [SPSA, Optimization, StochasticApproximation, ControlTheory, GradientFree, PIController]
categories: ["AI", "Machine Learning", "Optimization", "Control Theory", "Stochastic Processes"]
author: "Shoubhik Banerjee"
draft: false
---

# Paper Solves Boundedness and Variance Issues in 1SPSA Optimization

A new paper addresses two longstanding obstacles in the single-observation simultaneous perturbation stochastic approximation (1SPSA) method: the assumption of bounded estimates and the growth of estimate variance as the exploration gain ε decreases. The paper introduces a state-dependent exploration gain for stabilization, characterizes a bias-variance tradeoff in Markovian exploration, and proposes a tamed washout filter that achieves both covariance and asymptotic bias of order ε² with i.i.d. exploration.

## 🔍 Overview
- 1SPSA is the single-observation version of SPSA (introduced by Spall), suited for new experiments on running systems.
- Existing theory required bounded estimates and suffered from variance scaling as ε⁻².
- This paper removes both limitations.

## 🧩 How It Works
### Stabilization
- Fixed exploration gain can cause divergence even for quadratic objectives.
- State-dependent exploration gain ensures convergence from every initial condition.

### Exploration with Memory (Zig-Zag)
- Zig-zag exploration reduces covariance from order ε⁻² to order ε².
- However, the same memory introduces an asymptotic bias of order ε⁻².

### Tradeoff Analysis
- For general Markovian exploration sequences, the Polyak-Ruppert covariance and asymptotic bias are identified to leading order in ε.

### Acceleration via Tamed Washout Filter
- A tamed washout filter subtracts a running estimate of the mean from a normalized observation.
- With i.i.d. exploration, this escapes the tradeoff: both covariance and asymptotic bias are of order ε².

## ⚙️ Key Details
- Finite-n bounds are obtained.
- Application to tuning a PI controller illustrates the theory.

## 💡 Why It Matters
- Enables reliable gradient-free optimization on running systems without boundedness assumptions.
- Provides a practical method (tamed washout filter) that achieves low variance and low bias simultaneously.
- Theoretical guarantees (finite-n bounds) support real-world deployment.

#SPSA #Optimization #StochasticApproximation #ControlTheory #GradientFree #PIController

---

*Source: [Stabilization and Acceleration of Single-Observation Gradient-Free Optimization via State-Dependent Exploration and Zig-Zag Probing](https://arxiv.org/abs/2612.16645v1)*
