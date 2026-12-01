---
title: "LingBot-Map 2.0 Releases Feed-Forward 3D Streaming Foundation Model"
slug: "lingbot-map-2-0-releases-feed-forward-3d-streaming-foundation-model"
description: "LingBot-Map 2.0, a geometric streaming base model, is now available. This feed-forward 3D foundation model is designed for streaming 3D reconstruction, offering a unified approach to coordinate..."
date: 2026-12-01T18:07:19+05:30
tags: [LingBotMap, 3DReconstruction, StreamingInference, FlashInfer, ComputerVision]
categories: ["AI", "Computer Vision", "3D Reconstruction", "Machine Learning", "Deep Learning"]
image: "https://avatars.githubusercontent.com/u/212647524?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# LingBot-Map 2.0 Releases Feed-Forward 3D Streaming Foundation Model

LingBot-Map 2.0, a geometric streaming base model, is now available. This feed-forward 3D foundation model is designed for streaming 3D reconstruction, offering a unified approach to coordinate grounding, dense geometric cues, and long-range drift correction.

## 🧩 How it works
The model operates through a single streaming framework that integrates anchor context, pose-reference window, and trajectory memory. Key architectural features include:
- **Feed-forward architecture**: Utilizes paged KV cache attention.
- **Stable inference**: Achieves ~20 FPS on 518×378 resolution over long sequences exceeding 10,000 frames.
- **Performance**: Demonstrates superior performance on diverse benchmarks compared to existing streaming and iterative optimization-based approaches.

## ⚙️ Key details
Recent updates and technical specifications include:
- **Backend Support**: FlashInfer provides paged KV cache attention for efficient streaming inference. It is a pure-Python package that JIT-compiles CUDA kernels on first use, allowing a single wheel to work across CUDA/PyTorch versions.
- **Bug Fixes**: Fixed an SDPA KV cache bug, resulting in better performance on long sequences. Also fixed a FlashInfer KV cache bug where `--keyframe_interval > 1` silently cached non-keyframes, which improves pose and reconstruction quality when running with more than 320 frames.
- **Recommendation**: The FlashInfer backend is still recommended for the best performance.

## 📊 Evaluation and Benchmarks
- **KITTI and Oxford Spires**: Evaluation scripts for these datasets have been released. Users should run `preprocess/oxford.py` to prepare Oxford Spires data before evaluation.
- **Long-Video Example**: A rendered example of a ~25,000-frame (13-minute) indoor walkthrough is available, created using the offline pipeline.

## 🚀 Availability
To set up the environment, users are advised to create a conda environment with Python 3.10 and install PyTorch 2.8.0 with CUDA 12.8 support, as NVIDIA Kaolin (required for batch rendering) has prebuilt wheels for this specific version. The installation process involves:

```bash
conda create -n lingbot-map python=3.10 -y
pip install torch==2.8.0 torchvision==0.23.0 --index-url https://download.pytorch.org/whl/cu128
pip install --index-url https://pypi.org/simple flashinfer-python
pip install -e .
```

Users can verify performance on their hardware by pulling the latest main branch and running `python demo.py --compile` or `python gct_profile.py --backend flashinfer --dtype bf16 --compile`.

#LingBot-Map #3DReconstruction #StreamingInference #FlashInfer #ComputerVision

---

*Source: [Robbyant/lingbot-map](https://github.com/Robbyant/lingbot-map)*
