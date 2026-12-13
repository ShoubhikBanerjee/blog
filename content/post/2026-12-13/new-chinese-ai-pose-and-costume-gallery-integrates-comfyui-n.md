---
title: "New Chinese AI Pose and Costume Gallery Integrates ComfyUI Nodes"
slug: "new-chinese-ai-pose-and-costume-gallery-integrates-comfyui-nodes"
description: "A new open-source project, `ai-pose-gallery-zh`, has been released, consolidating pose, costume, and portrait reference libraries into a unified Chinese-language platform. The release (v2.0) features..."
date: 2026-12-13T22:07:43+05:30
tags: [ComfyUI, AIArt, React, OpenSource, ImageGeneration]
categories: ["AI", "Generative AI", "Software Development", "Creative Tools", "Open Source"]
image: "https://avatars.githubusercontent.com/u/9844218?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New Chinese AI Pose and Costume Gallery Integrates ComfyUI Nodes

A new open-source project, `ai-pose-gallery-zh`, has been released, consolidating pose, costume, and portrait reference libraries into a unified Chinese-language platform. The release (v2.0) features a three-site merger, full localization into Chinese, an AI character synthesis workbench, and a native ComfyUI plugin upgrade. The collection provides 6,162 fully Chinese reference data entries and 12,022 local high-resolution images, intended for personal learning, human movement research, and legitimate artistic creation.

## 🔍 Overview
The project aggregates three distinct libraries into a single responsive multi-page application built with React 19, Tailwind CSS 4, TypeScript 7, shadcn/ui, and TanStack Router. It is compatible with PC, tablet, and mobile devices. The repositories include:
*   **Pose Library:** 2,878 standard white-mode images and 2,878 depth map images (WebP format).
*   **Costume Library:** 2,814 high-resolution images.
*   **Portrait Library:** 2,998 images at 1600×2000 resolution (WebP format).

All motion systems, pose classifications, clothing styles, tags, and hairstyle categories have been translated into Chinese to ensure generated prompts are free from Japanese interference.

## 🧩 How it works
The platform allows users to combine references from the three libraries using a "3+N" formula: three core slots (Portrait, Costume, and Pose) plus an unlimited number of custom attached reference images. The pose slot supports real-time toggling between white-mode and depth maps, the latter of which can connect directly to ControlNet Depth.

Key technical features include:
*   **AI Protocol Integration:** Direct connection to five major AI image protocols: Google Gemini, OpenAI GPT Image, Alibaba Cloud Bailian Qwen, ByteDance Volcano Ark Doubao, and local ComfyUI.
*   **ComfyUI Plugin:** The project is available as a native ComfyUI custom node. Users can clone the repository into `ComfyUI/custom_nodes/` to access four custom nodes (Pose, Costume, Portrait, and Three-in-One Character Recipe) and a visual image selector for the 6,162 Chinese entries.
*   **Style Presets:** Twelve built-in art styles, including realistic portraits, Japanese/Korean magazine styles, retro film, 2.5D game art, Japanese anime, Makoto Shinkai-style animation, black-and-white manga, 3D next-gen character rendering, 3D trendy toys, cyberpunk, and character design sheets.
*   **Data Persistence:** Generation records are saved locally via IndexedDB.

## ⚙️ Key details
The libraries are organized with specific categorical structures:

| Library | Categories | Details |
| :--- | :--- | :--- |
| Poses | 4 Systems | Full-body Single (Standard/Sensual), Upper Body Single, Couple Intertwined |
| Poses | 26 Action Classes | 288 Pose Groups, 5 View Angles (Front, Diagonal, Side, Back, Top-down) |
| Costumes | 8 Categories | Spring, Summer, Autumn, Winter, Underwear/Loungewear, Sensual, Swimwear/Resort, Party/Evening |
| Costumes | 86 Tags | Detailed Chinese tags and English Prompt keywords |
| Portraits | 2 Sections | 893 Face References, 606 Styling/Mood References |
| Portraits | 51 Hairstyles | 4 Lengths (Short, Medium, Medium-Long, Long) |

The Google Gemini integration specifically supports `gemini-3.1-flash-image-preview`, `gemini-3-pro-image-preview`, and `gemini-2.5-flash-image`, with adjustable aspect ratios and resolutions ranging from 1K to 4K. Users can view a combined 1800×1200 reference image via a real-time Canvas synthesis feature and download it as a PNG.

The project includes adult-oriented (18+) content; a default "Safe Mode (SFW)" hides this material, and access is strictly prohibited for minors.

## 🚀 Availability
*   **Main Application:** <https://ai-pose-gallery.anhao.app/>
*   **GitHub Repository:** <https://github.com/anhao/ai-pose-gallery-zh>
*   **Original Pose/Costume Data:** <https://ai-pose-gallery.pages.dev/>, <https://ai-costume-gallery.pages.dev/>, <https://ai-portrait-gallery.pages.dev/>
*   **Depth Map Gallery:** <https://ai-pose-depth-gallery.pages.dev/>
*   **Secondary Costume Data:** <https://charadb-2fi.pages.dev/> (CharaDB)

Original reference images for poses and realistic costumes are credited to Gia (GIA), while secondary 2D costume data is credited to Taki AI (CharaDB). The Chinese version and maintenance are handled by Anhao.

#ComfyUI #AIArt #React #OpenSource #ImageGeneration

---

*Source: [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh)*
