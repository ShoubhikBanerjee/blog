---
title: "CEPlace introduces a nonsmooth global placement framework for EDA"
slug: "ceplace-introduces-a-nonsmooth-global-placement-framework-for-eda"
description: "A new framework called CEPlace has been proposed to address limitations in mainstream global placement (GP) methods. While conventional approaches optimize smooth surrogates for wirelength and..."
date: 2026-12-10T18:17:30+05:30
tags: [CEPlace, GlobalPlacement, EDA, WirelengthOptimization, VLSI]
categories: ["AI", "Computer-Aided Design", "Algorithm Optimization", "Integrated Circuits", "Machine Learning"]
author: "Shoubhik Banerjee"
draft: false
---

# CEPlace introduces a nonsmooth global placement framework for EDA

A new framework called CEPlace has been proposed to address limitations in mainstream global placement (GP) methods. While conventional approaches optimize smooth surrogates for wirelength and density, actual placement quality is evaluated using nonsmooth metrics: exact half-perimeter wirelength (HPWL) and linear total grid overflow. CEPlace is designed to optimize these metrics directly, overcoming three specific difficulties: local updates rarely correcting large-scale misplacement, sparse update directions from HPWL subgradients and zero overflow derivatives in connected overloaded regions, and the suppression of wirelength-driven rearrangement by overflow penalties during joint optimization.

## 🧩 How it works
CEPlace operates as a nonsmooth GP framework that alternates between two main steps to supply missing update directions and shield wirelength-driven rearrangement from the overflow penalty:

- **Learned Initialization**: A learned macro-aware model predicts cluster positions to construct the starting placement and correct large-scale misplacement.
- **Collapse Step**: This step removes the density term and rearranges cells along the HPWL subgradient within shrinking anchor boxes.
- **Expand Step**: This step jointly optimizes wirelength and overflow. It moves groups of cells using two-level cluster shifts and spreads cells inside overloaded regions using minimum-cost flow displacements.
- **Final Refinement**: The process concludes by optimizing on the evaluation grid.

## ⚙️ Key details
Performance was evaluated on 24 designs from the ISPD2005, ISPD2011, and DAC2012 benchmarks. CEPlace used a single parameter set with an overflow bound of 0.1. Relative to DREAMPlace 4.1, the method achieved the following average HPWL reductions at the end of GP:

| Benchmark Suite | Average HPWL Reduction |
| :--- | :--- |
| ISPD2005 | 1.53% |
| ISPD2011 | 2.10% |
| DAC2012 | 2.53% |

CEPlace achieved the lowest HPWL among five evaluated methods on 15 of the tested designs. For the four designs containing more than $10^6$ movable cells, the average HPWL reduction was 3.75%.

#CEPlace #GlobalPlacement #EDA #WirelengthOptimization #VLSI

---

*Source: [CEPlace: Nonsmooth Global Placement via Collapse-Expand Alternation](https://arxiv.org/abs/2612.14236v1)*
