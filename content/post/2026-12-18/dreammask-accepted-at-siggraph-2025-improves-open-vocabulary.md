---
title: "DreamMask accepted at SIGGRAPH 2025 improves open-vocabulary segmentation"
slug: "dreammask-accepted-at-siggraph-2025-improves-open-vocabulary-segmentation"
description: "DreamMask, a framework for improving open-vocabulary segmentation through imagination-aided training, was accepted at ACM SIGGRAPH 2025. The method combines novel sample synthesis with feature..."
date: 2026-12-18T12:07:47+05:30
tags: [SIGGRAPH, ComputerVision, Segmentation, CLIP, OpenVocabulary]
categories: ["AI", "Computer Vision", "Machine Learning", "Image Segmentation", "Generative AI"]
image: "https://avatars.githubusercontent.com/u/34411318?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# DreamMask accepted at SIGGRAPH 2025 improves open-vocabulary segmentation

DreamMask, a framework for improving open-vocabulary segmentation through imagination-aided training, was accepted at ACM SIGGRAPH 2025. The method combines novel sample synthesis with feature alignment to enhance the performance of models like FC-CLIP.

## 🔍 Overview

DreamMask addresses the challenge of segmenting objects in categories that were not explicitly labeled during training. It achieves this by generating synthetic examples of novel concepts and using them to refine the model's internal representations.

*   **Academic Recognition**: Accepted at ACM SIGGRAPH 2025.
*   **Core Task**: Improves open-vocabulary segmentation.
*   **Base Models**: Built upon FC-CLIP and Mask2Former architectures.

## 🧩 How it works

The framework operates through two main components: Novel Sample Synthesis (NSS) and Imagination-Aided Training (IAT).

*   **Novel Sample Synthesis (NSS)**: Uses Large Language Models (LLM) to discover related categories via Category Name Association. It then generates context-aware layouts and produces realistic synthetic images using layout-to-image diffusion models such as LayoutGPT.
*   **Imagination-Aided Training (IAT)**: Maintains a "real feature memory bank" per class. It extracts CLIP features from synthetic objects and aligns them to real prototypes using a cosine distance loss. This process distills the imagined synthetic samples into the open-vocabulary model.

## ⚙️ Key details

*   **Integration**: Designed to be drop-in compatible with standard Detectron2 training scripts.
*   **Filtering**: Uses SAM and CLIP-based mask generation with score-based selection to filter high-quality synthetic samples.
*   **Training Loss**: Computes a combined loss defined as $L = L_{\text{seg}} + \lambda L_{\text{sra}}$, where $L_{\text{sra}}$ is the synthetic-real alignment loss.
*   **Performance**: FC-CLIP + DreamMask outperforms vanilla FC-CLIP on all benchmarks. Specific improvements were noted on ADE20K-150 novel categories, with substantial gains in classes like "stairway" and "awning".
*   **Compatibility**: The alignment principle is applicable to other open-vocabulary models, including ODiSE and MAFT.

## 🚀 Availability

*   **Environment**: Requires Python 3.x, PyTorch, CUDA, and Detectron2.
*   **Dependencies**: Includes `pycocotools`, `timm`, and CLIP.
*   **Repository Structure**: The `IAT/` directory contains the DreamMask-aware meta-architecture and training scripts, such as `train_net_nss.py`.
*   **License**: Released under the same license terms as upstream FC-CLIP and Mask2Former, with additional modifications for DreamMask.

#SIGGRAPH #ComputerVision #Segmentation #CLIP #OpenVocabulary

---

*Source: [yuanpengtu/DreamMask](https://github.com/yuanpengtu/DreamMask)*
