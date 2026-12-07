---
title: "Harness Adapters Boost Tool Use Efficiency in Language Models"
slug: "harness-adapters-boost-tool-use-efficiency-in-language-models"
description: "A new set of harness adapters adds a lightweight weight module to existing language models, enabling them to work more efficiently with tool‑calling harnesses."
date: 2026-12-07T22:12:04+05:30
tags: [HarnessAdapters, ToolCalling, RLTraining]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Natural Language Processing", "AI Tools"]
image: "https://huggingface.co/blog/assets/harness-adapters-for-all/thumbnail.png"
author: "Shoubhik Banerjee"
draft: false
---

# Harness Adapters Boost Tool Use Efficiency in Language Models

A new set of harness adapters adds a lightweight weight module to existing language models, enabling them to work more efficiently with tool‑calling harnesses.

## 🔍 Overview
- Harness adapters are small sets of weights that you add to a language model to help it use a particular harness.
- They improve performance in specific domains and help the model use the harness’s tools more efficiently.
- When an open‑weight model has had little practice with a harness, it can spend more time figuring out how to use its tools by trial and error.

## 🧩 How it works
- During training the harness loop is kept in place and a small set of extra weights (a LoRA) is trained while the base weights remain frozen.
- At inference you can load the adapter alongside the base model, or merge the weights to serve a single model.
- A proxy records the tokens the model generates; a verifier checks whether the result meets the task requirements (e.g., by running tests on a code change).
- TRL’s asynchronous GRPO trainer learns from several attempts at the same task while the next attempts are already running.
- The reward gives successful attempts a higher score when they use fewer tool calls, using a term `0.1·clip(1 − n_calls/30, 0, 1)` for better token efficiency.

## 📊 Results
- **Terminal‑Bench 2.1**: Inkling 2 Mini Pi adapter solved 70.8 % of 89 tasks (≥1 of 3 attempts) vs 56.2 % for the base model (both using Pi with a one‑hour limit).
- With a four‑hour limit the base model matched the pass rate, but the adapter used **38 % fewer output tokens** and **22 % fewer tool calls**.
- In a one‑hour comparison the adapter reached the base model’s one‑hour score by the **25‑minute cutoff**.
- **SWE‑bench Pro** (hard tasks, two‑hour attempts): adapter solved 42 tasks vs 36 for the base model; on the 18 tasks solved by both every time, the adapter used **37 % fewer output tokens**.
- **Terminal‑Bench 2.1** overall pass rate 60.9 % for both models, but the adapter used **40 % fewer output tokens** on tasks both solved every time.

## ⚙️ Implementation details
- Training recipes are publicly available; six Inkling 2 Mini adapters were trained at high reasoning effort.
- Ablations used temperature 1.0, learning rate 1e‑5, length‑penalty capped at 65,536 tokens.
- The reward bonus was replaced with the decreasing‑call term described above, yielding the best token efficiency without hurting downstream scores.
- GRPO provides relative learning signal only when attempts receive different rewards; identical rewards give no signal.

## 🚀 Availability
- Community members have contributed adapters such as Hermes Agent adapters and 3D coding models; ~200 published runs are searchable under the `harness-adapter` tag on the Hub.
- The Inkling 2 Mini adapter collection includes Pi, Hermes Agent, and Codex CLI, with GGUF files for local execution.
- Additional adapters have been trained for Oh My Pi, OpenCode, and DeepSeek Harness.
- UltraTerminal aggregates coding environments and new tasks into a single format, now cataloging ~5 k tasks in Harbor format.

## 📋 Adapter catalog
| Adapter | Harness |
|---|---|
| Pi | Pi |
| Hermes Agent | Hermes Agent |
| Codex CLI | Codex CLI |
| Oh My Pi | Oh My Pi |
| OpenCode | OpenCode |
| DeepSeek Harness | DeepSeek Harness |


![figure](https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/harness-adapters-for-all/mimo-rl-training.png)

![figure](https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/harness-adapters-for-all/hub-harness-adapter-models.png)

#HarnessAdapters #ToolCalling #RLTraining

---

*Source: [Harness Adapters for All, Now!](https://huggingface.co/blog/harness-adapters-for-all)*
