---
title: "Updated Survey and Curated Repository for VLM Continual Learning"
slug: "updated-survey-and-curated-repository-for-vlm-continual-learning"
description: "A new version of the continual learning survey for vision‑language models has been released, along with an expanded curated repository."
date: 2026-12-27T12:07:48+05:30
tags: [VisionLanguage, ContinualLearning, MLLM, Survey, Research]
categories: ["AI", "Machine Learning", "Computer Vision", "Natural Language Processing", "Research"]
image: "https://avatars.githubusercontent.com/u/40997704?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Updated Survey and Curated Repository for VLM Continual Learning

A new version of the continual learning survey for vision‑language models has been released, along with an expanded curated repository.

## 🔍 Overview
- Survey paper “Continual Learning for VLMs: A Survey and Taxonomy Beyond Forgetting” (v3) on arXiv.
- Repository offers a curated list of papers, codebases, and datasets for VLM and MLLM continual learning.

## 📚 Expanded Content
- Updated publication venues and official code repositories for listed arXiv papers.
- Added 30+ latest top‑tier conference/journal papers (NeurIPS/ICML/ICLR/CVPR/ECCV/ACL/EMNLP/AAAI/ACM MM/TPAMI/IJCV/TMM/TCSVT).
- Expanded Datasets & Benchmarks with VLM/MLLM Agent CL and Remote Sensing / Self‑Evolving (RSI) benchmarks.

## 🧩 Key Challenges
- Cross‑Modal Feature Drift: degradation of alignment between visual and textual feature spaces during updates.
- Shared Module Interference: destructive weight updates in shared components like cross‑attention layers.
- Zero‑Shot Capability Erosion: loss of generalization to unseen tasks after fine‑tuning on specific downstream tasks.

## 🛠️ Solution‑Driven Taxonomy
- Multi‑Modal Replay (MMRE): revisit previous knowledge via explicit data storage or implicit generation.
- Cross‑Modal Regularization (CREG): preserve alignment by imposing constraints on loss or update process.
- Parameter‑Efficient Adaptation (PEA): freeze main pre‑trained model, update small number of parameters using prompts, adapters, low‑rank updates.

## 📊 Benchmarks & Metrics
- Multi‑Domain Task‑Incremental Learning on MTIL (CLIP ViT‑B/16).
- Transfer: measures zero‑shot generalization on unseen future tasks.
- Avg.: measures mean accuracy across all learning stages.
- Last: measures final retained accuracy across all 11 domains.

## 🗂️ Repository & Community
- Under active maintenance; continuously updated with new papers, code, benchmarks.
- Includes citations.bib with 290+ curated BibTeX entries (foundational CL, CLIP‑based CL, MLLM continual instruction tuning, Agent/VLA CL, benchmarks).
- Quick‑reference comparison of representative baselines and state‑of‑the‑art methods.
- New SOTA results can be submitted via Issue Template.

#VisionLanguage #ContinualLearning #MLLM #Survey #Research

---

*Source: [YuyangSunshine/Awesome-Continual-learning-of-Vision-Language-Models](https://github.com/YuyangSunshine/Awesome-Continual-learning-of-Vision-Language-Models)*
