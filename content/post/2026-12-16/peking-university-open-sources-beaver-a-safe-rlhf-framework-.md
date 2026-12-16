---
title: "Peking University Open-Sources Beaver, a Safe RLHF Framework for AI Alignment"
slug: "peking-university-open-sources-beaver-a-safe-rlhf-framework-for-ai-alignment"
description: "The PKU-Alignment team at Peking University has developed and open-sourced Beaver, a highly modular Reinforcement Learning from Human Feedback (RLHF) framework. It is the first framework that..."
date: 2026-12-16T22:11:09+05:30
tags: [AIalignment, RLHF, PekingUniversity, OpenSource, MachineLearning]
categories: ["AI", "Machine Learning", "Natural Language Processing", "Artificial Intelligence"]
image: "https://avatars.githubusercontent.com/u/129283536?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Peking University Open-Sources Beaver, a Safe RLHF Framework for AI Alignment

The PKU-Alignment team at Peking University has developed and open-sourced Beaver, a highly modular Reinforcement Learning from Human Feedback (RLHF) framework. It is the first framework that supports all stages from Supervised Fine-Tuning (SFT) to RLHF and Evaluation, and the first to take safety preferences into consideration during the RLHF stage.

## 🧩 How it works
The core objective of the Safe RLHF method is to train a model that is both helpful and harmless, aiming to achieve high reward and low cost.
* **Dual-Model Optimization**: The framework supports training for both a Reward Model and a Cost Model.
* **Comprehensive Stages**: It supports customized parameters, datasets, and pipelines for SFT, RLHF, and Safe RLHF training.
* **Safety Verification**: It provides multi-scale metrics to verify safety constraints, such as BIG-bench and GPT-4 Evaluation.

## ⚙️ Key details
The framework is designed to work with popular pre-trained models and has been adapted for broader language support:
* **Model Compatibility**: Supports training for popular pre-trained models including LLaMA, OPT, and Baichuan.
* **Language Extension**: Includes enhanced support for Chinese pre-training models and incorporates additional open-source Chinese datasets.

## 🚀 Availability
The PKU-Alignment team has released the Safe RLHF pipeline, training code, and evaluation results. The available resources include:
* **Models and Checkpoints**: The Beaver-7B v1, v2, and v3 models have been released on Hugging Face as the first milestone of the Safe RLHF training series. These are complemented by corresponding Reward Models (v1 / v2 / v3 / unified) and Cost Models (v1 / v2 / v3 / unified) checkpoints.
* **Datasets**: The PKU-SafeRLHF dataset version 1.0 has been open-sourced, and the PKU-Alignment/PKU-SafeRLHF safety preference dataset has been extended to contain over 300,000 examples. To support reproducible RLHF research, a human-labeled dataset containing up to 1 million pairs of helpful and harmless preferences is provided.
* **Research and Publications**: The team has released their Safe RLHF paper on arXiv, detailing the safe alignment algorithm and its implementation. This work has been accepted as an ICLR 2024 Spotlight.

#AIalignment #RLHF #PekingUniversity #OpenSource #MachineLearning

---

*Source: [PKU-Alignment/safe-rlhf](https://github.com/PKU-Alignment/safe-rlhf)*
