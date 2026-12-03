---
title: "Open Source Chinese AI Art Prompt Library with 6,343 Prompts"
slug: "open-source-chinese-ai-art-prompt-library-with-6-343-prompts"
description: "An open-source library containing 6,343 Chinese AI art prompts has been released. The project consolidates scattered prompts, provides visual examples, and supports a wide range of generative models."
date: 2026-12-03T12:14:01+05:30
tags: [A, I]
categories: ["AI"]
image: "https://avatars.githubusercontent.com/u/119287898?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Open Source Chinese AI Art Prompt Library with 6,343 Prompts

An open-source library containing 6,343 Chinese AI art prompts has been released. The project consolidates scattered prompts, provides visual examples, and supports a wide range of generative models.

## 📊 Overview
The library features 6,343 prompts organized into 15 major categories and 79 subcategories. It covers mainstream models like Midjourney and Stable Diffusion, as well as domestic models like 即梦 and 文心一格. The site is a pure static page with all source code and datasets open-sourced.

## 🤖 Supported Models
The prompts are compatible with:

*   ChatGPT
*   Grok
*   Gemini
*   Midjourney
*   Stable Diffusion
*   Flux
*   即梦
*   可灵
*   豆包
*   海螺
*   文心一格

## 🔍 Search & Interaction
*   **Search:** Supports fuzzy matching and keyword highlighting. Users can input pinyin initials (e.g., "sbpk" for "赛博朋克") to find results.
*   **Filters:** Offers tag facets for media (12 types), style (16 types), and tone (8 types), with real-time counts and multi-select options.
*   **Command Panel:** A global search shortcut (Ctrl / ⌘ + K) allows searching for functions, categories, and prompts simultaneously.
*   **UI/UX:** Includes a lightbox for image navigation, one-click prompt copying (preserving template parameters), and image downloading with auto-generated filenames.

## 🛠️ Technical Implementation
*   **Architecture:** The site is a pure static page. Images are hosted on Cloudflare R2 via the domain `https://r2.qqsrc.com`.
*   **Data Management:** Data is stored in JSON format. The repository contains only code and JSON data; images are not included in the repo.
*   **Performance:** Uses layered loading, where the lightweight list loads first, and full data is fetched on demand when opening details or copying.
*   **Data Handling:** Users can add notes and "used" marks, which are saved locally in the browser. Data can be exported as Markdown, JSON, or CSV (with BOM for Excel compatibility) and imported back.

## 🌐 Accessibility & Extensions
*   **PWA:** The site supports PWA, allowing installation to the desktop for offline browsing of the shell and lightweight data.
*   **Bilingual Support:** The interface supports Chinese and English, with 90 category names translated and language preference saved.
*   **Browser Extension:** A Tampermonkey script is available to summon a sidebar search and copy prompts directly within ChatGPT, Claude, Gemini, Midjourney, and 即梦 pages.

#A #I

---

*Source: [BaYue-SYJ/shuixian-prompts](https://github.com/BaYue-SYJ/shuixian-prompts)*
