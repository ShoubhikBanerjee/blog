---
title: "IBM Research launches Programmatic Inference for Granite models"
slug: "ibm-research-launches-programmatic-inference-for-granite-models"
description: "IBM Research introduced Programmatic Inference (ProgInf), a training and inference recipe that combines model calls, generated checks, and local repair into a request‑specific Python program."
date: 2026-12-15T06:15:01+05:30
tags: [ProgrammaticInference, Granite, AIResearch, ModelVerification]
categories: ["AI", "Machine Learning", "Natural Language Processing", "AI Safety", "Model Engineering"]
image: "https://cdn-uploads.huggingface.co/production/uploads/607a8623921db717010c7cae/e-Fg8AtOzE899JCL8V6EK.gif"
author: "Shoubhik Banerjee"
draft: false
---

# IBM Research launches Programmatic Inference for Granite models

IBM Research introduced Programmatic Inference (ProgInf), a training and inference recipe that combines model calls, generated checks, and local repair into a request‑specific Python program.

## 🔍 Overview
- ProgInf consists of two parts: a **Program Generator** that writes a Python program for each request, and an **Executor** that answers the program’s model calls.
- The generator is trained with a lightweight LoRA adapter; the executor runs the Granite base model without the adapter.
- Programs are written using **Mellea**, an open‑source Python library that supports model calls, checks, and repair.

## 🧩 How it works
- The generator translates the request’s stated or implied requirements into Python checks or model judgments.
- When a check fails, the program retries the associated model call with feedback, respecting a fixed attempt budget.
- At inference time, a vLLM‑hosted Granite base model serves both roles: the generator receives the ProgInf LoRA, while the program’s model calls use the unchanged base model.
- The generated Python runs in a resource‑limited sandbox; the service returns the answer, the code, and an execution trace.

## ⚙️ Key details
- **Mellea** provides the session and helpers for model calls, checks, and repair strategies.
- The service includes a Python validator that can enforce structural constraints (e.g., column headings, row limits, word limits) and a model judgment to assess content relevance.
- The answer is accompanied by the program and a trace showing which checks were satisfied, which calls were retried, and any remaining unsatisfied checks.

## 📊 Results
| Model Size | Avg Score Increase |
|------------|--------------------|
| 3B | 4.7 |
| 8B | 5.3 |

- The 3B Granite model with ProgInf attains the instruction‑following performance of a direct 8B model (average score: **42.1** vs. **41.0**).

## 💡 Why it matters
- Enables early detection of checkable requirements before the final answer is returned.
- Feedback‑guided retries preserve completed work and improve overall answer quality.
- Allows smaller models to match the performance of larger models on instruction‑following benchmarks.
- Provides a unified framework that can be applied to different models and tasks.


![figure](https://huggingface.co/datasets/ibm-research/programmatic-inference-blog-assets/resolve/main/blog/programmatic-inference/figure-1-moon-hires.gif)

![figure](https://huggingface.co/datasets/ibm-research/programmatic-inference-blog-assets/resolve/main/blog/programmatic-inference/figure-2-moon-hires-v3.gif)

![figure](https://huggingface.co/datasets/ibm-research/programmatic-inference-blog-assets/resolve/main/blog/programmatic-inference/figure-3-overall-scores.png)

#ProgrammaticInference #Granite #AIResearch #ModelVerification

---

*Source: [Programmatic Inference: Compiling Requests into Self-Verifying Programs](https://huggingface.co/blog/ibm-research/programmatic-inference)*
