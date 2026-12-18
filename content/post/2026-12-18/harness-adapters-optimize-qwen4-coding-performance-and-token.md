---
title: "Harness adapters optimize Qwen4 coding performance and token efficiency"
slug: "harness-adapters-optimize-qwen4-coding-performance-and-token-efficiency"
description: "New developments in AI coding agents highlight the utility of harness adapters for improving efficiency. Specifically, an adapter for the Qwen4-35B-A3B model reduces output tokens by 21% on the..."
date: 2026-12-18T22:09:11+05:30
tags: [AI, LLMs, Coding, ReinforcementLearning, Qwen4]
categories: ["AI", "Artificial Intelligence", "Machine Learning", "Software Engineering", "AI Agents"]
image: "https://huggingface.co/blog/assets/qwen4-harness-adapters/thumbnail.png"
author: "Shoubhik Banerjee"
draft: false
---

# Harness adapters optimize Qwen4 coding performance and token efficiency

New developments in AI coding agents highlight the utility of harness adapters for improving efficiency. Specifically, an adapter for the Qwen4-35B-A3B model reduces output tokens by 21% on the SWE-bench Pro Hard benchmark when used at high reasoning effort compared to the base model at low effort, while maintaining a 69.3% solve rate.

## 🔍 Overview
Harness adapters are small sets of weights trained with reinforcement learning (RL) inside an agent harness, which is the software that gives the model its prompts and tools. These adapters utilize low-rank adaptation (LoRA) to train new weights while keeping the base model frozen. The primary goal for the Qwen4-35B-A3B-pi-adapted release was to train one adapter for all three reasoning levels in the Pi coding agent. 

## ⚙️ Key details
Training was conducted using TRL’s AsyncGRPOTrainer on software engineering and terminal tasks from the UltraTerminal dataset. A key finding during development of the Qwen4-35B-A3B adapter was that gains at one reasoning level did not reliably transfer to others. This is because the adapter changes a sentence in the system prompt to instruct the model on how much effort to use; consequently, an adapter trained at a single effort level sees only one version of that instruction. 

## 📊 Comparative Training Methods
The evidence outlines various training methodologies and penalty mechanisms used by different models. Coding costs generally count output tokens, 0.2 times input tokens, and 50 times tool seconds. STEM tasks penalize correct solutions only above the 75th percentile.

| Model / Method | Training Approach & Details |
| :--- | :--- |
| Nibbling (Base Labs) | Domain-specific GRPO, then multi-teacher on-policy distillation (MOPD) with mean-centered rewards. No division by standard deviation or response length; importance sampling cap of 2. |
| MiniMax-M4 | Joint CISPO training, then MOPD with capped token and turn penalties above lower quantiles. Penalties decay exponentially. |
| Baidu ERNIE | Joint GSPO with dense KL penalty and length penalty (with buffer) at low and medium efforts. Highest level uses token-summed reverse KL penalty and no length penalty. |
| DeepSeek-V4.1-Flash | Joint RL, then on-policy distillation (OPD) with capped linear token penalty that decays exponentially. Rewards centered per prompt and budget. |
| Kimi K3 & DeepSeek-V4 | Specialist RL, then multi-teacher OPD with separate teachers per domain and effort. Kimi counts tool arguments. Reverse KL distillation combines teachers. |
| ORBIT | Sequential RL, weight averaging, then multi-teacher OPD with binary, verifiable rewards. Progressively shorter limits (32k, 16k, 8k, 4k) and no length penalty. |
| Nemotron 3 & Inkling | SFT, then joint RL with effort tag in prompt and effort-dependent per-token cost. NVIDIA truncates 3–12% of SFT examples to teach hard budgets. |
| ThinkDial | Mode-specific SFT, then DAPO with tier-weighted min–max length reward. Separate penalty (±0.5) discourages moving reasoning into the answer. |

Some methods, including ERNIE and ORBIT, omit the length penalty at the highest effort, while others, including DeepSeek-V4.1-Flash, MiniMax-M4, and Nibbling, apply a small penalty that decays as effort increases. Nibbling also counts input tokens to encourage more efficient inspection of inputs.

## 🚀 Availability
Developers can access these tools by getting the adapter or running the merged GGUF locally with llama.cpp. The training recipe is also shared, and users can browse related items on the Hub using the harness-adapter tag.

#AI #LLMs #Coding #ReinforcementLearning #Qwen4

---

*Source: [The finest Qwen4 harness adapters: a single LoRA adapter for efficient agentic coding at every reasoning level](https://huggingface.co/blog/qwen4-harness-adapters)*
