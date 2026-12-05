---
title: "Artificial Analysis Updates Intelligence Index v5 and Launches Tokedex Token Router"
slug: "artificial-analysis-updates-intelligence-index-v5-and-launches-tokedex-token-router"
description: "Artificial Analysis cofounders Micah Hill-Smith and George Cameron detailed major updates to their benchmarking platform, including Intelligence Index v5, the AA-Briefcase agent evaluation framework,..."
date: 2026-12-05T12:07:06+05:30
tags: [ArtificialAnalysis, AIBenchmarks, Tokedex, LLM, AIAgents]
categories: ["AI", "Artificial Intelligence", "Model Benchmarking", "AI Agents", "Developer Tools"]
image: "https://latent.space/og/card/post/inside_artificial_analysis_v5_how_the_ai_leaderboard_got_rebuilt/fb6240406d464fa9547d1c28b80aa499d92f3246e8e77b891599bd933e106fd1.png"
author: "Shoubhik Banerjee"
draft: false
---

# Artificial Analysis Updates Intelligence Index v5 and Launches Tokedex Token Router

Artificial Analysis cofounders Micah Hill-Smith and George Cameron detailed major updates to their benchmarking platform, including Intelligence Index v5, the AA-Briefcase agent evaluation framework, and the launch of Tokedex.

## 🔍 Intelligence Index v5 Redesign

Artificial Analysis redesigned its benchmark suite to address labs training against public test sets:

* **Private Test Weighting:** In Intelligence Index v5, 60% of the weight comes from evaluations using private test sets or held-out answers.
* **Balanced Evaluation Categories:** Coding, science, knowledge work, and general capability each receive an equal share of the index weight.
* **Task Privacy:** The team publishes benchmark examples publicly while keeping the actual scoring tasks private.
* **Business Model Integrity:** Artificial Analysis keeps training data sales out of its benchmarking business.

## ⚙️ AA-Briefcase Agent Benchmarking

Comparing agent performance requires evaluating long-horizon tasks and harness structures. Key elements of the AA-Briefcase evaluation include:

* **Long-Horizon Runs:** In one AA-Briefcase evaluation run, an agent spent roughly two hours and took hundreds of steps through a data room before producing an investment-committee deck for grading.
* **Evaluation Metrics:** Key parameters for comparison include the number of turns, context reuse, and the quality of the final deck.
* **Harness Impact:** Benchmark performance relies heavily on the execution harness when comparing models, including how extra reasoning time or code execution in physics benchmarks alters outcomes.

## 🚀 Tokedex Token Router

Artificial Analysis launched Tokedex, an open-source token router and gateway designed to apply benchmarking tradeoffs directly to infrastructure routing:

| Feature | Function |
| --- | --- |
| Upfront Pricing | Price tokens up front before execution |
| Quality Floor | Set a minimum benchmark score requirement using Artificial Analysis evaluation metrics |
| Cost-Based Routing | Automatically route requests to the lowest-cost eligible model that meets the quality floor |

## 💡 Key Topics and Takeaways

The episode and annotated YouTube video cover practical tradeoffs in AI evaluation, including cost breakdowns, an investment-committee deck evaluation, and a robot-arm demo:

* Understanding why cheaper per-token costs can result in a more expensive overall agent run.
* What a single aggregate Intelligence Index score hides.
* Benchmarking model performance on custom workloads across speed requirements ranging from 20 to 2,000 tokens per second.

#ArtificialAnalysis #AIBenchmarks #Tokedex #LLM #AIAgents

---

*Source: [Inside Artificial Analysis v5: How the AI Leaderboard Got Rebuilt — Latent Space](https://latent.space/p/inside_artificial_analysis_v5_how_the_ai_leaderboard_got_rebuilt/)*
