---
title: "DPSDA Python Library Adds CPU-Only Tabular DP Data Generation"
slug: "dpsda-python-library-adds-cpu-only-tabular-dp-data-generation"
description: "As of July 1, 2026, the DPSDA Python library has released tabular data generation support based on the Tab-PE paper, extending its Private Evolution (PE) framework to a fourth data type without..."
date: 2026-12-15T22:12:05+05:30
tags: [differentialprivacy, syntheticdata, DP, AIprivacy, foundationmodels]
categories: ["AI", "Differential Privacy", "Synthetic Data", "AI Security", "Machine Learning"]
image: "https://avatars.githubusercontent.com/u/6154722?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# DPSDA Python Library Adds CPU-Only Tabular DP Data Generation

As of July 1, 2026, the DPSDA Python library has released tabular data generation support based on the Tab-PE paper, extending its Private Evolution (PE) framework to a fourth data type without requiring any ML model training.

## 🔍 Overview

DPSDA is a Python library for generating differentially private (DP) synthetic data without the need of any ML model training. It is built on the Private Evolution (PE) framework, which relies on blackbox inference APIs of foundation models (such as Stable Diffusion or GPT models) or simple data generation tools like simulators and random number generators. The library now covers four data modalities: images, text, simulator-based generation, and tabular data.

## 🧩 How It Works

- The PE framework uses only blackbox inference APIs of foundation models or simple data generation tools (simulators, random number generators).
- The tabular data generation feature runs entirely on CPUs and requires no GPU, model training, or model inference.
- A dedicated repository ([github.com/fjxmlzn/private-evolution-papers](https://github.com/fjxmlzn/private-evolution-papers)) maintains the full list of PE-related papers and code repositories.

## ⚙️ Key Details

The library is built on a series of published papers:

| Data Type | Paper | Venue |
|-----------|-------|-------|
| Images | Differentially Private Synthetic Data via Foundation Model APIs 1: Images | ICLR 2024 |
| Text | Differentially Private Synthetic Data via Foundation Model APIs 2: Text | ICML 2024 Spotlight |
| Simulators | Differentially Private Synthetic Data via APIs 3: Using Simulators Instead of Foundation Models | arXiv |
| Tabular | Differentially Private Synthetic Data via APIs 4: Tabular Data | ICML 2026 |

Notable authors across these papers include Zinan Lin, Sivakanth Gopi, Sergey Yekhanin, Arturs Backurs, Chulin Xie, Bo Li, and others affiliated with Microsoft Research, MIT, and Emory University.

### Release Timeline

- **May 26, 2023** – Cat Cookie and Cat Doudou datasets (512×512) released on Kaggle.
- **November 21, 2024** – Refactored codebase for image generation with foundation model APIs released; earlier code moved to a deprecated branch.
- **January 8, 2025** – Text generation with foundation model APIs (Aug-PE) integrated into the library.
- **February 11, 2025** – Image generation with simulator APIs (Sim-PE) released.
- **July 1, 2026** – Tabular data generation (Tab-PE) released.

## 🚀 Availability

- Documentation, installation instructions, usage guides, and examples are available at [microsoft.github.io/DPSDA](https://microsoft.github.io/DPSDA/).
- Tabular examples are in the repository's `example/tabular/` directory.
- Original Aug-PE code for reproducing paper results lives at [github.com/AI-secure/aug-pe](https://github.com/AI-secure/aug-pe).
- The refactored image-generation codebase is the active main branch; prior versions are on the deprecated branch and are no longer maintained.

## 💡 Why It Matters

PE has been adopted by some of the largest IT companies, including Microsoft (as noted in a Microsoft Research blog post on private synthetic data for generative AI) and Apple (as noted in an Apple Machine Learning research post on differential privacy for aggregate trends). The ability to generate DP synthetic data without GPU hardware or model training lowers the barrier for privacy-preserving data workflows across image, text, simulator, and tabular domains.

#differentialprivacy #syntheticdata #DP #AIprivacy #foundationmodels

---

*Source: [microsoft/DPSDA](https://github.com/microsoft/DPSDA)*
