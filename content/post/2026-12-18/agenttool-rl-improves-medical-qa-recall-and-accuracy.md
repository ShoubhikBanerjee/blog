---
title: "AgentTool RL Improves Medical QA Recall and Accuracy"
slug: "agenttool-rl-improves-medical-qa-recall-and-accuracy"
description: "A new study introduces a diagnostic framework that decomposes static medical question‑answering into Knowledge, Recall, and Inference, and shows that enhancing Recall via a specialized reinforcement..."
date: 2026-12-18T22:09:11+05:30
tags: [MedicalQA, LLM, AgentTool, RecallOptimization, MedicalNLP]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Natural Language Processing", "Healthcare AI"]
author: "Shoubhik Banerjee"
draft: false
---

# AgentTool RL Improves Medical QA Recall and Accuracy

A new study introduces a diagnostic framework that decomposes static medical question‑answering into Knowledge, Recall, and Inference, and shows that enhancing Recall via a specialized reinforcement learning agent improves accuracy.

## 🔍 Overview
The authors present a diagnostic framework that splits static medical QA into three measurable abilities: Knowledge (recognition of question‑relevant facts), Recall (spontaneous retrieval of those facts), and Inference (answering when relevant knowledge is provided). They instantiate this framework on MedQA, MedMCQA, and MMLU‑Med.

## 🧩 How it Works
An intervention that matched knowledge‑point counts but varied model‑generated Recall shows that higher Recall scores raise answer accuracy by 2.4–6.5 points. Standard GRPO improves mainly medium‑ and high‑Recall questions in this setting.

The authors then propose AgentTool RL, which makes parametric Recall an on‑demand tool that runs in an isolated context. Reasoning and Recall trajectories receive separate group‑wise objectives, using final‑answer correctness and length‑regularized Recall coverage, respectively.

## ⚙️ Key Details
- Separate objectives for reasoning and Recall.
- AgentTool RL increases mean measured Recall after training.
- Five‑benchmark average accuracy improves from 66.2 % to 69.2 % on Qwen3‑8B.
- Five‑benchmark average accuracy improves from 71.4 % to 73.8 % on Qwen3.5‑9B.
- Matched‑SFT and same‑context controls confirm the contribution of Recall‑specific optimization and adaptive execution.

| Model | Accuracy Before | Accuracy After |
|---|---|---|
| Qwen3‑8B | 66.2 % | 69.2 % |
| Qwen3.5‑9B | 71.4 % | 73.8 % |

## 💡 Why it Matters
Recall consistently tracks downstream accuracy across six LLMs, whereas recognized Knowledge has a weaker or sometimes negative correlation. Enhancing Recall with AgentTool RL therefore provides a clear path to higher medical QA performance without sacrificing other model capabilities.

#MedicalQA #LLM #AgentTool #RecallOptimization #MedicalNLP

---

*Source: [Decoupling Medical LLM Reasoning with AgentTool Reinforcement Learning](https://arxiv.org/abs/2612.27998v1)*
