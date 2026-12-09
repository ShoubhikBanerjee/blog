---
title: "Odyssey-2 Max Achieves 16 FPS on NVIDIA B200 After AWS Optimization"
slug: "odyssey-2-max-achieves-16-fps-on-nvidia-b200-after-aws-optimization"
description: "Odyssey, an AI lab building foundation world models, partnered with AWS Forward Deployed Engineering to optimize its Odyssey-2 Max model for NVIDIA B200 GPUs. This effort bridged the performance gap..."
date: 2026-12-09T18:13:32+05:30
tags: [NVIDIA, AWS, AI, GPUs, Odyssey, Performance]
categories: ["AI", "Artificial Intelligence", "Cloud Computing", "Hardware", "Machine Learning"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/27/ML-21902-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# Odyssey-2 Max Achieves 16 FPS on NVIDIA B200 After AWS Optimization

Odyssey, an AI lab building foundation world models, partnered with AWS Forward Deployed Engineering to optimize its Odyssey-2 Max model for NVIDIA B200 GPUs. This effort bridged the performance gap between the hardware's theoretical capabilities and the lab's real-time service level agreement (SLA) targets.

## 🏁 Background

*   **Odyssey-2 Max**: A higher-fidelity iteration of the Odyssey-2 Pro model, requiring 6x more floating-point operations (FLOPs) per generation step.
*   **Hardware Baseline**: The previous Odyssey-2 Pro model ran efficiently on NVIDIA H100 GPUs. However, Odyssey-2 Max achieved only 6.3 frames per second (FPS) on the same H100 hardware, falling well below the 16 FPS target.
*   **Migration Goal**: Shifting to NVIDIA B200 GPUs (available as Amazon EC2 P6-B200 instances) was intended as a fast path to the 16 FPS target, based on the B200 delivering 2.3x more half-precision dense compute than the H100.

## 📉 Initial Migration Results

A straight lift-and-shift migration to P6-B200 instances yielded only a 1.6x speedup over the H100 baseline.

| Metric | H100 Baseline | P6-B200 Lift-and-Shift | Theoretical B200 Potential |
| :--- | :--- | :--- | :--- |
| **FPS** | 6.3 FPS | 10.0 FPS | ~2.3x Speedup |

This result was well short of the 2.3x increase suggested by the B200 specifications. To address this, Odyssey and AWS framed the engagement as a two-phase project: Phase 1 aimed to close the native-precision efficiency gap, while Phase 2 reserved exploration of quality-performance trade-offs or added complexity if the target SLA remained unmet.

## ⚙️ Optimization Techniques

The team used AWS Deep Learning AMIs (DLAMI) to pre-configure the CUDA toolkit and GPU-optimized frameworks, allowing them to skip environment setup. They profiled the Odyssey-2 Max diffusion model denoiser using PyTorch 2.9.1, Torch Compile, and system-level tools like PyTorch’s profiler.

Key findings and optimizations included:

*   **GPU Idle Time**: Initial profiling showed the GPU was idle for 18% of the time. This occurred because the B200 executes kernels so quickly that there were fewer opportunities to hide kernel-launch overhead behind preceding kernels.
*   **Kernel Fusions**: Analysis revealed that Torch Compile missed several fusion opportunities for operations such as layer normalization.
*   **Profiling Artifacts**: PyTorch Perfetto traces showed small overlaps in same-stream kernel slices, which caused the UI’s data-preprocessing pipeline to drop them and distort analysis. The team suspected these were Kineto or CUPTI timestamp artifacts and wrote a custom script using a sweep-line algorithm to correctly handle overlapping slices.
*   **CUDA Graphs**: To eliminate launch overhead, the team adapted the code to meet CUDA Graphs constraints (static shapes and memory buffer addresses) and enabled the feature via Torch Compile’s “reduce-overhead” mode. This reduced GPU idle time to 0.4%.
*   **Attention Kernels**: While resource-intensive operations like GEMMs and attention were confirmed to dispatch to cuDNN Blackwell (SM100) kernels, the team evaluated recently released alternatives such as FlashAttention-4 (FA4).

## 🚀 Final Outcome

*   **Phase 1 Result**: Optimizations improved performance from 10.0 FPS to 13.3 FPS, representing a 2.1x improvement over the H100 baseline and approaching the theoretical 2.3x increase.
*   **Phase 2 Result**: Odyssey’s team implemented optimized MXFP8 kernels to bridge the remaining FPS gap, achieving the 16 FPS target with minimal quality impact.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/27/ML-21902-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/27/ML-21902-2.jpg)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/27/ML-21902-3.jpg)

#NVIDIA #AWS #AI #GPUs #Odyssey #Performance

---

*Source: [Odyssey’s path to real-time world model inference on Amazon EC2 P6-B200 | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/odysseys-path-to-real-time-world-model-inference-on-amazon-ec2-p6-b200/)*
