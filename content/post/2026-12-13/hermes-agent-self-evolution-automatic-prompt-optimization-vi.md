---
title: "Hermes Agent Self-Evolution: Automatic Prompt Optimization via DSPy and GEPA"
slug: "hermes-agent-self-evolution-automatic-prompt-optimization-via-dspy-and-gepa"
description: "Hermes Agent Self-Evolution is a new tool that uses DSPy and GEPA (Genetic-Pareto Prompt Evolution) to automatically evolve and optimize Hermes Agent's skills, tool descriptions, system prompts, and..."
date: 2026-12-13T22:07:43+05:30
tags: [DSPy, PromptEngineering, HermesAgent, GeneticAlgorithm, API]
categories: ["AI", "AI Agents", "Prompt Engineering", "Research", "Open Source"]
image: "https://avatars.githubusercontent.com/u/134168893?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Hermes Agent Self-Evolution: Automatic Prompt Optimization via DSPy and GEPA

Hermes Agent Self-Evolution is a new tool that uses DSPy and GEPA (Genetic-Pareto Prompt Evolution) to automatically evolve and optimize Hermes Agent's skills, tool descriptions, system prompts, and code. The system produces measurably better versions of these components through reflective evolutionary search.

## 🧩 How it works
The system operates entirely via API calls, mutating text, evaluating results, and selecting the best variants. No GPU training is required. 

- **Reflective Search:** GEPA reads execution traces to understand why things fail, rather than just noting that they failed, and then proposes targeted improvements.
- **Cost:** Optimization runs cost approximately $2-10.
- **Evaluation:** The tool builds train/val/holdout datasets using synthetic data, real session history, or hand-written golden sets.

## ⚙️ Key details
The tool is released as an ICLR 2026 Oral paper and is MIT licensed. It accepts LiteLLM model strings for configuration:

- `--eval-model`: Runs the skill, judges responses, and builds datasets.
- `--optimizer-model`: Writes GEPA's reflective edits; should be the stronger model.

Any OpenAI-compatible endpoint works through LiteLLM's standard environment variables.

## 🚀 Availability
The repository is available via git and pip. 

```bash
git clone https://github.com/NousResearch/hermes-agent-self-evolution.git
pip install -e ".[dev]"
```

To run an evolution for a specific skill, such as `github-code-review`, use:

```bash
python -m evolution.skills.evolve_skill \
  --skill github-code-review \
  --iterations 10 \
  --eval-source synthetic
```

Users can also use real session history from Claude Code, Copilot, and Hermes by specifying `--eval-source sessiondb`, or re-use a saved dataset with `--eval-source golden --dataset-path datasets/skills/github-code-review`.

#DSPy #PromptEngineering #HermesAgent #GeneticAlgorithm #API

---

*Source: [NousResearch/hermes-agent-self-evolution](https://github.com/NousResearch/hermes-agent-self-evolution)*
