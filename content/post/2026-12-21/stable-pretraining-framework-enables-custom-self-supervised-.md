---
title: "Stable-pretraining framework enables custom self-supervised learning on PyTorch Lightning"
slug: "stable-pretraining-framework-enables-custom-self-supervised-learning-on-pytorch-lightning"
description: "stable-pretraining is a framework designed to help researchers compare and customize self-supervised learning (SSL) methods using PyTorch Lightning. It provides a modular, flexible design that..."
date: 2026-12-21T06:07:19+05:30
tags: [PyTorch, SelfSupervisedLearning, MachineLearning, AIResearch]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Software Development"]
image: "https://avatars.githubusercontent.com/u/170779490?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Stable-pretraining framework enables custom self-supervised learning on PyTorch Lightning

stable-pretraining is a framework designed to help researchers compare and customize self-supervised learning (SSL) methods using PyTorch Lightning. It provides a modular, flexible design that integrates components from libraries such as PyTorch, HuggingFace, and TorchMetrics.

## 🧩 How it works

- The framework utilizes a core workflow involving the Manager for checkpointing, local experiment logging, and resuming runs.
- Researchers define a forward function that returns a dictionary containing a scalar loss during training.
- Data is handled through a DataModule, while MultiViewTransform creates augmented views for inputs.
- Online probes can be attached to compute classifier metrics on detached embeddings.

## ⚙️ Key details

- Supported SSL methods include:

| Method | Description |
| :--- | :--- |
| SimCLR | Included in method catalog |
| DINO | Included in method catalog |
| MAE | Included in method catalog |
| BYOL | Included in method catalog |
| VICReg | Included in method catalog |
| LeJEPA | Included in method catalog |

- Runtime stages support fit, validate, and test cycles.
- The system features an opt-in experimental JAX backend.

## 🚀 Availability

- Users can install published releases or install from source to access the latest APIs.
- A quickstart command is available that runs one CPU epoch of SimCLR on synthetic images, requiring no GPU, dataset downloads, or service accounts. This serves as an installation check and functional example of the framework's interfaces.

#PyTorch #SelfSupervisedLearning #MachineLearning #AIResearch

---

*Source: [galilai-group/stable-pretraining](https://github.com/galilai-group/stable-pretraining)*
