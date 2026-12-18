---
title: "NebulaGuard and ageval: New Developments in GUI Agent Safety and Evaluation"
slug: "nebulaguard-and-ageval-new-developments-in-gui-agent-safety-and-evaluation"
description: "Mobile GUI agents capable of authorizing payments and publishing content introduce significant action risks and content-safety concerns. Two recent developments address these challenges: NebulaGuard,..."
date: 2026-12-18T18:32:31+05:30
tags: [AIAgents, ModelSafety, EvaluationFramework, MobileComputing]
categories: ["AI", "Artificial Intelligence", "Machine Learning", "Software Engineering"]
author: "Shoubhik Banerjee"
draft: false
---

# NebulaGuard and ageval: New Developments in GUI Agent Safety and Evaluation

Mobile GUI agents capable of authorizing payments and publishing content introduce significant action risks and content-safety concerns. Two recent developments address these challenges: NebulaGuard, a specialized guardrail for mobile agents, and ageval, a framework for evaluating long-running agents.

## 🔍 Overview
NebulaGuard acts as a unified guardrail that performs step-level dual judgments of action risk and content safety. Complementing this, ageval provides a framework for evaluating long-running agents, addressing current limitations in managing execution state and interaction history.

## 🧩 How it works
NebulaGuard uses a multi-head classification architecture to ensure safety during agent execution:
- Intent verification before execution.
- Step-level dual judgment of action risk and content safety.
- Three-level graded handling of risky actions with immediate content blocking.
- Automated data flywheel and multi-agent red team producing 30k risk trajectories.
- Group reward-Decoupled normalization Policy Optimization (GDPO) for joint optimization.

ageval addresses the requirements for evaluating agents that run over hours:
- Separation of task logic, harnesses, and execution environments via programmable scripts and declarative plugin slots.
- Synchronized persistence of interaction history and environment state using activity logs paired with file snapshots.
- Support for interruption recovery, same-progress branching, and terminal-action replay.

## ⚙️ Key details
| Feature | Specification |
| :--- | :--- |
| NebulaGuard Content-Safety F1 | 0.914 |
| NebulaGuard Action-Risk F1 | 0.979 |
| NebulaGuard Task Completion Rate | 85.3% |
| NebulaGuard Inference Latency | 874 ms (18.1% of end-to-end) |
| ageval Completion Rate (at 10% fault) | 75.6% |

## 🚀 Availability
The models and datasets for NebulaGuard will be publicly released. ageval includes an open-source Hub for tracing results and evidence.

#AIAgents #ModelSafety #EvaluationFramework #MobileComputing

---

*Source: [NebulaGuard: A Unified Content-Safety and Action-Risk Guardrail for Mobile GUI Agents](https://arxiv.org/abs/2612.27884v1)*
*Source: [Ageval: Composable and Durable Framework for Evaluating Long-Running Agents](https://arxiv.org/abs/2612.28044v1)*
