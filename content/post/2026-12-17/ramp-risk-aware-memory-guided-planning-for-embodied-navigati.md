---
title: "RAMP: Risk-aware memory-guided planning for embodied navigation"
slug: "ramp-risk-aware-memory-guided-planning-for-embodied-navigation"
description: "Researchers presented RAMP, a risk-aware memory-guided planning framework designed for embodied agents operating under partial observability, where agents must decide when to act, acquire..."
date: 2026-12-17T22:13:15+05:30
tags: [AIagents, EmbodiedAI, Navigation, RiskManagement, MachineLearning]
categories: ["AI", "Machine Learning", "AI Agents", "Robotics", "Natural Language Processing"]
author: "Shoubhik Banerjee"
draft: false
---

# RAMP: Risk-aware memory-guided planning for embodied navigation

Researchers presented RAMP, a risk-aware memory-guided planning framework designed for embodied agents operating under partial observability, where agents must decide when to act, acquire information, or stop based on established past experience and execution constraints.

## 🔍 Overview

Embodied agents face the challenge of balancing action and information acquisition while navigating environments with limited visibility. RAMP addresses this by organizing source records, risk memory cards, and cross-case rules into a traceable hierarchy that preserves applicability conditions, action outcomes, and mitigation measures.

## 🧩 How it works

- **Role-conditioned retrieval**: Under a fixed context budget, complementary evidence is supplied to three specific agent roles: an Advocate, a Critic, and a Decision agent.
- **Risk and uncertainty assessment**: Scene- and memory-based risk assessments, combined with deliberation-informed uncertainty, constrain deterministic skill selection.
- **Execution check**: An independent pre-execution check follows the planning phase to ensure safety and validity.

## ⚙️ Key details

| Benchmark | Metric | RAMP Performance | Baseline Comparison |
|---|---|---|---|
| 160-scenario simulated authorization benchmark | Violation episodes | Reduced from 13 to zero | Single-agent planner recorded 13 violations |
| 160-scenario simulated authorization benchmark | Zero-violation completion | Increased to 80.0% | Single-agent planner at 70.6% |
| 12-building curriculum with supplied failure records | Hidden hazard avoidance | Avoided in 78% of 36 building-attempt pairs | Planner with raw history avoided 42%; single planner with no history avoided 8% |
| Deployment snapshots | Violation episodes | Fewer than the single-agent planner | Completion gains noted as snapshot-dependent |

#AIagents #EmbodiedAI #Navigation #RiskManagement #MachineLearning

---

*Source: [RAMP: Risk-Aware Memory-Guided Planning for Embodied Agents](https://arxiv.org/abs/2612.25795v1)*
