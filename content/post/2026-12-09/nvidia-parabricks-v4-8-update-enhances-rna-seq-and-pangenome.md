---
title: "NVIDIA Parabricks v4.8 Update Enhances RNA-Seq and Pangenome Alignment Capabilities"
slug: "nvidia-parabricks-v4-8-update-enhances-rna-seq-and-pangenome-alignment-capabilities"
description: "NVIDIA has released Parabricks v4.8, introducing performance improvements for genomic analysis tools, including updates to minimap2 and Giraffe, alongside the integration of the DeepSAP model for..."
date: 2026-12-09T12:07:43+05:30
tags: [Genomics, NVIDIA, Parabricks, Bioinformatics, AI]
categories: ["AI", "Artificial Intelligence", "Life Sciences", "Data Science"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/image2-13.webp"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Parabricks v4.8 Update Enhances RNA-Seq and Pangenome Alignment Capabilities

NVIDIA has released Parabricks v4.8, introducing performance improvements for genomic analysis tools, including updates to minimap2 and Giraffe, alongside the integration of the DeepSAP model for splice-junction detection.

## 🔍 Overview
Precision medicine relies on identifying genetic signatures across the central dogma. While traditional pipelines often rely on a single linear reference genome, which can miss variants in underrepresented populations, new updates to NVIDIA Parabricks v4.8 facilitate better RNA and DNA alignment to address these limitations.

## ⚙️ Key details
| Tool | Primary Function | Key Enhancement in v4.8 |
| :--- | :--- | :--- |
| minimap2 | Long-read RNA alignment | 1.5x speedup; GPU-accelerated seeding |
| DeepSAP | Splice-junction detection | Improved indel identification and splicing resolution |
| Giraffe | Pangenome alignment | CRAM support; faster paired/single-end alignment |

## 🧩 How it works
- **minimap2**: Now runs seeding on the GPU alongside chaining to reduce CPU load. Performance on 4 RTX PRO 6000 GPUs improved from 15.6 minutes to 10.17 minutes.
- **DeepSAP**: An open-source model co-developed by NVIDIA and Genentech. It achieved an F1 score of 0.971 for splice-junction detection on the Baruzzo simulated human benchmark.
- **Giraffe**: Maps reads against thousands of genomes. The v4.8 update adds CRAM input and output, and improved runtime performance on 4 RTX PRO 6000s (27.92 minutes for paired-end; 7.98 minutes for single-end).

## 🚀 Availability
- Parabricks v4.8 is available for genomic workflows.
- DeepSAP is currently available as a standalone container on NVIDIA NGC, separate from the Parabricks v4.8 suite.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2024/06/parabricks-genomic-featured-660x370.png)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2024/10/dna-660x370.png)

#Genomics #NVIDIA #Parabricks #Bioinformatics #AI

---

*Source: [Reduce Reference Bias and Improve Splice Junction Detection with NVIDIA Parabricks and DeepSAP | NVIDIA Technical Blog](https://developer.nvidia.com/blog/reduce-reference-bias-and-improve-splice-junction-detection-with-nvidia-parabricks-and-deepsap/)*
