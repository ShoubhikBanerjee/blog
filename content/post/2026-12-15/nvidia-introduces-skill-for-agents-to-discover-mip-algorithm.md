---
title: "NVIDIA Introduces Skill for Agents to Discover MIP Algorithms"
slug: "nvidia-introduces-skill-for-agents-to-discover-mip-algorithms"
description: "NVIDIA has introduced the cuopt-mip-algorithm-discovery skill, a framework that guides coding agents to develop algorithms using NVIDIA cuOpt for mixed-integer programming (MIP) problems. These..."
date: 2026-12-15T12:09:59+05:30
tags: [NVIDIA, cuOpt, MIP, CodingAgents, Optimization]
categories: ["AI", "AI Agents", "Mathematical Optimization", "High-Performance Computing", "Industrial AI"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/agentic-ai-cuopt.gif"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Introduces Skill for Agents to Discover MIP Algorithms

NVIDIA has introduced the cuopt-mip-algorithm-discovery skill, a framework that guides coding agents to develop algorithms using NVIDIA cuOpt for mixed-integer programming (MIP) problems. These generated algorithms can be reused across recurring workloads as data changes.

## 🧩 How it works
The skill provides a structured research workflow for coding agents. Given a few development instances from one problem family, the agent develops a reusable Python program for new instances through an autonomous research loop. 

- **Experimentation**: Each experiment tests a strategy on development instances, ranging from reformulating mathematical models and tuning solver parameters to writing custom heuristics or combining multiple cuOpt solves.
- **Tracking**: The agent monitors metrics such as optimality gap, primal objective, and dual bound for each experiment, displaying them on a dashboard for user monitoring.
- **Objective**: By default, the agent minimizes the optimality gap on development instances, though users can instruct it to focus on the primal objective, dual bound, or time to the best feasible solution (incumbent).

## ⚙️ Key details
To use the skill, users must provide four specific inputs and have access to an NVIDIA GPU with cuOpt installed, along with a coding agent such as Claude Code or Codex.

| Input | Description |
| :--- | :--- |
| **Development instances** | Instance files in standard formats (MPS or LP) that the agent studies and evaluates during research. |
| **Held-out instances** | Instances set aside outside the research loop to check if the resulting approach generalizes. |
| **Per-instance time limit** | The time limit for solving each instance, such as limits required in production. |
| **Hardware** | Target hardware specifications, such as single/multiple GPUs and CPU thread limits. |

Additionally, users must specify a **research budget**, which is the total time the agent can spend on the research loop. For effective results, a budget allowing for at least a few dozen experiments is recommended. Users may also provide context about the mathematical model, including problem descriptions or code that generates instances.

## 📊 Performance and Testing
The skill was tested on academic benchmarks and industrial applications, where resulting programs reduced optimality gaps on held-out instances. In a specific production-planning example using the carvalho2022 task from FrontierOR, an integrated lot-sizing and scheduling problem, the agent operated under the following conditions:

- **Budget**: Three-hour research budget.
- **Hardware**: One NVIDIA H100 Tensor Core GPU and 16 CPU threads.
- **Limit**: 10-minute solve-time limit per instance.

Under these constraints, the agent developed a program that reduced the average optimality gap more than 100-fold to 0.67% on four held-out instances, compared with default cuOpt settings.

## 🚀 Availability
The accompanying code and data are available in the cuopt-examples repository. To follow along with the tutorial, users need access to an NVIDIA GPU, an environment with cuOpt installed, and a set of instances from the same problem family that covers the range of production data.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/figure-1-2.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/cuopt-mip-three-industrial-datasets.webp)

#NVIDIA #cuOpt #MIP #CodingAgents #Optimization

---

*Source: [Discover Reusable MIP Algorithms with Coding Agents and NVIDIA cuOpt | NVIDIA Technical Blog](https://developer.nvidia.com/blog/discover-reusable-mip-algorithms-with-coding-agents-and-nvidia-cuopt/)*
