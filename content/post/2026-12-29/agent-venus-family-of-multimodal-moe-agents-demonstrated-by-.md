---
title: "Agent-Venus family of multimodal MoE agents demonstrated by Ant Group"
slug: "agent-venus-family-of-multimodal-moe-agents-demonstrated-by-ant-group"
description: "The Venus Team at Ant Group showcased a family of efficient, intrinsically safe multimodal mixture-of-experts (MoE) agents called Agent-Venus."
date: 2026-12-29T22:07:55+05:30
tags: [AgentVenus, MultimodalAI, AISafety, ToolUse]
categories: ["AI", "Artificial Intelligence", "Machine Learning", "AI Agents", "Multimodal Systems"]
image: "https://avatars.githubusercontent.com/u/199075982?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Agent-Venus family of multimodal MoE agents demonstrated by Ant Group

The Venus Team at Ant Group showcased a family of efficient, intrinsically safe multimodal mixture-of-experts (MoE) agents called Agent-Venus.

## 🔍 Overview
- Supports tool use, skill following, terminal coding, file operations, browser use, agentic search, and computer use.
- Utilises 19 native desktop tools.
- Designed for efficient task completion while respecting user request scope.
- Emphasises intrinsic safety across behavioral and content benchmarks.

## 🧩 How it works
- Built as multimodal MoE agents that can interact with tools, files, browsers, and desktop applications.
- Active parameters: 6B for the 125B model, 3B for the 35B model.
- Backbone model’s default GUI action space may degrade performance, so custom tool definitions are passed with each request.

## ⚙️ Key details
| Model | Total Params | Active Params | Base Model | Benchmark Performance | Behavioral Safety |
|---|---|---|---|---|---|
| Agent-Venus-125BA6B | 125B | 6B | Qwen3.8-Flash-Next | First on 17 of 20 capability benchmarks; shared first on Skill-Use (76.3%) | 85.6 |
| Agent-Venus-35BA3B | 35B | 3B | Qwen4-35B-A3B | Ties first on Skill-Use (76.3%); outperforms Qwen4-35B-A3B on 19 benchmarks | 81.6 |

## 🚀 Availability
- 2026-12-28: Voice control demo pairing LLaDA3.0-Live with Agent-Venus-35BA3B for full-duplex desktop control.
- 2026-12-25: CUA Skill demo includes desktop tool checks and a macOS click example.
- Demo shows asynchronous operation; users can add or modify instructions while the agent works (e.g., correcting a weight entry from 80 kg to 85 kg).
- Local usage: run `python3 skills/agent-venus-cua/scripts/check.py` for offline tool validation, and `python3 skills/agent-venus-cua/scripts/macos_click.py` for a two-turn click example.
- Serve models with vLLM using BF16 weights, a 256K context window, one GPU for 35B or four GPUs for 125B (parallelism and context length can be adjusted). End-to-end GPU inference not verified.

## 💡 Why it matters
- Behavioral safety scores (85.6 and 81.6) exceed the highest baseline of 80.5, indicating strong safety performance.
- Content safety evaluated using a local reproduction of the Artificial Analysis Safety Index v1 methodology.
- Intrinsic safety combined with multimodal tool interaction enables reliable automation of complex desktop tasks.
- Efficient MoE architecture allows high capability with fewer active parameters, supporting scalable deployment.


#AgentVenus #MultimodalAI #AISafety #ToolUse

---

*Source: [inclusionAI/Agent-Venus](https://github.com/inclusionAI/Agent-Venus)*
