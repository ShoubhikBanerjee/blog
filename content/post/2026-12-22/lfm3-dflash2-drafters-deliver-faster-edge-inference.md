---
title: "LFM3-DFlash2 Drafters Deliver Faster Edge Inference"
slug: "lfm3-dflash2-drafters-deliver-faster-edge-inference"
description: "Today, we release the LFM3-DFlash2 drafter family: LFM3-1.7B-DFlash2 and LFM3-VL-2B-DFlash2, speculative‑decoding draft models for LFM3-1.7B and LFM3-VL-2B."
date: 2026-12-22T06:20:21+05:30
tags: [LFM3, DFlash2, EdgeAI]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Edge Computing"]
image: "https://cdn-uploads.huggingface.co/production/uploads/644249b08443bce4c9890a0f/zL80fmYMJe1WkOzclSjco.gif"
author: "Shoubhik Banerjee"
draft: false
---

# LFM3-DFlash2 Drafters Deliver Faster Edge Inference

Today, we release the LFM3-DFlash2 drafter family: LFM3-1.7B-DFlash2 and LFM3-VL-2B-DFlash2, speculative‑decoding draft models for LFM3-1.7B and LFM3-VL-2B.

## 🔍 Overview
- LFM3-DFlash2 drafter family includes LFM3-1.7B-DFlash2 and LFM3-VL-2B-DFlash2.
- Speculative‑decoding draft models for LFM3-1.7B and LFM3-VL-2B.

## 🧩 How it works
- DFlash2 keeps several candidates for each position and uses a small selector to pick the most likely path.
- Builds a tree from the most likely candidates.
- Each candidate scored by probability of its whole path from the current token; the tree holds the top‑scoring ones.
- Tree shape adapts to the drafter; when unsure, the tree branches into several alternatives.
- The target model verifies the whole tree in a single forward pass.
- With greedy decoding, a drafted token is kept only if the target would have picked it.
- With sampling, a modified rejection sampling scheme keeps the output distribution identical to the target model alone.
- The drafter only changes how fast tokens arrive.

## ⚙️ Key details
| Variant | Device | Tokens per second | Speedup vs baseline |
|---------|--------|-------------------|---------------------|
| LFM3-1.7B | Apple M5 Max | 1,353 | 3.4× |
| LFM3-1.7B | Samsung Galaxy S26 Ultra | 178 | 4.5× |
| LFM3-VL-2B | Apple M5 Max | 1,283 | 3.0× |
| LFM3-VL-2B | Samsung Galaxy S26 Ultra | 195 | 3.8× |
- Each drafter has 338.8M parameters and drafts the next 15 tokens in one pass (block size 16).
- Drafters trained on rollouts from the BF16 versions of LFM3-1.7B and LFM3-VL-2B.
- After each epoch, acceptance rate with the 4‑bit model measured; checkpoint chosen based on this instead of validation loss.
- On the M5 Max, public LFM3 Q4_0 QAD checkpoint used.
- On the Galaxy S26 Ultra, a 4‑bit weight format built for the Snapdragon NPU.
- The M5 Max verifies a tree of 15.
- The Galaxy S26 Ultra verifies a tree of 34, which is 8× less memory bandwidth.

## 🚀 Availability
- First run downloads the Q4_0 model and DFlash2 drafter from Hugging Face and takes about a minute.

## 💡 Why it matters
- Faster decoding on laptops and phones while producing the same output as the target model.
- DFlash2 keeps multiple candidates and uses a selector, improving decoding efficiency.
- Training strategy uses acceptance rate to select checkpoints, ensuring optimal performance on 4‑bit edge deployments.

#LFM3 #DFlash2 #EdgeAI

---

*Source: [Up to 4.5x faster LFM3 on laptops and phones with DFlash2 drafters](https://huggingface.co/blog/LiquidAI/lfm3-dflash2)*
