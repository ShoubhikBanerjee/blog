---
title: "Krita Stable Diffusion Plugin Deprecated in Favor of AIRunner Workstation"
slug: "krita-stable-diffusion-plugin-deprecated-in-favor-of-airunner-workstation"
description: "The original Krita Stable Diffusion plugin has been superseded by **AIRunner** (a local AI art, voice, and LLM workstation) and **AIRunner Art** (a web and art platform). The original plugin is no..."
date: 2026-12-07T18:07:17+05:30
tags: [Krita, StableDiffusion, AIRunner, OpenSource]
categories: ["AI", "Artificial Intelligence", "Computer Vision", "Software Development"]
image: "https://avatars.githubusercontent.com/u/25737761?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Krita Stable Diffusion Plugin Deprecated in Favor of AIRunner Workstation

The original Krita Stable Diffusion plugin has been superseded by **AIRunner** (a local AI art, voice, and LLM workstation) and **AIRunner Art** (a web and art platform). The original plugin is no longer supported, and users are instructed to download A.I. Runner, a free and actively maintained Stable Diffusion interface.

## 🔍 Overview

The legacy plugin allows users to run Stable Diffusion locally inside Krita without installing Python or other dependencies. It uses a queued request system and supports non-blocking image generation, enabling users to continue working in Krita while images generate. Images transfer directly from the server into Krita without being written to disc first.

## 🧩 Capabilities and model support

The plugin includes an NSFW toggle and does not add watermarking to generated images. It supports Stable Diffusion model versions v1-5 and 2-1, alongside any diffusers or ckpt models.

| Generation Mode | Description |
| --- | --- |
| Txt2Img | Create images from text prompts |
| Img2img | Create images from existing images and text prompts |
| Inpainting | Replace masked areas of images using prompts |

## ⚙️ Setup and system requirements

The plugin currently runs on Ubuntu, with a Windows version coming soon. While a bundled standalone version is planned, the current setup requires downloading and running the server separately.

Setup steps for the legacy plugin:
- Download version 1.0.0 of the plugin zip file and install it using Krita's Python Plugins Manager.
- Download the model downloader script and run `./download_models.sh`, which places models in a `stablediffusion` directory in the Linux home folder.
- Unzip and untar the xz file to obtain the `runai` folder.
- Launch the server by executing `cd runai && ./runai`.

Continued development has shifted to the AIRunner desktop engine codebase on GitHub and the AIRunner Art web platform.

#Krita #StableDiffusion #AIRunner #OpenSource

---

*Source: [w4ffl35/krita_stable_diffusion](https://github.com/w4ffl35/krita_stable_diffusion)*
