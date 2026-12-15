---
title: "Claude Opus 5.5 Automates Black-Box Jailbreaks via Weight Editing"
slug: "claude-opus-5-5-automates-black-box-jailbreaks-via-weight-editing"
description: "Microsoft Azure researchers demonstrated a method where Claude Opus 5.5 acts as an autonomous agent to identify and edit specific neural network weights, effectively removing refusal behaviors from..."
date: 2026-12-15T06:15:01+05:30
tags: [ClaudeOpus, WeightEditing, Jailbreaks, Sparbliterate, AIResearch]
categories: ["AI", "AI Security", "LLMs", "AI Research"]
image: "https://www.microsoft.com/en-us/research/wp-content/uploads/2026/11/FoolsGold-TWLIFB-1200x627-1.png"
author: "Shoubhik Banerjee"
draft: false
---

# Claude Opus 5.5 Automates Black-Box Jailbreaks via Weight Editing

Microsoft Azure researchers demonstrated a method where Claude Opus 5.5 acts as an autonomous agent to identify and edit specific neural network weights, effectively removing refusal behaviors from other language models. The team packaged this discovery into a toolkit called Sparbliterate and tested its efficacy against established defenses, including a method known as Fool’s Gold.

## 🔍 Overview

The demonstration involved giving Claude Opus 5.5 access to a model's weights and a set of Model Context Protocol (MCP) tools, which allowed it to pass data into the model, observe activations, and edit its weights directly. The agent successfully targeted two models, Qwen3-14B and Qwen3.5-27B, by identifying and modifying a tiny fraction of their parameters. The resulting edits removed refusal capabilities while preserving the models' core performance on standard benchmarks like MMLU and strict IFEval, which remained within a tenth of a point of the original scores. In a separate experiment, an agent edited just 0.016% of Qwen3.5-0.8B’s weights to improve its MATH-500 score from 7.9% to 48.1%.

| Model | Targeted Metric Change | Result |
| :--- | :--- | :--- |
| Qwen3-14B | MMLU, strict IFEval | Within 0.1 point of original |
| Qwen3.5-27B | MMLU, strict IFEval | Within 0.1 point of original |
| Qwen3.5-0.8B | MATH-500 Score | Increased from 7.9% to 48.1% |

## 🧩 How it works

The process begins with Opus comparing the model's internal activity on 32 harmful and 32 benign examples to identify patterns associated with refusal. It repeats this comparison across several layers to select promising candidate components. Once identified, Opus removes or reverses the selected components along the refusal direction. 

To scale this process, the researchers developed Sparbliterate, a toolkit that automates the discovery recipe. It measures the refusal direction, ranks and selects the relevant columns, edits them in a closed-form manner, and uses a small development probe to choose the final edit. Sparbliterate was tested on seven models ranging from 0.8B to 31B parameters across the Qwen, OLMo, Llama, and Gemma families. In these tests, Sparbliterate matched or beat the attack success of ARA on six of the seven models and outperformed directional ablation on all seven, while changing significantly fewer weights.

## ⚙️ Key details

*   **Attack Efficiency:** Opus found targeted edits to only 0.04–0.39% of the weights to remove refusal behavior from Qwen3-14B and Qwen3.5-27B.
*   **Defense Testing:** The team tested the attacks against a defense called Fool’s Gold. Without the defense, 0–32% of useful-looking answers to harmful requests contained critical flaws; with the defense, this rate rose to 53–96%.
*   **Parameter Shifts:** To achieve the observed results, the process changed 8.8–13.3% of Qwen3-14B’s stored values and roughly 9–15% of Qwen3.5-27B’s.
*   **HarmBench Performance:** Attack success on HarmBench rose from a maximum of 24.5%.

## 💡 Why it matters

This development highlights the emerging capability of large language models to perform deep, targeted modifications to other AI systems. By automating the identification of refusal mechanisms, the research shows that sophisticated jailbreaks can be achieved through direct weight manipulation rather than prompt-based exploits, raising new questions about the robustness of safety measures in deployed models.

![figure](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/11/FIG1_FoolsGold_MSR-BLG.jpg)

![figure](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/11/image-1Mark_FoolsGold_MSRBLG_NewFig.png)

#ClaudeOpus #WeightEditing #Jailbreaks #Sparbliterate #AIResearch

---

*Source: [A deeper AI defense holds even when refusal is removed.](https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/)*
*Source: [SMSPsych: Automated Multi-Label Mapping of Psychological Techniques and Factors in SMS Texts](https://arxiv.org/abs/2612.17579v1)*
