---
title: "CrossDLM distills autoregressive knowledge into diffusion language models"
slug: "crossdlm-distills-autoregressive-knowledge-into-diffusion-language-models"
description: "Researchers have introduced CrossDLM, a framework for distilling language knowledge across generative processes. It converts pretrained autoregressive (AR) checkpoints into diffusion language models..."
date: 2026-12-03T12:14:01+05:30
tags: [DiffusionModels, LanguageModels, KnowledgeDistillation, MachineLearning, NLP]
categories: ["AI", "Machine Learning", "Natural Language Processing", "AI Research", "Deep Learning"]
author: "Shoubhik Banerjee"
draft: false
---

# CrossDLM distills autoregressive knowledge into diffusion language models

Researchers have introduced CrossDLM, a framework for distilling language knowledge across generative processes. It converts pretrained autoregressive (AR) checkpoints into diffusion language models (DLMs), enabling parallel text generation while overcoming limitations of prior distillation methods.

## 🔍 Overview

Diffusion language models enable parallel text generation, but they operate differently from autoregressive models. Prior work relied on causal-prefix supervision, which does not fully account for the mismatch between the two generation processes. An AR teacher predicts from a left prefix, while a diffusion student reconstructs missing text using observed context on both sides. CrossDLM addresses this gap by creating a practical distillation pipeline between the two paradigms.

## 🧩 How it works

CrossDLM uses the teacher's sequence-level scores to evaluate candidate tokens in the context of subsequent text, providing supervision for bidirectional reconstruction. This supervision incorporates visible evidence while accounting for uncertainty in unresolved content. Shared teacher computation across token alternatives and aggregation over a small number of student-generated completions make this supervision practical.

## ⚙️ Key details

- Framework name: CrossDLM
- Converts pretrained AR checkpoints into DLMs
- Uses on-policy self-distillation
- Requires approximately 0.10B generated rollout tokens per model
- Employs sequence-level scoring from the AR teacher
- Supports bidirectional reconstruction supervision
- Aggregates over a small number of student-generated completions

| Component | Role |
|---|---|---|
| AR teacher | Provides sequence-level scores for candidate token evaluation |
| Diffusion student | Reconstructs missing text using context on both sides |
| CrossDLM framework | Distills language knowledge across generative processes |

## 💡 Why it matters

CrossDLM outperforms causal-prefix distillation across a range of benchmarks and model families, demonstrating that bridging the gap between autoregressive and diffusion generation processes yields tangible improvements.

#DiffusionModels #LanguageModels #KnowledgeDistillation #MachineLearning #NLP

---

*Source: [Distilling Language Knowledge Across Generative Processes](https://arxiv.org/abs/2612.03006v1)*
