---
title: "CompactifAI shrinks Physical Intelligence's π0.5 model to fit edge hardware"
slug: "compactifai-shrinks-physical-intelligence-s-0-5-model-to-fit-edge-hardware"
description: "A new compact Vision-Language-Action (VLA) model called Ash has been developed by applying CompactifAI technology to π0.5, a leading open-source robotic model pioneered by Physical Intelligence. The..."
date: 2026-12-04T22:07:22+05:30
tags: [Robotics, CompactifAI, EdgeAI, VLA, PhysicalIntelligence]
categories: ["AI", "Machine Learning", "Robotics", "Model Optimization", "Edge Computing"]
image: "https://cdn-uploads.huggingface.co/production/uploads/68aea9113e6515ab6246bc1a/qlHcLMa3T031GlcmUkMbY.png"
author: "Shoubhik Banerjee"
draft: false
---

# CompactifAI shrinks Physical Intelligence's π0.5 model to fit edge hardware

A new compact Vision-Language-Action (VLA) model called Ash has been developed by applying CompactifAI technology to π0.5, a leading open-source robotic model pioneered by Physical Intelligence. The result is a set of variants that are significantly smaller, faster, and more memory-efficient than the original, allowing them to run on off-the-shelf edge computers where the original model runs out of memory.

## 🔍 Overview

The Ash family of models comes in two versions, both approximately 60% smaller than the original π0.5. While the original π0.5 released checkpoint has 3.62 billion parameters, the Ash variants are designed for deployment on hardware with stricter resource constraints. Key performance improvements include:

*   Scoring higher on public benchmarks than the original model.
*   Running in 40-50% less time.
*   Using half the memory of the original.
*   Fitting on an off-the-shelf edge computer.

## ⚙️ Key details

The two variants of Ash serve different purposes:

| Variant | Description | Parameters |
| :--- | :--- | :--- |
| **Ash-Droid** | A generalist model trained on real-robot data from many labs, scenes, and objects. | 1.51B |
| **Ash-Libero** | A specialist model fine-tuned on 40 tasks set on one simulated tabletop. | Not specified in evidence |

In the MolmoSpaces public benchmark from the Allen Institute for AI, which simulates robot arms in houses with objects and camera views the models were not built for, Ash-Droid outperformed the original π0.5. Because Ash-Droid was not trained on MolmoSpaces data, it competes in the second group alongside the original π0.5 DROID.

## 📊 Benchmark Performance

On the MolmoSpaces benchmark (mean of 9 tasks), the results are as follows:

*   **Ash-Droid (1.51B parameters):** 30.8%
*   **Original π0.5 DROID (3.62B parameters):** 20.5%
*   **PI's full-size π0.5 DROID further trained on simulated PolaRiS data:** 29.9%

Ash-Droid scored 10 percentage points above the original π0.5 DROID while using 42% of its size. It achieved a higher score on every one of the nine tasks, with a 95% confidence interval of +9.1 to +11.4 points over the original. Additionally, Ash-Droid matched the performance of the full-size teacher model that was further trained on simulated PolaRiS data, despite being 42% of its size.

![figure](https://cdn-uploads.huggingface.co/production/uploads/668e37fd9c9aa124a3c867e8/fBxGMzdaAc7YKHa2080Kd.png)

![figure](https://cdn-uploads.huggingface.co/production/uploads/668e37fd9c9aa124a3c867e8/JAIaU3LYRpohwwwn8i9MJ.png)

![figure](https://cdn-uploads.huggingface.co/production/uploads/668e37fd9c9aa124a3c867e8/_U5xwsja75NaK7znreP3F.png)

#Robotics #CompactifAI #EdgeAI #VLA #PhysicalIntelligence

---

*Source: [Ash: a leading Physical AI model built for the edge](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model)*
