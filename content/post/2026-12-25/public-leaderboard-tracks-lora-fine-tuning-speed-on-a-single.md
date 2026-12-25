---
title: "Public Leaderboard Tracks LoRA Fine-Tuning Speed on a Single L40S"
slug: "public-leaderboard-tracks-lora-fine-tuning-speed-on-a-single-l40s"
description: "A new public leaderboard called modded-nanogpt has launched, centered on a simple question: how fast can you LoRA-fine-tune a small language model to a fixed accuracy bar on a single L40S GPU? The..."
date: 2026-12-25T18:09:01+05:30
tags: [LoRA, finetuning, L40S, GSM8K, SQuAD, Qwen]
categories: ["AI", "Machine Learning", "Natural Language Processing", "Model Optimization", "Open Source"]
image: "https://avatars.githubusercontent.com/u/48950142?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Public Leaderboard Tracks LoRA Fine-Tuning Speed on a Single L40S

A new public leaderboard called modded-nanogpt has launched, centered on a simple question: how fast can you LoRA-fine-tune a small language model to a fixed accuracy bar on a single L40S GPU? The project freezes the task, the hardware, and the verification protocol, then publishes a wall-clock record list that anyone can attempt and re-verify.

## 🔍 Overview

modded-nanogpt is a frozen-task, frozen-hardware benchmark with a public leaderboard of wall-clock records. The core constraint is training wall-clock: lower wins, and every entry must meet the same hardware and parameter caps. Two tracks use deliberately different model families and task types, so a technique only proves general by winning on both.

## 🧩 How It Works

- Every record is independently re-run 3× with fresh seeds on identical hardware before it counts.
- Attempting and verifying are free: official timing runs on a Modal L40S sandbox, and Modal's free monthly compute credits cover full runs, so anyone can compete and anyone can re-verify any record with one command.
- Participants control everything else: LoRA rank and placement, quantization, learning-rate schedules, sequence packing, data subset selection and ordering, custom kernels, and when to stop.
- You can train on 1,000 well-chosen examples for 90 seconds if you can clear the bar.

## ⚙️ Key Details

| Track | Model | Task | Target | Data | Trainable Params |
|-------|-------|------|--------|------|-----------------|
| 1 | Qwen2.5-1.5B | GSM8K math | ≥ 57.0% exact-match | GSM8K `train` split only | adapter-only, ≤ 30M |
| 2 | SmolLM2-1.7B | SQuAD v1.1 QA | ≥ 75.5% EM | SQuAD `train` split only | adapter-only, ≤ 30M |

Hardware for both tracks: 1× L40S (48 GB) on a Modal sandbox.

The baseline for Track 1 is plain LoRA r=16 on all linear layers, 3 epochs, cosine LR — no tricks. The Track 2 baseline is plain LoRA r=16 on SQuAD, first 20k examples, 1 epoch, full-sequence loss.

**Current records:**

- **Track 1 — 0m 22s** by @slippylolo: direct-from-safetensors Qwen load with a warmed page cache, then 12 optimizer updates (8 full-network, then 4 through only the top decoder layer over a cached BF16 frozen-prefix boundary).
- **Track 2 — 0m 50s** by @abacon: Track 2 port of the Track 1 stack — shortest-4k pruning, best-fit packing, fused base+LoRA-A GEMMs, chunked completion-only CE, 0.75 epoch on SmolLM2-1.7B.

## 🚀 Availability

The project lives at [modded-nanogpt](https://github.com/KellerJordan/modded-nanogpt). Official timing runs execute on a Modal L40S sandbox, and Modal's free monthly compute credits cover full runs, keeping the barrier to entry at a single command.

## 💡 Why It Matters

The stated motivation: the author fine-tunes small models on a budget and couldn't tell which speedup claims were real. Every technique — DoRA, rsLoRA, Unsloth, packing tricks — reports numbers on different models and data. By fixing hardware, task, and verification in one place, modded-nanogpt lets comparable wall-clock numbers actually line up.

#LoRA #fine-tuning #L40S #GSM8K #SQuAD #Qwen

---

*Source: [Saivineeth147/lora-speedrun](https://github.com/Saivineeth147/lora-speedrun)*
