---
title: "Prebuilt DeepSpeed Windows x64 Wheels Released for Python and CUDA"
slug: "prebuilt-deepspeed-windows-x64-wheels-released-for-python-and-cuda"
description: "Microsoft DeepSpeed has limited official Windows support, and compiling custom CUDA ops locally with MSVC and nvcc frequently breaks. To address this, prebuilt unofficial DeepSpeed .whl packages for..."
date: 2027-01-01T22:07:17+05:30
tags: [DeepSpeed, Windows, Python, CUDA, PyTorch]
categories: ["AI", "Machine Learning", "Deep Learning", "Software Development"]
image: "https://avatars.githubusercontent.com/u/22278673?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Prebuilt DeepSpeed Windows x64 Wheels Released for Python and CUDA

Microsoft DeepSpeed has limited official Windows support, and compiling custom CUDA ops locally with MSVC and nvcc frequently breaks. To address this, prebuilt unofficial DeepSpeed .whl packages for Windows are now available, allowing installation via a single pip command with no local CUDA compilation required.

## ⚙️ Key details

- Prebuilt DeepSpeed Windows x64 wheels support Python 3.10 to 3.12, CUDA 11.8, 12.1, and 12.8, and RTX 20, 30, 40, and 50 series GPUs.
- New builds: Prebuilt DeepSpeed `0.20.4` wheels for Windows x64, Python 3.11 / 3.12, and CUDA 12.8 are available under release `0.20.4-cu128`, compiled with 17 native C++/CUDA ops for `sm_75;80;86;89;90;120+PTX` (RTX 20/30/40/50 series).
- Legacy wheels (`0.11.2`, `0.12.6`, `0.13.1` for Python 3.10 / 3.11 and CUDA 11.8 / 12.1) remain available as-is.
- The `0.12.4-cpu` pre-release is marked broken and should not be used.

## 🚀 Availability

- Recommendation: Use `0.20.4 (cu128)` for modern PyTorch + CUDA 12.8 setups (Python 3.11 / 3.12).
- For legacy CUDA 11.8 / 12.1 environments, `0.11.2` is the most feature-complete build.
- No manual download is needed; release URLs can be passed straight to `pip install`.
- Ensure installed PyTorch matches the CUDA version (`cu118`, `cu121`, or `cu128`).
- When installing with `uv pip install`, because DeepSpeed embeds its git hash in wheel `METADATA`, pass `UV_SKIP_WHEEL_FILENAME_CHECK=1` (for example, `$env:UV_SKIP_WHEEL_FILENAME_CHECK=1; uv pip install <url>` in PowerShell). Standard `pip install` works without extra flags.

#DeepSpeed #Windows #Python #CUDA #PyTorch

---

*Source: [daswer123/deepspeed-windows-wheels](https://github.com/daswer123/deepspeed-windows-wheels)*
