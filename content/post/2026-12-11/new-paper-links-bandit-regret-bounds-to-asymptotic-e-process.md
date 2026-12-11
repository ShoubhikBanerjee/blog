---
title: "New paper links bandit regret bounds to asymptotic e-processes"
slug: "new-paper-links-bandit-regret-bounds-to-asymptotic-e-processes"
description: "A recent arXiv submission provides a complete characterization of when stochastic bandit policies can achieve information-theoretic lower bounds by linking them to asymptotic e-processes."
date: 2026-12-11T22:18:39+05:30
tags: [StochasticBandits, MachineLearning, Theory, EProcesses, arXiv]
categories: ["AI", "Machine Learning", "Statistical Learning", "Computer Science", "Optimization"]
author: "Shoubhik Banerjee"
draft: false
---

# New paper links bandit regret bounds to asymptotic e-processes

A recent arXiv submission provides a complete characterization of when stochastic bandit policies can achieve information-theoretic lower bounds by linking them to asymptotic e-processes.

## 🔍 Overview
The research addresses a gap in stochastic bandit theory by connecting the Burnetas–Katehakis lower bound on expected regret to a recently introduced concept: asymptotic e-processes (or e-values).

* The Burnetas–Katehakis lower bound requires every consistent bandit policy to pull an inferior arm $i$ at least $(\log T)/I_i$ times to first order in expectation.
* $I_i$ is defined as the infimum of the Kullback–Leibler divergence from the law of $i$ to a law that would make it strictly best.
* A single anytime policy matches this bound on every instance if and only if there exists a two-arm asymptotic e-process that can accumulate log evidence at the optimal rate.
* The concept of asymptotic e-processes was recently introduced by Chugg et al. (2026) and Ignatiadis et al. (2024).

## 🧩 How it works
The authors demonstrate a specific mathematical relationship between hypothesis testing and bandit regret. 

* For i.i.d. testing at a fixed alternative $Q$, the supremal growth rate of any e-process under pointwise strongly asymptotic validity is $\inf_{P\in\mathcal P}D(Q\Vert P)$.
* This asymptotic rate is generally larger than the nonasymptotic rate, although the supremum can be unattainable.
* For unknown alternatives, the paper precisely characterizes the conditions under which a single e-process can attain these rates.

## ⚙️ Key details
The submission is categorized under Computer Science > Machine Learning and was submitted on 10 Dec 2026. It establishes a foundational result by showing that the existence of a stochastic bandit policy achieving the information-theoretic lower bound is equivalent to the existence of specific e-processes.

## 💡 Why it matters
This result provides a rigorous reason to study asymptotic e-processes and e-values in the context of decision-making under uncertainty, specifically within stochastic bandit problems.

#StochasticBandits #MachineLearning #Theory #EProcesses #arXiv

---

*Source: [Asymptotically optimal regret in stochastic bandits via log-optimal asymptotic e-values](https://arxiv.org/abs/2612.15875v1)*
*Source: [Length Generalisation Failure in Differentiable Stacks](https://arxiv.org/abs/2612.16736v1)*
*Source: [Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth](https://arxiv.org/abs/2612.17256v1)*
