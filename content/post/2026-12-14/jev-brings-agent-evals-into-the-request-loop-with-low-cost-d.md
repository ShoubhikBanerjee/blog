---
title: "Jev brings agent evals into the request loop with low-cost decision models"
slug: "jev-brings-agent-evals-into-the-request-loop-with-low-cost-decision-models"
description: "Agent evals and guardrails are now available as Jev decisions, enabling a request per trace at a fraction of a cent and fast enough to run inside the agent loop."
date: 2026-12-14T22:09:14+05:30
tags: [Jev, AIEvals, AgentGuardrails, LLMInfrastructure]
categories: ["AI", "AI Agents", "Model Evaluation", "Developer Tools", "Large Language Models"]
image: "https://avatars.githubusercontent.com/u/78678711?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Jev brings agent evals into the request loop with low-cost decision models

Agent evals and guardrails are now available as Jev decisions, enabling a request per trace at a fraction of a cent and fast enough to run inside the agent loop. 

## 🧩 How it works
- The judge model receives state and a set of typed questions (yes/no, pick one, or score on a rubric) and returns a calibrated probability for each in a single forward pass.
- Questions are evaluated independently and in parallel, so asking 40 questions costs about the same latency as asking one.
- All evals for a trace go out as one request that costs a few thousandths of a cent and comes back in a few hundred milliseconds.

## ⚙️ Key details
- **Pricing**: $0.042 per million input tokens with no output tokens.
- **Latency**: Through Vercel's gateway, measured p50 is 244ms and p95 is 371ms per request.
- **Consistency**: LangChain ran a comparison on identical traces where GPT and Claude judges had 92x to 913x the score variance of Jev, highlighting that a judge that changes its mind between runs makes a poor test suite.
- **Standard Pipeline Costs**: Most teams sample a small percentage of traffic because cost is a barrier; running four metrics on one sample typically requires six to eleven round trips and several seconds.

## 🚀 Availability
- Works with Jev through TypeSafe or Vercel APIs.
- Supports any decision model on OpenRouter, including Jev, Cloudflare's Clef, and Liquid's d1.
- Runs locally with Kev or Laya on a Mac, or with Eikos on your own GPU.
- Can function with a regular chat LLM, though it is slower and costs more.

## 📊 Model Options
| Model Name | Basis/Size | Notes |
| :--- | :--- | :--- |
| Kev | Qwen3 | Runs on a Mac |
| Laya | ModernBERT | About 10ms on Apple Silicon |
| Eikos | Qwen3.5 (4B and 27B) | MIT license; served by vLLM on one GPU or PyTorch on a Mac |

## 💡 Why it matters
- Allows running evals on every trace and inside the agent loop, overcoming the cost barriers that previously limited teams to sampling.
- Agents make traditional sampling harder, and this approach enables continuous, high-fidelity evaluation within the request path.

#Jev #AIEvals #AgentGuardrails #LLMInfrastructure

---

*Source: [openlayer-ai/jevals](https://github.com/openlayer-ai/jevals)*
