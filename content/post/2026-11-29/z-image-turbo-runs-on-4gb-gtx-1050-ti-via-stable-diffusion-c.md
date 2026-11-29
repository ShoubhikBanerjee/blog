---
title: "Z-Image-Turbo runs on 4GB GTX 1050 Ti via stable-diffusion.cpp"
slug: "z-image-turbo-runs-on-4gb-gtx-1050-ti-via-stable-diffusion-cpp"
description: "An unofficial community project demonstrates that the Z-Image-Turbo text-to-image model can run on a 4 GB NVIDIA GeForce GTX 1050 Ti laptop card using the `stable-diffusion.cpp` engine on Windows...."
date: 2026-11-29T22:08:58+05:30
tags: [ZImageTurbo, stableDiffusionCpp, LocalAI, GTX1050Ti, Quantization]
categories: ["AI", "Computer Vision", "Open Source", "Hardware Optimization", "Generative AI"]
image: "https://avatars.githubusercontent.com/u/128489693?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Z-Image-Turbo runs on 4GB GTX 1050 Ti via stable-diffusion.cpp

An unofficial community project demonstrates that the Z-Image-Turbo text-to-image model can run on a 4 GB NVIDIA GeForce GTX 1050 Ti laptop card using the `stable-diffusion.cpp` engine on Windows. This release improves performance over the previous v0.1.0 version, reducing generation time and memory usage while maintaining deterministic outputs.

## 🔍 Overview

The project runs the Z-Image-Turbo (Q8_0 GGUF) model at 768x1344 resolution on Pascal architecture hardware (sm_61) with only 4 GB of VRAM. It is an unofficial effort not affiliated with Tongyi-MAI, leejet, or NVIDIA. The release publishes engine patches, build recipes, and measurements, ensuring that downloads are pinned with SHA256 hashes and that an AI coding agent can handle installation steps.

## 📊 Performance Improvements

The update reduces the time required to generate one image and significantly improves the VAE decode stage compared to v0.1.0. The following metrics were measured on a 16 GB RAM laptop where the process uses approximately 11 GB of RAM:

| Metric | v0.1.0 | v0.3.0 |
| :--- | :--- | :--- |
| Time for one picture | 261.6 s | 188–193 s |
| VAE decode time | 29.8–36.3 s | 12.5–21.7 s |
| Peak GPU memory | 2949–2957 MiB | 3057–3059 MiB |
| Process memory, peak | 10.5–10.9 GB | 10,489–11,203 MiB |
| PSNR (higher is better) | 38–43 dB | 71–73 dB |

## 🛠️ Requirements & Setup

The specific hardware and software configuration tested includes:
*   **GPU:** NVIDIA GeForce GTX 1050 Ti (4 GB, Compute Capability 6.1)
*   **RAM:** 16 GB (measured; less is not tested)
*   **OS:** Windows 10/11
*   **Driver:** Supports CUDA 12.8 (Driver 581.29 measured)
*   **Disk:** ~14 GB free (downloads are ~12.2 GB)
*   **Tools:** Python 3.10+, git

During installation, a "Preflight" block prints your GPU, RAM, and free disk status. Only the GTX 1050 Ti 4 GB card was measured; other cards were not tested. If your hardware differs or a step fails, the open repository allows users to adapt the patches and build recipe for their own card.

## ⚠️ Limitations & Caveats

*   **Determinism:** The same seed yields the same pixels; however, v0.2.0 pictures are not byte-identical to v0.1.0 for the same prompt and seed due to an intentional change in the VAE path.
*   **Output Quality:** Images are AI-generated and not real photographs; landmarks and details may be inaccurate.
*   **Scope:** The measurements and engine patches are published, but the download size (~12.2 GB) and time (~29 minutes) can vary based on connection speed.

#ZImageTurbo #stableDiffusionCpp #LocalAI #GTX1050Ti #Quantization

---

*Source: [alexturkey/z-image-turbo-pascal-4gb](https://github.com/alexturkey/z-image-turbo-pascal-4gb)*
