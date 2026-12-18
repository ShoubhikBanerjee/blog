---
title: "CUDA Core Compute Libraries Adds FP64 Emulation and Analysis Tools"
slug: "cuda-core-compute-libraries-adds-fp64-emulation-and-analysis-tools"
description: "CUDA Core Compute Libraries (CCCL) now provides float-float, double-double, and integer-based FP64 emulation, plus analysis tools to help you assess how much precision your code needs. All of these..."
date: 2026-12-18T18:32:31+05:30
tags: [CUDA, CCCL, NVIDIA, GPUComputing, FloatingPoint]
categories: ["AI", "Software Development", "Hardware Acceleration", "Programming"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/cccl-floating-point-featured-660x370.png"
author: "Shoubhik Banerjee"
draft: false
---

# CUDA Core Compute Libraries Adds FP64 Emulation and Analysis Tools

CUDA Core Compute Libraries (CCCL) now provides float-float, double-double, and integer-based FP64 emulation, plus analysis tools to help you assess how much precision your code needs. All of these capabilities are header-only, work in host and device code, and live directly in the cuda:: namespace.

![CCCL Floating Point](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/cccl-floating-point-featured.webp)

## 🧩 How it works
- Float-float handles that case by representing a number as the sum of two FP32 values.
- It gives you about 14 decimal digits while using FP32 arithmetic.
- It moves arithmetic to integer units, which can help when native FP64 units are busy.
- It uses two FP64 values to provide about 31 decimal digits.

## ⚙️ Key details
| Representation | Bits / Digits | Range | Default Accuracy | Additional Details |
| --- | --- | --- | --- | --- |
| FP32 | 24 bits / 7 decimal digits | up to 3.4e38 | - | IEEE 754 behavior |
| float-float | 46 bits / about 14 digits | FP32 range | Mid | Limited special-value handling |
| FP64 | 53 bits / 15–16 digits | up to 1.8e308 | - | IEEE 754 behavior |
| Packed FP64 emulation | 53 bits | Full FP64 range | High | Preserves IEEE 754 behavior at high, relaxed at mid and low |
| double-double | 104 bits / about 31 digits | FP64 range | Mid | Limited special-value handling |

## 🚀 Availability
- They’re available on CCCL’s GitHub main branch.
- Enable these tools project-wide with -DCCCL_ENABLE_FPTOOL.
- Use <cuda/fpmp> for float-float and double-double, <cuda/fpemu> for FP64 emulation, and <cuda/fptool> for analysis.
- No separate library build or linking step is required for these header-only types.

## 💡 Why it matters
- On RTX PRO 6000 Blackwell, float-float can deliver roughly 2x–5x speedups in suitable FP64-heavy workloads.
- For example, cuEST reported a 4.5x end-to-end speedup for VV10 energy calculations.
- In a Black-Scholes benchmark on the same GPU, emulated arithmetic improved performance by 26% over native FP64 while math functions stayed in native double.
- When FP64’s range is enough, double-double can cost less than software FP128, depending on the GPU.
- cuda::fp_custom lets you vary significand precision and exponent range independently, then compare results against your application’s error tolerance.
- cuda::fpmp2_stat observes float-float or double-double arithmetic, preserving the chosen type’s results while recording operation counts, value ranges, and numerical events.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/cccl-floating-point-featured.webp)

#CUDA #CCCL #NVIDIA #GPUComputing #FloatingPoint

---

*Source: [Flexible Floating Point Precision and Analysis in CCCL | NVIDIA Technical Blog](https://developer.nvidia.com/blog/flexible-floating-point-precision-and-analysis-in-cccl/)*
