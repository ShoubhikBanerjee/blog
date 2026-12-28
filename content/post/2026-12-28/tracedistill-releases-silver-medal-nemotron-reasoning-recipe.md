---
title: "tracedistill releases silver-medal Nemotron reasoning recipe as tested library"
slug: "tracedistill-releases-silver-medal-nemotron-reasoning-recipe-as-tested-library"
description: "The team VCDAD has extracted the core of their silver-medal solution to the NVIDIA Nemotron Model Reasoning Challenge into a small, tested library called `tracedistill`. The code was placed in the..."
date: 2026-12-28T18:10:32+05:30
tags: [Kaggle, NVIDIA, LoRA, ChainofThought, MixtureofExperts, Finetuning]
categories: ["AI", "Large Language Models", "Reinforcement Learning", "Model Optimization", "Computer Vision"]
image: "https://avatars.githubusercontent.com/u/94409450?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# tracedistill releases silver-medal Nemotron reasoning recipe as tested library

The team VCDAD has extracted the core of their silver-medal solution to the NVIDIA Nemotron Model Reasoning Challenge into a small, tested library called `tracedistill`. The code was placed in the top 1.6% of the competition (rank 65 out of 4,182).

## 🧩 How it works

The library is designed for tasks where the grading program cannot execute user code, meaning the entire solving procedure must reside within the model's own chain-of-thought. It accepts `(problem, teacher chain-of-thought, answer)` triples to train a LoRA adapter that reasons step-by-step and then outputs a parseable `boxed{}` answer.

## ⚙️ Key details

The recipe relies on three specific mechanisms:

- **A strict format contract**: The supervised fine-tuning target is built to be byte-for-byte identical to the evaluation protocol (`</think>

` followed by `\boxed{answer}`). The reasoning steps from the teacher trace are decoupled from the final answer, which is rewritten using the authoritative label. This ensures the training input matches the evaluation input, allowing the model to reliably box a correct answer.
- **Two-phase `Train → Nudge`**: The process begins with a hard, fast pass using a high learning rate and clipping turned off for broad coverage. It is followed by a tiny continuation phase using one-fortieth of the initial learning rate, a cosine schedule, and clipping turned on. This second phase targets hard problem types while including a sprinkle of fresh, easy data to prevent catastrophic forgetting.
- **Type-stratified batching**: With a very small effective batch size, a naive shuffle can cause the gradient to swing wildly if a batch contains only one problem type. The library uses a round-robin "deal the cards" order to keep every effective batch balanced by type.
- **Architecture-aware LoRA**: The competition base model is a hybrid Mamba-2 and MoE (Mixture of Experts) architecture. The LoRA targets cover SSM `in_proj/out_proj`, attention layers (including Phi-3/4 `qkv_proj`), and MLP layers (including `gate_up_proj`). The library also includes `detect_fused_moe_3d_params` to detect 3D fused MoE weights.

## 🚀 Availability

The library is available as a generalized core that can be run on custom data. The original medal-winning code is preserved verbatim in a `competition/` directory, and it is pinned to the library byte-for-byte through golden tests in a `tests/` directory.

#Kaggle #NVIDIA #LoRA #Chain-of-Thought #Mixture-of-Experts #Fine-tuning

---

*Source: [DaoyuanLi2816/tracedistill](https://github.com/DaoyuanLi2816/tracedistill)*
