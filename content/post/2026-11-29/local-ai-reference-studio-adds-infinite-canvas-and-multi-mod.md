---
title: "Local AI Reference Studio Adds Infinite Canvas and Multi-Model Support"
slug: "local-ai-reference-studio-adds-infinite-canvas-and-multi-model-support"
description: "An update to a local AI development tool introduces a spatial canvas interface designed for visual reference and multi-image creation, integrating with various large language and image generation..."
date: 2026-11-29T06:09:26+05:30
tags: [LocalAI, ImageGeneration, ComfyUI, ReferenceLibrary, CreativeTools]
categories: ["AI", "Generative AI", "Creative Software", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/126986640?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Local AI Reference Studio Adds Infinite Canvas and Multi-Model Support

An update to a local AI development tool introduces a spatial canvas interface designed for visual reference and multi-image creation, integrating with various large language and image generation models while maintaining zero-account and zero-subscription access.

## 🧩 How it works
The tool upgrades traditional static boards into an infinite, pannable, and zoomable space canvas that functions as both a visual mood board and a real-time AI multi-image creation station.

- **Infinite navigation**: Supports mouse wheel center zoom (35%–240%), dragging to pan, and a one-click fit-to-view feature. Includes an "Organize" layout tool and a full-screen "Focus" canvas mode.
- **Director notes**: Users can double-click the canvas to add notes regarding lighting, composition, or emotion. Enabling the prompt feature injects these requirements into image generation prompts in real time.
- **Pose and reference system**: Every pose includes a matching line art and depth map from the same action and camera angle. Supports card flipping and on-screen comparison of 2–4 images.
- **Visual inspection tools**:
  - `Z` / Double-click: 2× detail zoom for inspecting fabric, gestures, and perspective.
  - `B`: Cycles through grayscale, three-tone value blocks (Notan), and off; automatically extracts 5 main color hex codes.
  - `U`: Real-time silhouette readability check using pure SVG filters.

## ⚙️ Key details
The application supports a wide range of customization and export options, with all data persistence handled locally within the browser.

- **Style and Export**: Offers 12 style types, 9 shot scales, negative prompt avoidance, and one-click export formats for Midjourney, Stable Diffusion/NovelAI, and structured JSON. Supports "Schemes" that save combinations and allow one-click pose changes while preserving current positions.
- **Local Persistence**: All generated images are stored in the browser's IndexedDB. Preferences, schemes, canvas layouts, and API keys are stored in localStorage. No data leaves the local machine.
- **Practice Timer**: Includes a distraction-free full-screen timed practice mode with options for 30s to 5m durations and 5 to infinite image counts. Features auto-generated review contact sheets.
- **Multilingual Support**: Natively supports Simplified Chinese, English, Japanese, Vietnamese, and Turkish. Interface language is independent of prompt language.

## 📊 Reference Library
The tool includes 12 curated galleries with over 5,700 reference materials, featuring bilingual (Chinese/English) prompts.

| Category | Sub-categories | Count |
| :--- | :--- | :--- |
| Poses | Poses, Depth Poses | 288 × 2 |
| Character | Portraits, Expressions, Hairstyles | 1,499 / 95 / 122 |
| Clothing | Apparel, Animation Clothes, Historical Costume | 1,407 / 1,760 / 57 |
| Environment | Scenes, Lighting, Props, Furniture | 64 / 50 / 32 / 41 |

## ⚙️ Model Integration
The system supports direct connections to local and remote AI services.

- **Cloud Models**: Supports OpenAI (gpt-image-2.5 / 1), Gemini (gemini-nano-banana-2.1 / 3.1), and Doubao Seedream (5.5 / 5.0).
- **Presets**: Includes one-click presets for xAI Grok, FLUX.2, Qwen-Image, Gemini relay, and local gateway.
- **Local Backend**: Can connect directly to local ComfyUI or stable-diffusion.cpp (sd-server) to ensure images do not leave the local machine. Includes API workflow templates for depth map ControlNet and Qwen-Image-Edit.
- **MCP Service**: Includes a read-only stdio MCP service and image selection Skill, allowing agents to autonomously search galleries and assemble prompts with image links.

## 🚀 Availability
The tool requires Node.js 22.12+ and does not use bundlers or databases. It runs locally by accessing `http://127.0.0.1:8787/` after startup. Browsing, favoriting, and copying do not require an account or API key; public directories load automatically on first open with images loaded on demand.

#LocalAI #ImageGeneration #ComfyUI #ReferenceLibrary #CreativeTools

---

*Source: [atuizz/posewear](https://github.com/atuizz/posewear)*
