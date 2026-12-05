---
title: "Goosepaper Updates Include Python 3.12 Support and Config Options"
slug: "goosepaper-updates-include-python-3-12-support-and-config-options"
description: "Goosepaper has released an update that now targets Python 3.12+, introduces a strict v2 schema for paper configuration, and adds granular controls for layout and styling."
date: 2026-12-05T12:07:06+05:30
tags: [Goosepaper, reMarkable, Python, Docker, RSS, WeasyPrint]
categories: ["AI", "Developer Tools", "Hardware Integration", "Open Source", "Productivity"]
image: "https://avatars.githubusercontent.com/u/693511?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Goosepaper Updates Include Python 3.12 Support and Config Options

Goosepaper has released an update that now targets Python 3.12+, introduces a strict v2 schema for paper configuration, and adds granular controls for layout and styling.

## 🧩 How it works
Goosepaper is a utility that delivers a daily newspaper to your remarkable tablet. The tool uses `weasyprint` to generate PDFs. It aggregates various content types, including:
- RSS feeds
- Mastodon feeds
- News articles
- Wikipedia articles-of-the-day
- Weather

The paper config uses a strict v2 schema with one file per paper. If you do not pass a `--config` argument, Goosepaper looks for `./goosepaper.json`. If you do not pass an output flag, one will be generated based upon the time of generation.

## ⚙️ Key details
New configuration options allow for further customization of the generated paper:

| Config Property | Function |
| :--- | :--- |
| `style` | Selects a visual theme. |
| `layout` | Controls the overall column density. |
| `table_of_contents` | When set to `true`, places a linked contents block near the top of the issue. |
| `body_font` | Allows overriding the body typeface without taking over the whole design. |

When `layout` is set to `"auto"`, Goosepaper defaults to a single reading column on narrow device profiles like `remarkable1`, `remarkable2`, and `paper_pro_move`. It defaults to denser multi-column pages on larger profiles like `paper_pro`, `letter`, and `a4`. To force a specific column count, set `layout` to `"1col"`, `"2col"`, or `"3col"`.

## 🚀 Availability
The easiest way to get started with Goosepaper is to use Docker. If you want to both generate the PDF and deliver it to your reMarkable tablet, pass the `--deliver` flag. You must additionally mount your `~/.rmapi` file. Alternatively, you can email the PDF to your tablet using tools like ReMailable.

For development, you can run the project using `uv`:
1. From inside the goosepaper repo, run `uv sync`.
2. Run Goosepaper through `uv`.

## 💡 Why it matters
The update provides developers with a structured way to customize their digital newspaper experience. As noted in the project description, the tool allows users to read the paper when they wake up so that they can feel anxious without having to get their phone.

#Goosepaper #reMarkable #Python #Docker #RSS #WeasyPrint

---

*Source: [j6k4m8/goosepaper](https://github.com/j6k4m8/goosepaper)*
