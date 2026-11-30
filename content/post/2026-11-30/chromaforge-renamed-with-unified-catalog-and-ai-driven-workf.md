---
title: "Chromaforge Renamed with Unified Catalog and AI‑driven Workflow"
slug: "chromaforge-renamed-with-unified-catalog-and-aidriven-workflow"
description: "The app was renamed Chromaforge in v26.43.4: settings, libraries and updates carry over."
date: 2026-11-30T22:10:31+05:30
tags: [OpenSource, PhotoEditing, AI]
categories: ["AI", "Software Development", "Photography"]
image: "https://avatars.githubusercontent.com/u/5079957?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Chromaforge Renamed with Unified Catalog and AI‑driven Workflow

The app was renamed Chromaforge in v26.43.4: settings, libraries and updates carry over.

## 🔍 Overview
Chromaforge is a single catalog with seven modules: Library, Develop, Map, Book, Slideshow, Print, and Web.

## 🧩 How it works
- Own raw decoders.
- Scene‑referred GPU/CPU develop pipeline.
- Shared command registry across UI, CLI, control channel and MCP server.

## ⚙️ Key details
- Local‑first: no account, no cloud, no telemetry, no subscription.
- Network is used only for user‑enabled features.
- Non‑destructive: originals are never touched; edits live in the catalog or XMP sidecars.
- AI agents can drive the workflow over MCP with full undo.
- Open source under GPL‑3.0‑or‑later; fork of an open‑source project; copyright notices kept in NOTICE and LICENSE.
- Map, Book, Slideshow, Print and Web turn the same photos into places, books, shows, prints and websites without exporting first.
- Geotag by drag‑and‑drop, saved locations, GPX tracklogs, reverse geocoding.
- Exports: print‑ready PDF, full‑screen show (silent for now), PDF/JPEGs, static HTML galleries uploaded over SFTP.
- Development sliders: Exposure, Contrast, Highlights, Shadows, Whites, Blacks with edge‑aware local tone mapping (guided filter on log‑luminance). Highlights can recover blown skies without grey halos.
- White balance: temperature and tint (Kelvin for raw, relative for JPEG), Auto, click‑to‑neutralise eyedropper; Vibrance protects skin tones; Saturation; 8‑band Color Mixer; 3‑way Color Grading, all computed in OkLCh.
- Texture controls: Clarity, Dehaze (dark‑channel prior with guided refinement; negative adds atmosphere), post‑crop Vignette with highlight priority, resolution‑independent film Grain.
- Parametric region curve with movable splits plus point curves for RGB, Red, Green and Blue; monotone by construction.

## 🚀 Availability
- Native on macOS, Windows and Linux.
- Browser support via WebAssembly.
- Early Android support.

## 💡 Why it matters
Chromaforge provides a photo‑editing workflow that keeps data local and gives users full control over images and metadata while enabling AI‑driven automation with full undo capability.

#OpenSource #PhotoEditing #AI

---

*Source: [emmertex/chromaforge](https://github.com/emmertex/chromaforge)*
