---
title: "Freefield Rebuilds Higgsfield’s Studio on ComfyUI for Free, Open‑Weight AI Workflows"
slug: "freefield-rebuilds-higgsfields-studio-on-comfyui-for-free-openweight-ai-workflows"
description: "Freefield, an open‑source rebuild of Higgsfield’s creative studio, now runs on ComfyUI and lets users run image, video, VFX, and audio workflows on their own GPU or a rented GPU with no per‑app code."
date: 2026-12-22T06:20:21+05:30
tags: [OpenSource, AIStudio, ComfyUI, GPUCompute]
categories: ["AI", "Machine Learning", "AI Software", "Open Source", "Graphics"]
image: "https://avatars.githubusercontent.com/u/47640766?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Freefield Rebuilds Higgsfield’s Studio on ComfyUI for Free, Open‑Weight AI Workflows

Freefield, an open‑source rebuild of Higgsfield’s creative studio, now runs on ComfyUI and lets users run image, video, VFX, and audio workflows on their own GPU or a rented GPU with no per‑app code.

## 🔍 Overview
- Open‑source Higgsfield on ComfyUI: every app is one folder, every model is open weights.
- Freefield rebuilds Higgsfield's creative apps on top of ComfyUI and the Comfy SDK.
- Each app is a folder in apps/ with an app.json manifest and a ComfyUI workflow in API format.
- The web UI, the runner, the model downloads, the VRAM map and the tests are all derived from those manifests.

## 🧩 How it works
- Every example in the app is a real GPU run made by the lab, with its time and peak VRAM.
- Every GPU run of the lab is available.
- Every app with its model and VRAM.
- How it works: Every model with its size and license, the VRAM per phase, and the commands to run the app.
- The form is drawn from the app's app.json; 'Load this example' fills it with a lab run.
- The Video menu groups 46 apps as in Higgsfield, with open models behind them.

## ⚙️ Key details
- Runs on Modal or your own GPU.
- Run it on RunPod or Vast.ai, on Modal or on your own PC in one line.
- Rent a GPU with Freefield's public template: starts the backend and the studio, prints a link, downloads the models of the default packs (64 apps, 22.9 GB) while the studio shows how it goes.
- The link comes in a few minutes; the models keep downloading inside the studio, and each app works as soon as its files are in.
- When a model asks you to accept its license on Hugging Face, the studio says which one and takes your token in its Models panel, with no restart; the same panel downloads more packs.
- Anyone with the link can use your GPU, so share it only with people you trust.
- Other packs, a volume that outlives the pod, and what to do when something fails are in the guide.
- Sponsors help keep it going; their text is their own.
- Both are referral links; they cost you nothing. RunPod and Vast.ai give Freefield a share of the credits, which pays for the lab's GPU runs.

## 🚀 Availability
- No install and no Modal account.
- Freefield runs open‑weights models on your own GPU and stays free.
- 100% genuine models for text, image and video, one API key.
- Stop overpaying for AI: up to 99% off official API prices.
- Freefield users get CNY 5 free through this link.
- Anyone can add an app from any ComfyUI workflow.

## 💡 Why it matters
- Open‑source, no per‑app code, all models open weights.
- Allows use of GPU resources efficiently, up to 99% savings.
- Provides transparent GPU run metrics (time, peak VRAM).
- Enables sharing of GPU with trusted users via link.

#OpenSource #AIStudio #ComfyUI #GPUCompute

---

*Source: [neuregex/freefield](https://github.com/neuregex/freefield)*
