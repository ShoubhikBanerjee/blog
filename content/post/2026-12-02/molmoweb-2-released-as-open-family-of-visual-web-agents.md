---
title: "MolmoWeb 2 Released as Open Family of Visual Web Agents"
slug: "molmoweb-2-released-as-open-family-of-visual-web-agents"
description: "MolmoWeb 2 is a new family of visual web agents designed to handle long-horizon browsing tasks out of the box. Released with open weights and training data, these agents can navigate the same pages..."
date: 2026-12-02T22:12:35+05:30
tags: [MolmoWeb, AIAgents, OpenSourceAI, MachineLearning]
categories: ["AI", "AI Agents", "Machine Learning", "Multimodal AI"]
image: "https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/Tb7Gm0zs0ibw3PsL9fTyU.png"
author: "Shoubhik Banerjee"
draft: false
---

# MolmoWeb 2 Released as Open Family of Visual Web Agents

MolmoWeb 2 is a new family of visual web agents designed to handle long-horizon browsing tasks out of the box. Released with open weights and training data, these agents can navigate the same pages and controls that people use, providing developers with a foundation to build and adapt agents for their own custom workflows.

## 🔍 Overview
- **Model Sizes**: Available in three sizes, ranging from a compact 4B model to a highly capable 27B model.
- **Base Architecture**: Builds on Qwen3.5, a multimodal model that processes both images and text.
- **Open Resources**: Release includes model weights, training data, technical report, data generation pipeline, training code, and evaluation harness for local setup.
- **Out-of-the-Box Capabilities**: Can execute complex, multi-step actions across different pages to fulfill user requirements.

## 🧩 How it works
MolmoWeb 2 was developed using a sequential training methodology to master web interactions:
- **Two-Stage Supervised Fine-Tuning (SFT)**: The agent is first taught fundamental browsing skills before progressing to more challenging tasks, multi-website workflows, and refusal examples.
- **Reinforcement Learning (RL)**: Used to refine agent performance through active experience on live websites. Rather than copying demonstrations, the agent attempts tasks independently and receives feedback on whether they were completed successfully.
- **Asynchronous RL Setup**: Enables the model to learn from completed attempts while other browser sessions are active. This parallelized training approach is approximately three times faster than a synchronous training workflow.
- **Single-Call Feedback**: To maximize efficiency, the model judge evaluates the agent's entire browsing attempt in a single call, rather than initiating a separate LLM call for every screenshot.

## ⚙️ Key details
Training of MolmoWeb 2 relied on a new dataset and achieved high task-completion and safety benchmarks.

### Dataset: MolmoWebMix 2
To power the supervised phase, developers created **MolmoWebMix 2**, a dataset containing approximately 34,000 browsing trajectories (sequential action steps). The dataset features:
- Tasks generated across a wide variety of publicly accessible websites to test unfamiliar interfaces.
- Task-revisits using GLM-5.3-Flash for workflows that the original data generation agent struggled to complete.
- Exercises requiring the agent to retrieve and combine information across multiple websites while maintaining user requirements.
- Embedded examples of harmful requests to teach the agent when to decline commands.

### Benchmarks & Performance
Reinforcement learning substantially improved the performance of the 27B model:

| Evaluation Benchmark | SFT Score | Post-RL Score | Evaluation Metric Description |
| :--- | :--- | :--- | :--- |
| **Online-Mind2Web** | 64.8% | 75.3% | Task success across live websites |
| **Odysseys** | 37.8% | 46.0% | Perfect completion of long, complex browsing workflows |
| **WebTailBench-Refusals** | — | 95.5% | Refusal rate of harmful requests (e.g. fraud, misinformation) |

In addition to these gains, the MolmoWeb 2 27B model's 46.0% perfect task completion on Odysseys positions it ahead of Claude Opus 4.6's reported 44.5%.

## 🚀 Availability
Developers can immediately download the weights, training data, and setup instructions. These resources are designed to help developers deploy MolmoWeb 2 on their own machines or adapt the agent to the specific websites and workflows they care about.

![figure](https://www.datocms-assets.com/64837/1796199096-molmoweb2-online-mind2web-pareto-fixed-v2.png)

![figure](https://www.datocms-assets.com/64837/1796199113-molmoweb2-odysseys-pareto-fixed-v2.png)

#MolmoWeb #AIAgents #OpenSourceAI #MachineLearning

---

*Source: [Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning](https://huggingface.co/blog/allenai/molmoweb2)*
