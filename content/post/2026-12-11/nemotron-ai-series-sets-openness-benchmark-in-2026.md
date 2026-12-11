---
title: "Nemotron AI Series Sets Openness Benchmark in 2026"
slug: "nemotron-ai-series-sets-openness-benchmark-in-2026"
description: "Nemotron’s latest AI releases continue to set the benchmark for openness, with four models achieving 83 / 100 on the Artificial Analysis Openness Index and being the sole open‑source family offering..."
date: 2026-12-11T18:15:43+05:30
tags: [OpenSource, TrainingData, SyntheticData, NVIDIA, Mozilla]
categories: ["AI", "Machine Learning", "Open Source AI", "Data Generation", "AI Training"]
image: "https://cdn-uploads.huggingface.co/production/uploads/68d2fec8856b85d927e44d32/bYDLlZ7wNENkPPLdi-NfX.png"
author: "Shoubhik Banerjee"
draft: false
---

# Nemotron AI Series Sets Openness Benchmark in 2026

Nemotron’s latest AI releases continue to set the benchmark for openness, with four models achieving 83 / 100 on the Artificial Analysis Openness Index and being the sole open‑source family offering training data, as reported in Mozilla’s September 2026 review.

## 🔍 Overview
- Nemotron 3 Nano, 3 Super, 3 Ultra, and 3.5 Super VL each scored 83 / 100 on the Artificial Analysis Openness Index.
- Mozilla’s September 2026 State of Open Source AI report identified Nemotron as the only model family making any training data available.
- The seven Nemotron 3 and 3.5 models use 72 publicly available Hugging Face datasets.

## 🧩 How it works
- Synthetic data generation enables high‑quality training data at scale.
- Nemotron builds on community contributions from Common Crawl, open‑source code, and models that help generate synthetic training data.
- Released datasets include:
  - Nemotron‑CC (English web text from Common Crawl, 9.1 trillion tokens in 3 Ultra’s mix)
  - Nemotron‑Pretraining‑Code (curated GitHub code plus synthetic code)
  - Nemotron‑CC‑Math
  - Specialized sets for STEM reasoning, scientific coding, and law.
- NVIDIA publishes SFT datasets on Hugging Face (chat, instruction following, math, science, code, software engineering, agentic tool use, safety, multilingual use) in the Nemotron‑Post‑Training collection.
- Many of these datasets are synthetic, built from prompts with answers written by strong open teacher models and then verified.
- RL training blends are released for 3 Nano, 3 Super, 3 Ultra, and 3.5 Lightning, built on NeMo Gym.
- Each of the seven public blends for 3 Ultra holds about 338,000 prompts, a quarter for instruction following, and the rest for tool use, software engineering, math, and coding.
- Training tokens: 3 Nano and 3 Super used ~25 trillion tokens; 3 Ultra used ~20 trillion.
- The model practices RL tasks that can be checked automatically (unit tests, known math answers, schema checks for tool calls) and learns from the scores.
- Filters remove malformed examples, repetitive reasoning, and politically aligned content.

## ⚙️ Key Details
| Model | Training Tokens | Dataset Mix | RL Blend Source |
|-------|-----------------|-------------|----------------|
| 3 Nano | ~25 trillion | Nemotron‑CC, Nemotron‑Pretraining‑Code, Nemotron‑CC‑Math | NVIDIA NeMo Gym |
| 3 Super | ~25 trillion | Same as 3 Nano | NVIDIA NeMo Gym |
| 3 Ultra | ~20 trillion | 9.1 trillion tokens from Nemotron‑CC + other sets | NVIDIA NeMo Gym |
| 3.5 Lightning | – | – | NVIDIA NeMo Gym |

## 🚀 Availability
- All seven Nemotron models are publicly released on Hugging Face.
- Training datasets are a subset of the data used to train Nemotron models.
- For image data, annotations and pointers to source images are provided.
- NVIDIA’s Nemotron‑Post‑Training collection is freely available on Hugging Face.

## 💡 Why it matters
- The combination of high AAI scores, public training data, and synthetic data generation demonstrates a sustainable approach to open‑source AI.
- The large-scale token counts and diverse dataset mix support strong performance across instruction following, tool use, math, and coding.
- The release of RL blends and verification pipelines illustrates a transparent model‑development pipeline.
- A $26 billion investment over five years will further support open‑model development, reinforcing the ecosystem.


![figure](https://cdn-uploads.huggingface.co/production/uploads/68d2fec8856b85d927e44d32/vGnR8JEwJNZTrP6DRpzka.png)

![figure](https://cdn-uploads.huggingface.co/production/uploads/68d2fec8856b85d927e44d32/QRXNDSz7cOEbBviqWQeJE.png)

![figure](https://cdn-uploads.huggingface.co/production/uploads/68d2fec8856b85d927e44d32/3VXfRpnj_kMcKPjvIjvEy.png)

#OpenSource #TrainingData #SyntheticData #NVIDIA #Mozilla

---

*Source: [The Open Data Behind Nemotron Models](https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models)*
