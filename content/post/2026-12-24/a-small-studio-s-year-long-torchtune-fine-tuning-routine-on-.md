---
title: "A Small Studio's Year-Long Torchtune Fine-Tuning Routine on Windows 11"
slug: "a-small-studio-s-year-long-torchtune-fine-tuning-routine-on-windows-11"
description: "Torchtune, a PyTorch-native library for writing and running fine-tuning recipes for large language models, has become the core of a small studio's daily engineering loop, running on a Windows 11..."
date: 2026-12-24T22:10:46+05:30
tags: [PyTorch, Torchtune, FineTuning, LLM, OpenSource, Workflow]
categories: ["AI", "Machine Learning", "Large Language Models", "Open Source", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/371997265?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# A Small Studio's Year-Long Torchtune Fine-Tuning Routine on Windows 11

Torchtune, a PyTorch-native library for writing and running fine-tuning recipes for large language models, has become the core of a small studio's daily engineering loop, running on a Windows 11 workstation for roughly a year.

## 🔍 Overview

- Torchtune is an open source project maintained under the PyTorch umbrella at Meta Platforms, Inc.
- The practitioner is a machine learning engineer at a small studio.
- The work centres on adapting open language models to niche internal datasets, then handing quantized builds to the product team.
- Recipe configs keep the engineer from rewriting training loops every time — described as the main reason for sticking with Torchtune.

## 🧩 The Daily Workflow

- Mornings start with a recipe YAML and a `tune run` call against a dataset cleaned the night before.
- The engineer watches the loss in the console, tweaks batch size, and reruns.
- The typical recipe copy is `full_finetune_single_device` or a LoRA variant, dropped into a project folder; only the dataset and model sections of the YAML are edited.
- Running `tune ls` first confirms what recipes are available, saving guesswork.
- For LoRA runs, `save_adapter_weights_only` is set so checkpoints stay small, and a validation run is kicked off every few epochs alongside the console loss.
- If loss plateaus, the learning rate is bumped slightly and the run resumes from the last checkpoint.
- The session ends with a generation check via `tune run generate`, comparing a handful of prompts side by side.
- Adapter weights are then exported, the exact config is noted in a handoff doc, and the path is passed to whoever is building the inference side.

The whole process is summarised by the engineer as "nothing fancy, but reproducible."

## 💡 A Habit Worth Keeping

- Version the recipe YAML in git from day one, right next to the data prep script.
- Every time a run surprises you, that file is the only honest record of what changed.
- Skip it and you will repeat experiments without knowing it.

## 🚀 Availability

- Torchtune is open source and maintained under the PyTorch umbrella at Meta Platforms, Inc.
- PyTorch and Torchtune are trademarks of their respective owners.
- This write-up is independent and is not affiliated with or endorsed by Meta.

#PyTorch #Torchtune #FineTuning #LLM #OpenSource #Workflow

---

*Source: [dkara55/torchtune](https://github.com/dkara55/torchtune)*
