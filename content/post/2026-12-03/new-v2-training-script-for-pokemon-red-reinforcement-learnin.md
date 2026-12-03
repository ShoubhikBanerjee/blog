---
title: "New V2 Training Script for Pokemon Red Reinforcement Learning"
slug: "new-v2-training-script-for-pokemon-red-reinforcement-learning"
description: "A new version of the training script for the 'Pokemon Red via Reinforcement Learning' project has been released. The update includes a simplified V2 training script and a multiplayer live training..."
date: 2026-12-03T18:10:09+05:30
tags: [ReinforcementLearning, PokemonRed, AI, Python, OpenSource]
categories: ["AI", "Machine Learning", "Reinforcement Learning", "Game AI", "Programming"]
image: "https://avatars.githubusercontent.com/u/15711120?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New V2 Training Script for Pokemon Red Reinforcement Learning

A new version of the training script for the "Pokemon Red via Reinforcement Learning" project has been released. The update includes a simplified V2 training script and a multiplayer live training broadcast feature.

## ⚙️ Key details
- **Date:** Updated on 1-29-24.
- **Features:** 
  - Multiplayer Live Training Broadcast.
  - Trains faster and with less memory compared to previous versions.
  - Reaches Cerulean in the game.
  - Streams to map by default.
- **Algorithm Changes:** Replaces frame KNN with a coordinate-based exploration reward, along with other tweaks.

## 🧩 How it works
- **Broadcast Wrapper:** Users can stream their training session to a shared global game map using the Broadcast Wrapper.
- **Interaction:** The emulator is interacted with using arrow keys and the `a` and `s` keys (corresponding to A and B buttons). Input can be paused by editing `agent_enabled.txt`.
- **Visualization:** Progress can be tracked via TensorBoard by navigating to `localhost:6006` in a browser. Map visualization code is located in the `visualization/` directory.
- **Logging:** Weights & Biases (wandb) integration can be enabled by changing `use_wandb_logging` in the training script to `True`.

## 💻 Setup Requirements
- **Language:** Python 3.10+ is recommended; other versions may work but are untested.
- **Dependencies:** `ffmpeg` must be installed and available in the command line.
- **ROM:** A legally obtained Pokemon Red ROM must be copied to the base directory and renamed to `PokemonRed.gb`. The SHA1 sum must be `ea9bcae617fdf159b045185467ae58b2e4a48b9a`.
- **File Locations:** The `Pokemon.gb` file must be in the main directory, and the current directory must be the `baselines/` directory.
- **macOS Users:** Should use `macos_requirements.txt` instead of `requirements.txt`.

## 💡 Why it matters
The project, authored by Marco Pleines, Daniel Addis, David Rubinstein, Frank Zimmer, Mike Preuss, and Peter Whidden in 2025, continues to advance reinforcement learning applications in complex game environments, offering improved training efficiency and new collaborative visualization tools.

#ReinforcementLearning #PokemonRed #AI #Python #OpenSource

---

*Source: [PWhiddy/PokemonRedExperiments](https://github.com/PWhiddy/PokemonRedExperiments)*
