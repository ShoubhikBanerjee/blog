---
title: "TMerge enables efficient concurrent multi-agent and human collaboration"
slug: "tmerge-enables-efficient-concurrent-multi-agent-and-human-collaboration"
description: "A new system called TMerge addresses the challenges of running multiple AI agents and humans concurrently in computer workspaces. As general-purpose AI agents surge in popularity, the need to run..."
date: 2026-12-10T22:09:02+05:30
tags: [AIAgents, ConcurrentExecution, MultiAgentSystems, TMerge]
categories: ["AI", "AI Agents", "Software Engineering", "Systems"]
author: "Shoubhik Banerjee"
draft: false
---

# TMerge enables efficient concurrent multi-agent and human collaboration

A new system called TMerge addresses the challenges of running multiple AI agents and humans concurrently in computer workspaces. As general-purpose AI agents surge in popularity, the need to run multiple agent tasks or sub-agents simultaneously, alongside humans in the same environment, has grown. This concurrent execution creates consistency and contention issues, which TMerge aims to resolve through isolated virtualized environments.

## 🧩 How it works

TMerge presents a cleaner approach by running each agent task and each human in an isolated virtualized environment forked from a unified base workspace. The key challenge in this forking method is merging the work done in these separate virtualized workspaces.

To solve this, TMerge merges an agent's work by re-executing its cheap tool calls on the latest committed workspace while reusing its expensive model calls. The system uses a validated replay mechanism that reuses each recorded model reply if the rebuilt input is unchanged. It only calls the model again where the input has changed.

## 📊 Evaluation results

Evaluation results on 40 task groups from OSWorld, WorkBench, AppWorld, TerminalBench, and WebArena show that TMerge:
- Outperforms serial execution by 32% on average.
- Outperforms existing solutions by up to 61%.
- Produces results as correct as serial execution.

#AIAgents #ConcurrentExecution #MultiAgentSystems #TMerge

---

*Source: [TMerge: Serializable Execution for Concurrent AI Agents at Parallel Speed](https://arxiv.org/abs/2612.14219v1)*
