---
title: "CleanJepa Introduces Minimal PyTorch Implementations of JEPA and Latent World Models"
slug: "cleanjepa-introduces-minimal-pytorch-implementations-of-jepa-and-latent-world-models"
description: "A new, minimal, pure-PyTorch library called CleanJepa has been released to provide Joint Embedding Predictive Architecture (JEPA) and latent world models for machine learning researchers. It contains..."
date: 2026-12-06T22:07:20+05:30
tags: [PyTorch, MachineLearning, DeepLearning, AIResearch]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Deep Learning"]
image: "https://avatars.githubusercontent.com/u/170191990?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# CleanJepa Introduces Minimal PyTorch Implementations of JEPA and Latent World Models

A new, minimal, pure-PyTorch library called CleanJepa has been released to provide Joint Embedding Predictive Architecture (JEPA) and latent world models for machine learning researchers. It contains zero framework bloat, offering encoders, predictors, regularizers, planners, and evaluation as standalone, modular components with documented tensor shapes.

## 🔍 Overview
CleanJepa offers a clean development experience designed to maximize transparency and speed:
* **Zero Framework Bloat:** The repository uses only `torch` without trainer classes, configuration systems, or custom runtimes.
* **Single-File Recipes:** Each recipe is contained in a single file, putting the entire training loop—from data loading to `optimizer.step()`—fully in view.
* **Fast Execution:** It leverages SDPA flash attention, `torch.compile`, mixed precision, fused AdamW, and multi-GPU capabilities with `torchrun`.
* **Accessible Training:** Models can be trained on a consumer GPU, such as an RTX 3060, reducing training times to minutes per level rather than days.

## 🧩 How it works
The repository includes distinct recipes and configurations for training various JEPA and world models:

| Model / Recipe | Script Preset or Commands | Components |
| :--- | :--- | :--- |
| **LeWM** | `train_wm.py --preset lewm` | ViTEncoder, ARPredictor, SIGReg (LeJEPA) |
| **LpWM** | `train_wm.py --preset lpwm` | RDMReg (Rectified LpJEPA) |
| **VICReg world model** | `train_wm.py --preset vicreg` | VICReg |
| **DINO-WM** | `train_wm.py --preset dino-wm` | FrozenDINOv2Encoder |
| **Token world model** | `train_wm.py --rep patches --head residual` | TokenPredictor (joint or factorized) |
| **V-JEPA 2-AC** | `train_vjepa2_ac.py` | ACPredictor, VJEPA2ACWorldModel |
| **I-JEPA** | `train_ijepa.py` | ViTEncoder, EMAEncoder |

## ⚙️ Key details
CleanJepa includes a benchmark of six levels, representing six core problems in world modeling:

| Level | Dataset | Board / Environment | Problem |
| :--- | :--- | :--- | :--- |
| **L0** | [grid9-l0-empty](https://huggingface.co/datasets/CleanJepa/grid9-l0-empty) | Empty board | Plain movement |
| **L1** | [grid9-l1-maze](https://huggingface.co/datasets/CleanJepa/grid9-l1-maze) | S-maze | Walls that force detours |
| **L2** | [grid9-l2-distractor](https://huggingface.co/datasets/CleanJepa/grid9-l2-distractor) | Maze with flicker and a drifting square | Ignoring motion the actions do not cause |
| **L3** | [grid9-l3-push](https://huggingface.co/datasets/CleanJepa/grid9-l3-push) | One pushable block | Sparse contact, irreversible corners |
| **L4** | [grid9-l4-stochastic](https://huggingface.co/datasets/CleanJepa/grid9-l4-stochastic) | Moves slip half the time | Two-outcome dynamics |
| **L5** | [grid9-l5-wind](https://huggingface.co/datasets/CleanJepa/grid9-l5-wind) | Hidden per-episode wind | Partial observability |

## 🚀 Availability
Researchers can install CleanJepa and run the model recipes with the following commands:

To install CleanJepa with world model dependencies:
```bash
pip install -e ".[wm]"
```

To run the training loop for a world model with the `lewm` preset:
```bash
python recipes/train_wm.py --preset lewm --data CleanJepa/grid9-l1-maze/grid_l1.h5 --frameskip 1
```

To run the evaluation script for planning:
```bash
python recipes/eval_plan.py --env grid9-l1 --ckpt runs/grid9_l1/epoch_10.pt
```

#PyTorch #MachineLearning #DeepLearning #AIResearch

---

*Source: [HappyFox001/CleanJepa](https://github.com/HappyFox001/CleanJepa)*
