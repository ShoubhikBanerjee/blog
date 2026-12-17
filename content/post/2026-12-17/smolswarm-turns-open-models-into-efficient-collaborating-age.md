---
title: "SmolSwarm turns open models into efficient collaborating agent teams"
slug: "smolswarm-turns-open-models-into-efficient-collaborating-agent-teams"
description: "A new open recipe called SmolSwarm demonstrates how a simple training approach can turn open models into effective teammates, matching the performance of larger agent swarms while using a fraction of..."
date: 2026-12-17T22:13:15+05:30
tags: [SmolSwarm, MultiAgent, SelfDistillation, OpenSourceAI, Legion]
categories: ["AI", "Machine Learning", "AI Agents", "Natural Language Processing", "Software Tools"]
image: "https://huggingface.co/blog/assets/smolswarm/thumbnail.png"
author: "Shoubhik Banerjee"
draft: false
---

# SmolSwarm turns open models into efficient collaborating agent teams

A new open recipe called SmolSwarm demonstrates how a simple training approach can turn open models into effective teammates, matching the performance of larger agent swarms while using a fraction of the tokens.

## 🧩 How it works
The development centers on **SmolSwarm**, a simple, open recipe for training agents to collaborate via a message board. The process involves fine-tuning **Qwen3.5-9B** on examples of its own successful collaborations, a method described as a simple form of self-distillation. The resulting model, named **SmolSwarm-9B**, is optimized specifically for multi-agent collaboration.

In the experimental setup, swarms run using **Legion**, an open-source framework also used for PyBot. Each agent receives the same problem, access to a sandboxed Python environment, and a shared message board. There is no hierarchy or predefined division of labor; instead, agents decide for themselves how to approach the problem, what to share with teammates, and whether to revise their answers based on new information. This parallel collaboration allows agents to benefit from each other's discoveries.

## ⚙️ Key details
Evaluation focused on swarms of up to 16 agents across two math benchmarks, using **Team@k** (the average accuracy of individual agents in a team of size k) as the primary metric. The results show that a team of four post-trained agents achieves comparable accuracy to a team of sixteen base-model agents while consuming substantially fewer tokens.

Key findings include:
*   **Scaling Benefits:** Although trained exclusively on teams of four, the benefits of self-distillation persist when scaling to sixteen agents.
*   **Performance Gap:** On the hardest AoPS problems, the accuracy gap between trained and base models grows to 11.2 percentage points.
*   **Efficiency:** Four collaborating agents outperform a single agent given the same token budget, achieving more than a 2.4× speedup in derived latency on both benchmarks.
*   **Training Data:** Fine-tuning on individual solutions improves solo accuracy but reduces team performance, whereas training on collaborative trajectories improves both.
*   **Generalizability:** Although tested on mathematics, the recipe is not inherently mathematical.

## 🚀 Availability
*   **Pi Swarm:** A Pi extension that allows users to run their own agent swarms directly from the terminal.
*   **Comparison Context:** The research follows work by Avalon-M1 and s³, which showed agents can learn coordination through reinforcement learning with collective rewards. It also aligns with Recursive Collective Intelligence, comparing extended reasoning, independent sampling, and collaborative reasoning across accuracy, token efficiency, and latency.
*   **Prior Work Reference:** A previous project, PyBot, involved 1,000 agents using nearly half a trillion tokens to build a pure Python chatbot rivaling SmolLM-360M.

![figure](https://huggingface.co/blog/assets/training-swarms-part-2/thumbnail.png)

#SmolSwarm #MultiAgent #SelfDistillation #OpenSourceAI #Legion

---

*Source: [SmolSwarm: learning to collaborate through self-distillation](https://huggingface.co/blog/smolswarm)*
