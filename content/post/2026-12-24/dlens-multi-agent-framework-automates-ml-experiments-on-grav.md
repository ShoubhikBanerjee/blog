---
title: "DLens Multi-Agent Framework Automates ML Experiments on Gravitational Lenses"
slug: "dlens-multi-agent-framework-automates-ml-experiments-on-gravitational-lenses"
description: "DLens, a multi-agent framework built on Pydantic AI, was presented as a spotlight talk at the AAAI 2026 Fall Symposium on Parsimonious Scientific Machine Learning and published in the *Proceedings of..."
date: 2026-12-24T18:08:30+05:30
tags: [DLens, GravitationalLensing, AIAgents, PydanticAI, AAAI2026, MachineLearning]
categories: ["AI", "Machine Learning", "AI Agents", "Astrophysics", "Computer Vision"]
image: "https://avatars.githubusercontent.com/u/77744305?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# DLens Multi-Agent Framework Automates ML Experiments on Gravitational Lenses

DLens, a multi-agent framework built on Pydantic AI, was presented as a spotlight talk at the AAAI 2026 Fall Symposium on Parsimonious Scientific Machine Learning and published in the *Proceedings of the AAAI Symposium Series*. It runs machine learning experiments on simulated strong gravitational lenses, combining language-model decision-making with Python tool execution.

## 🔍 Overview

DLens is a multi-agent framework that automates the full pipeline of a gravitational-lensing experiment, from image generation through network search to model training and iterative tuning. Language-model agents make the decisions; Python tools do the work and compute every metric. Agents pass typed Pydantic schemas to each other rather than raw image arrays, keeping prompts small.

## 🧩 How it works

The pipeline proceeds through several agent-driven stages:

- **Image generation:** DLens generates labelled lensing images with DeepLenseSim (which uses lenstronomy and pyHalo), or it writes its own lenstronomy script, runs it in a sandbox, and checks the image.
- **Network proposal and training:** An LLM proposes candidate networks, a judge agent shortlists them, and PyTorch trains each one.
- **Iterative tuning:** A ReAct planner reads compact training and validation metrics and proposes one change at a time (e.g., data augmentation) until a stopping rule is met.

## ⚙️ Key details

On a three-class dark matter substructure benchmark (no substructure, cold dark matter, and ultralight axion dark matter) with 1,800 training images, DLens's search identified a compact CNN, `cnn_medium_s4`, that outperforms a ResNet-34 baseline with 8.4× fewer parameters. Both models were scored once on a separate 1,800-image test set:

| Model | Parameters | Score 1 | Score 2 |
|---|---|---|---|
| DLens CNN (`cnn_medium_s4`) | 2.54M | 87.06% | 0.9700 |
| ResNet-34 | 21.28M | 81.00% | 0.9293 |

The complete search and tuning pipeline ran in 21.0 minutes on a single workstation.

## 🚀 Availability

- After two install steps, the entire workflow runs offline with no API key, GPU, or network connection required.
- The repository pins Python 3.12 in `.python-version`, the version used by both CI and the paper's runs.

#DLens #GravitationalLensing #AIAgents #PydanticAI #AAAI2026 #MachineLearning

---

*Source: [ML4SCI/DeepLense-AI-Scientist](https://github.com/ML4SCI/DeepLense-AI-Scientist)*
