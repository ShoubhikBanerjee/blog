---
title: "Red Hat AI Innovation Team Updates Training Hub with New Features"
slug: "red-hat-ai-innovation-team-updates-training-hub-with-new-features"
description: "The Red Hat AI Innovation Team has developed Training Hub, an algorithm-focused interface for common LLM training, continual learning, and reinforcement learning techniques. New updates bring..."
date: 2026-12-03T12:14:01+05:30
tags: [RedHat, MachineLearning, LLM, ReinforcementLearning, FineTuning]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Software Development"]
image: "https://avatars.githubusercontent.com/u/197450170?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Red Hat AI Innovation Team Updates Training Hub with New Features

The Red Hat AI Innovation Team has developed Training Hub, an algorithm-focused interface for common LLM training, continual learning, and reinforcement learning techniques. New updates bring expanded fine-tuning, memory-efficient training, and reinforcement learning capabilities.

## ⚙️ Key details

- Fine-tune language models on supervised datasets
- OSFT allows fine-tuning while controlling how much existing behavior to preserve
- Parameter-efficient fine-tuning using LoRA with supervised fine-tuning
- Memory-efficient training with significantly reduced VRAM requirements
- Single-GPU and multi-GPU distributed training support
- Unsloth backend for 2x faster training and 70% less memory usage
- Support for QLoRA (4-bit quantization) for lower memory usage
- Compatible with messages and Alpaca dataset formats
- Train LoRA adapters on tool-calling agents using Group Relative Policy Optimization with reinforcement learning from verifiable rewards
- Single-turn and multi-turn tool-call verification with automatic per-turn decomposition
- Two backends: OpenPipe ART + Unsloth GRPO (single-GPU, fast iteration) and verl (multi-GPU, scales to 70B+)
- Built-in reward functions for tool-call correctness, or bring your own
- Zero API cost training using ground-truth trace decomposition
- Full-parameter GRPO training via the verl backend
- Trains all model weights instead of LoRA adapters
- Same data formats and reward functions as LoRA + GRPO

#RedHat #MachineLearning #LLM #ReinforcementLearning #FineTuning

---

*Source: [Red-Hat-AI-Innovation-Team/training_hub](https://github.com/Red-Hat-AI-Innovation-Team/training_hub)*
