---
title: "Verl brings PPO, GRPO and on-policy distillation to single GPUs"
slug: "verl-brings-ppo-grpo-and-on-policy-distillation-to-single-gpus"
description: "Verl now supports running PPO, GRPO, and on-policy distillation on a single NVIDIA GPU, spanning consumer RTX cards as well as cloud T4/L4 and datacenter A100/H100 instances."
date: 2026-12-24T18:08:30+05:30
tags: [MachineLearning, NVIDIA, GPU, AI]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Hardware"]
image: "https://avatars.githubusercontent.com/u/94409450?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Verl brings PPO, GRPO and on-policy distillation to single GPUs

Verl now supports running PPO, GRPO, and on-policy distillation on a single NVIDIA GPU, spanning consumer RTX cards as well as cloud T4/L4 and datacenter A100/H100 instances.

## 🔍 Overview
- Users can bring verl configs, train locally, pick up interrupted runs, and export models.
- Actor, critic, reference, reward, and teacher roles share the GPU in phases.
- PyPI version `0.16.0` is stable, while `main` is for development.
- Native recipes are also available for SFT, DPO, and offline KD.

## 🧩 How it works
- **PPO**: Trains an actor and a separate critic.
- **GRPO**: Uses grouped rewards.
- **OPD**: Learns from teacher targets on the student's current rollouts.

## ⚙️ Key details
- **RTX 4080**: The Qwen3-0.6B/1.7B OPD workload completed eight updates over 32 distinct prompts at 3.1914 GiB peak reserved VRAM. An interruption after update four reproduced byte-identical trajectories, adapter, and optimizer tensors on resume. The SmolLM2-360M/1.7B workload used 1.4961 GiB.
- **Tesla T4**: Verified at 14.6 GiB (`sm_75`, auto `fp16`), 4/4 passed including 3B NF4 QLoRA GRPO at 3.45 GiB reserved.
- **NVIDIA L4**: Verified at 22.0 GiB (`sm_89`, `bf16`), 5/5 passed including unquantized 3B BF16 Actor+Critic PPO at 6.67 GiB and 7B NF4 QLoRA GRPO at 9.62 GiB.
- **NVIDIA A100‑SXM4‑80GB**: Verified at 79.3 GiB (`sm_80`, `bf16`), unquantized 7B BF16 GRPO and Actor+Critic PPO at 15.14 GiB reserved with byte-exact resume, alongside honest diagnostics for Ampere `sm_80` NF4 OPD replay and Qwen2.5‑3B/7B LM-head dimension guarding.

## 💡 Why it matters
- Familiar configs and visible training enable exact recovery and reusable outputs.
- Hardware planning helps fit a workload to your GPU, including negative and mixed results with their original data and scope.

#MachineLearning #NVIDIA #GPU #AI

---

*Source: [DaoyuanLi2816/mini-verl](https://github.com/DaoyuanLi2816/mini-verl)*
