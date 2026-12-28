---
title: "RAGEN-2: New Framework Extends Reasoning RL for LLM Agents"
slug: "ragen-2-new-framework-extends-reasoning-rl-for-llm-agents"
description: "The team announced the release of RAGEN-2, an extension of the RAGEN framework for training reasoning LLM agents with multi‑turn reinforcement learning."
date: 2026-12-28T22:12:55+05:30
tags: [RAGEN, LLM, ReinforcementLearning, AgentTraining]
categories: ["AI", "Machine Learning", "AI Agents", "Reinforcement Learning", "Natural Language Processing"]
image: "https://avatars.githubusercontent.com/u/204804147?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# RAGEN-2: New Framework Extends Reasoning RL for LLM Agents

The team announced the release of RAGEN-2, an extension of the RAGEN framework for training reasoning LLM agents with multi‑turn reinforcement learning.

## 🔍 Overview
- RAGEN is a flexible RL framework for training reasoning LLM agents with multi‑turn reinforcement learning, built on the StarPO algorithm.
- The original RAGEN paper is on arXiv.
- RAGEN includes 10 built‑in environments (Sokoban, FrozenLake, WebShop, DeepCoder, SearchQA, Lean, Bandit, Countdown, MetaMathQA, Sudoku) and offers a gym‑compatible interface with easy addition of custom environments.
- Diagnostics have been developed to understand agentic reinforcement learning training and to fix hidden failure modes such as the Echo Trap and reasoning collapse.

## 🧩 How it works
- StarPO (State‑Thinking‑Action‑Reward Policy Optimization) operates in two interleaved stages: rollout and update.
- During rollout, the LLM generates reasoning‑guided actions in the form `<think>…</think><ans>action</ans>` and receives feedback (reward and next state) from the environment.
- The interactions are modeled as Markov Decision Processes where states and actions are token sequences.
- StarPO optimizes entire trajectories using importance sampling to maximize expected cumulative reward across multiple turns.

## ⚙️ Key details of RAGEN-2
- Adds SNR‑Adaptive Filtering (V2) and lightweight rollout filtering based on reward variance to reduce noisy gradient updates.
- Introduces reasoning collapse diagnostics (V2) that use mutual information proxy metrics to detect template collapse.
- Decomposes reasoning quality into:
  - Within‑input diversity: Conditional Entropy H(Z|X)
  - Cross‑input distinguishability: Mutual Information I(X;Z)

## 🚀 Availability
- RAGEN‑2 has been released publicly.
- BAGEN (Budget‑Aware Agent) is built on RAGEN, providing a benchmark and training framework for agents that estimate remaining token, time, and money cost mid‑task.

#RAGEN #LLM #ReinforcementLearning #AgentTraining

---

*Source: [mll-lab-nu/RAGEN](https://github.com/mll-lab-nu/RAGEN)*
