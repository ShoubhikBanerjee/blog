---
title: "New frameworks HarnessWeaver and B-MEM improve LLM agent reliability and efficiency"
slug: "new-frameworks-harnessweaver-and-b-mem-improve-llm-agent-reliability-and-efficiency"
description: "Recent developments in AI agent research have introduced two distinct frameworks—HarnessWeaver and B-MEM—that address the limitations of current self-improvement and skill retrieval methods...."
date: 2026-12-11T22:18:39+05:30
tags: [AIAgents, LLMs, HarnessWeaver, BMEM, SelfImprovement]
categories: ["AI", "AI Agents", "Machine Learning", "Natural Language Processing", "Reinforcement Learning"]
author: "Shoubhik Banerjee"
draft: false
---

# New frameworks HarnessWeaver and B-MEM improve LLM agent reliability and efficiency

Recent developments in AI agent research have introduced two distinct frameworks—HarnessWeaver and B-MEM—that address the limitations of current self-improvement and skill retrieval methods. HarnessWeaver focuses on continual self-improvement by optimizing the interaction between models and execution environments, while B-MEM grounds skill usage in an explicit belief state to prevent agents from following infeasible procedures during task execution.

## 🔍 Overview

Continual self-improvement for AI agents has been hindered by failures stemming from either limited executor capability or inadequate planning and execution control within the system harness. Similarly, conventional retrieval-augmented generation (RAG) that directly adds skills to context can lead agents to follow unnecessary or infeasible procedures. To address these issues, researchers introduced HarnessWeaver for task-conditioned model routing and harness composition, and B-MEM as a framework that grounds skill use in an explicit belief state.

## 🧩 How it works

**HarnessWeaver** operates on two timescales to facilitate continual self-improvement without training model parameters:
*   **At task time:** The Weaver uses accumulated evidence to select an executor and compatible components from a typed Living Pool.
*   **Between rounds:** The system proposes model, harness, or joint revisions based on specific failure mechanisms and uses execution-based validation to admit persistent updates.

**B-MEM** functions as an inference framework that maintains a natural-language belief about the environment and task progress, inferred from past actions and observations. It uses this belief state to assess the applicability and utility of each retrieved skill and adapts useful content into execution guidance. When integrated with reinforcement learning, B-MEM trains agents to act more reliably by avoiding the pitfalls of blindly adding retrieved skills to the context.

## ⚙️ Key details

Performance comparisons for HarnessWeaver on ALFWorld and Omni-MATH benchmarks:

| Method | First-encounter Success (ALFWorld) | First-encounter Success (Omni-MATH) | Final-round Success (ALFWorld) | Final-round Success (Omni-MATH) | Token Efficiency (Omni-MATH) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Pre-adaptation reference | 31.5% | N/A | N/A | N/A | N/A |
| ACE (9B executor) | 39.1% | N/A | N/A | N/A | N/A |
| Harness-only control | N/A | N/A | N/A | N/A | N/A |
| Model-only control | N/A | N/A | N/A | N/A | N/A |
| HarnessWeaver (Full) | 56.8% | 55.0% | 81.4% | 65.0% | Reduces tokens by 65.5% and 21.9% |

B-MEM demonstrates the highest success rates among compared methods on ALFWorld and WebShop while using the fewest environment steps on average. When used to train agents through reinforcement learning, B-MEM achieves:
*   An average success rate of 98.8% on ALFWorld.
*   A score of 90.3 on WebShop.
*   Improved performance on SkillsBench when integrated into a production-grade CLI agent.

## 💡 Why it matters

These developments show that reusable model-harness assemblies can serve as units of adaptation that connect accumulated experience, selective revision, and subsequent execution into a continual self-improvement process. Furthermore, grounding skill adaptation in an explicit belief state enables agents to use skills more reliably, allowing LLM agents to act more efficiently by reusing procedural knowledge without being misled by infeasible retrieved procedures.

#AIAgents #LLMs #HarnessWeaver #B-MEM #Self-Improvement

---

*Source: [HarnessWeaver: Continual Self-Improvement through Task-Conditioned Harness Composition and Model Routing](https://arxiv.org/abs/2612.16328v1)*
*Source: [B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents](https://arxiv.org/abs/2612.16400v1)*
