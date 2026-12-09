---
title: "NVIDIA and partners introduce STRATA for global storm-resolving atmospheric modeling"
slug: "nvidia-and-partners-introduce-strata-for-global-storm-resolving-atmospheric-modeling"
description: "NVIDIA Research, in collaboration with scientists from Lawrence Berkeley, Pacific Northwest, and Lawrence Livermore National Laboratories, has developed the Storm-resolving Tile-based autoRegressive..."
date: 2026-12-09T18:13:32+05:30
tags: [AI, ClimateModeling, NVIDIA, AtmosphericScience, HighPerformanceComputing]
categories: ["AI", "Artificial Intelligence", "Scientific Computing", "Climate Science"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/side-by-side-globe-weather-data-660x370.png"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA and partners introduce STRATA for global storm-resolving atmospheric modeling

NVIDIA Research, in collaboration with scientists from Lawrence Berkeley, Pacific Northwest, and Lawrence Livermore National Laboratories, has developed the Storm-resolving Tile-based autoRegressive Atmosphere Transformer Architecture (STRATA). This AI emulator is designed to simulate global storm-resolving atmospheric dynamics.

## 🔍 Overview
Most current global climate models operate at a resolution of 25–100 km. STRATA improves upon this by emulating the global atmosphere on a 4.9 km grid consisting of approximately 25 million columns, utilizing 10-minute time steps. It is designed to perform stable 24-hour global rollouts.

## ⚙️ Key Details
While the production version of STRATA requires more FLOPs than traditional physics-based approaches, it significantly reduces memory traffic.

| Attribute | Performance Metric |
| :--- | :--- |
| Energy Efficiency | Over 50x better than SCREAM |
| Throughput | 741 simulated days per wall-clock day (on 512 H100 GPUs) |
| Efficiency Rate | Approximately 48 simulated days per megawatt-hour |
| Strong-scaling Efficiency | 98.4% when scaling from 8 to 512 GPUs |

## 💡 Why it matters
The architecture leverages large matrix multiplications to minimize memory traffic, which is a departure from physics-based approaches that typically exhibit low arithmetic intensity.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/side-by-side-globe-weather-data-1024x576-png.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/strata-forecast-scream-ground-truth.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/hurricane-iota-strata-forecast.gif)

#AI #ClimateModeling #NVIDIA #AtmosphericScience #HighPerformanceComputing

---

*Source: [Run Global Kilometer-Scale Weather Simulations with 50x More Energy Efficiency | NVIDIA Technical Blog](https://developer.nvidia.com/blog/run-global-kilometer-scale-weather-simulations-with-50x-more-energy-efficiency/)*
