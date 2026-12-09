---
title: "RewardHarness code released for self-evolving image-editing evaluation"
slug: "rewardharness-code-released-for-self-evolving-image-editing-evaluation"
description: "Code for RewardHarness, a self-evolving agentic post-training framework accepted at the Conference on Language Modeling (COLM 2026), has been released. The framework achieves 47.4% on..."
date: 2026-12-09T12:07:43+05:30
tags: [RewardHarness, COLM2026, AgenticAI, ImageEditing, PostTraining]
categories: ["AI", "Machine Learning", "AI Agents", "Computer Vision", "Natural Language Processing"]
image: "https://avatars.githubusercontent.com/u/144196744?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# RewardHarness code released for self-evolving image-editing evaluation

Code for RewardHarness, a self-evolving agentic post-training framework accepted at the Conference on Language Modeling (COLM 2026), has been released. The framework achieves 47.4% on EditReward-Bench using only 100 preference demos without requiring reward-model training.

## 🧩 How it works

RewardHarness uses an evolved Library and a frozen Sub-Agent to produce a 1–4 preference judgment between two edited candidates of the same source image and instruction. The evolved Library outputs a scalar score that is directly compatible with the EditReward GRPO normalization.

## ⚙️ Key details

* **Reproduction:** A single `make reproduce` command runs the full pipeline (environment setup, vLLM serve, 5-iteration evolution, and benchmarking) and prints K=2/3/4 and GenAI-Bench accuracies in `results/`.
* **Custom Evolution:** Users can point `scripts/run_evolution.py` at any preference dataset of the same shape (~100 examples is enough) to grow a Skills + Tools library for specific evaluation criteria.
* **API:** `rewardharness.*` is the sole supported Python API.
* **Migration:** The deprecated `src.*` compatibility namespace has been removed; direct import replacements are documented in `MIGRATING.md`.
* **Documentation:** `WALKTHROUGH.md` provides a 9-step path from `git clone` to the first preference judgment.

## 🚀 Availability

* **Initial Release:** `v0.1.0` was released at [`TIGER-AI-Lab/RewardHarness`](https://github.com/TIGER-AI-Lab/RewardHarness) and mirrored at [`KlingAIResearch/RewardHarness`](https://github.com/KlingAIResearch/RewardHarness).
* **Dataset:** The `AgPerry/EditReward-Data-100` dataset on Hugging Face Hub contains 100 preference demos for evolution (train+val split), which are read by `scripts/run_evolution.py`.
* **Versioning:**
    * `v0.1.1` included a security patch to rotate and remove a hardcoded internal API key inadvertently shipped in `v0.1.0`.
    * `v0.2.0` provided a stable PyPI release with verified wheel/sdist and PEP 561 typing metadata.
    * `v0.3.0` removed the deprecated `src.*` package and published a full import migration map.
    * `v0.4.1` synchronized migration, security, and walkthrough documentation, and hardened post-publish verification against PyPI CDN propagation delays.

## 💡 Why it matters

The release allows researchers and developers to use agentic post-training for image-editing evaluation without the overhead of training a dedicated reward model. By supporting direct integration as a GRPO reward signal and providing a reproducible pipeline, it offers a standardized path for generating preference judgments from small datasets.

#RewardHarness #COLM2026 #AgenticAI #ImageEditing #Post-Training

---

*Source: [TIGER-AI-Lab/RewardHarness](https://github.com/TIGER-AI-Lab/RewardHarness)*
