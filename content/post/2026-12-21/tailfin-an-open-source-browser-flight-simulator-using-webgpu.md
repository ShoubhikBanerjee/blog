---
title: "Tailfin: An Open-Source Browser Flight Simulator Using WebGPU"
slug: "tailfin-an-open-source-browser-flight-simulator-using-webgpu"
description: "Tailfin is a new open-source flight simulator that runs locally in the browser, utilizing Three.js and WebGPU to provide a sightseeing and aerial photography experience with assisted controls."
date: 2026-12-21T22:07:33+05:30
tags: [FlightSimulator, WebGPU, OpenSource, ThreeJS, BrowserGames]
categories: ["AI", "Open Source Software", "Web Development", "Simulation", "Graphics Programming"]
image: "https://avatars.githubusercontent.com/u/2902215?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Tailfin: An Open-Source Browser Flight Simulator Using WebGPU

Tailfin is a new open-source flight simulator that runs locally in the browser, utilizing Three.js and WebGPU to provide a sightseeing and aerial photography experience with assisted controls.

## 🔍 Overview
Tailfin is designed for sightseeing and aerial photography rather than flight training. It features 322 destinations, allows users to change the weather, and offers seven camera views for taking photographs. The simulator includes aircraft and sounds, while map data streams over the internet as the user flies.

## ⚙️ Key details
- **Assisted Controls**: Limits pitch and bank, includes terrain protection to keep the aircraft above the ground, and adjusts minimum and maximum speeds when flaps are extended.
- **Interface**: A global interface supports 13 languages. Users can access a flight menu via the Esc key and use drag controls to look around.
- **Graphics**: Quality can be set to automatic or a fixed preset; WebGPU and hardware acceleration must be enabled in desktop Chrome.
- **Sharing**: Users can share views by pasting a specific message format (including #Tailfin) into the Flyby import section to preview and fly to that location.

## 🧩 How it works
- **Pre-built Launcher**: Users can download pre-built launchers for Windows x64 or macOS (Apple silicon or Intel). These launchers open the game in Chrome or Edge. Note that Windows builds are unsigned and Mac builds lack notarization.
- **Local Development**: Running from source requires Git, Node.js (version 24 recommended, or 22.22+), and pnpm. Users can install prerequisites for the project, run it locally, and access it via the printed localhost address (usually localhost:5173).
- **Prerequisites**: While the pre-built version requires only internet access for maps, the local development version allows installation of missing prerequisites via AI coding agents like Codex or Claude Code. It is recommended not to host Tailfin publicly with default settings, as some map data and place searches rely on free public services.

#FlightSimulator #WebGPU #OpenSource #ThreeJS #BrowserGames

---

*Source: [felixpy/tailfin](https://github.com/felixpy/tailfin)*
