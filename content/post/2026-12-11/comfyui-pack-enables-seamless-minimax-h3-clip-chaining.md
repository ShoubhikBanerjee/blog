---
title: "ComfyUI Pack Enables Seamless MiniMax H3 Clip Chaining"
slug: "comfyui-pack-enables-seamless-minimax-h3-clip-chaining"
description: "A new ComfyUI custom node pack, version 0.3.1, enables seamless chaining of MiniMax H3 clips, keeping motion and audio continuous across cuts without modifying disk data."
date: 2026-12-11T22:18:39+05:30
tags: [ComfyUI, MiniMax, H3, VideoGeneration, AI]
categories: ["AI", "Machine Learning", "Computer Vision", "Artificial Intelligence", "Video Processing"]
image: "https://avatars.githubusercontent.com/u/262659861?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# ComfyUI Pack Enables Seamless MiniMax H3 Clip Chaining

A new ComfyUI custom node pack, version 0.3.1, enables seamless chaining of MiniMax H3 clips, keeping motion and audio continuous across cuts without modifying disk data.

## 🔍 Overview
- The pack allows MiniMax H3 clips to chain so motion and sound keep going across the cut.
- Nothing on disk is edited and nothing in ComfyUI is modified.
- Nodes verify their arithmetic against the live ComfyUI code before rendering.
- Requires ComfyUI 0.34.0 or newer; the pack runs on that and on all older versions.

## 🧩 How It Works
- The pack slices the previous clip's tail straight out of its latent, so the carried frames stay identical.
- To continue a soundtrack, the carried window must end at the join and reach backwards into the sound that already played.
- The main sampler takes its conditioning from **Motion Context**.
- **Save Latent**’s conditioning input uses plain conditioning.
- The carried frames are returned at the start of the new clip and must be removed before concatenating picture and sound.
- The model redraws carried frames along with the rest of the clip; the carried sound rides alongside as its own keyframe.

## ⚙️ Key Details
- **Pinned hold**: pins frames as keyframes; the model redraws them about 5 % brighter, creating a flash at the join. **Trim**’s `level_first_frame` (on by default) brings that frame’s brightness back to match the following frame.
- **Masked hold**: writes frames straight into the new clip’s latent and locks them with a noise mask of 0. It requires two inputs wired: `context_latent` from **Load Latent**.
- **Add Guide for MiniMax H3**: allows anchoring a still or a short clip at any frame of an H3 generation.
- Nodes refuse to run if an update breaks an assumption, indicating what moved.
- The pack replaces the separate **ComfyUI‑H3‑Disk‑Upscale** pack.
- Wire `trim_frames` into the **Trim** node.
- Every other sampler uses plain conditioning from **Reference to Video** or **Image to Video** nodes, followed by a low‑res refine pass after the main sampler and **Chain Upscale**.

## 🚀 Availability
- Drop the folder into `ComfyUI/custom_nodes/` and restart.
- If the separate ComfyUI‑H3‑Disk‑Upscale pack was installed, remove it first.
- On ComfyUI 0.33.4 or older, the node will point to version 0.3.1.


#ComfyUI #MiniMax #H3 #VideoGeneration #AI

---

*Source: [NikoDemon80/ComfyUI-H3-Motion-Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context)*
