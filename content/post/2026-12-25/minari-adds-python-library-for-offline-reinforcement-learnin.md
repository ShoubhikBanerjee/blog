---
title: "Minari Adds Python Library for Offline Reinforcement Learning Research"
slug: "minari-adds-python-library-for-offline-reinforcement-learning-research"
description: "Minari is a Python library for conducting research in offline reinforcement learning, described as an offline version of Gymnasium or an offline RL version of HuggingFace's datasets library. The name..."
date: 2026-12-25T22:06:45+05:30
tags: [Minari, ReinforcementLearning, Python, FaramaFoundation, OfflineRL]
categories: ["AI", "Reinforcement Learning", "Developer Tools", "Machine Learning", "Open Source"]
image: "https://avatars.githubusercontent.com/u/62961550?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Minari Adds Python Library for Offline Reinforcement Learning Research

Minari is a Python library for conducting research in offline reinforcement learning, described as an offline version of Gymnasium or an offline RL version of HuggingFace's datasets library. The name is a shortening of *Minarai*, the Japanese word for "learning by observation".

## 🔍 Overview

- Developed by the Farama Foundation team, including Omar G. Younis, Rodrigo Perez-Vicente, John U. Balis, Alex Davey, Will Dudley, and Jordan K. Terry.
- Aims to provide infrastructure for collaborative reinforcement learning datasets.
- Documentation is available at minari.farama.org.

## ⚙️ Key Details

- **Installation**: Install minimum dependencies via `pip install minari`. For all dependencies, use `pip install 'minari[all]'`.
- **Contribution**: To test or contribute, install from source using `git clone https://github.com/Farama-Foundation/Minari.git --single-branch; cd Minari; pip install -e '.[all]'`.
- **Citation**: Users are asked to cite the associated arXiv paper (2611.18644) if they use the library.

## 🧩 How It Works

Users interact with datasets through CLI commands or Python APIs:

| Action | Command/Code |
| :--- | :--- |
| Check available remote datasets | `minari list remote` |
| Download a specific dataset | `minari download D4RL/door/human-v2` |
| Check available local datasets | `minari list local` |
| Show dataset details | `minari show D4RL/door/human-v2` |
| List all commands | `minari --help` |
| Load dataset in Python | `dataset = minari.load_dataset("D4RL/door/human-v2")` |
| Iterate episodes | `for episode_data in dataset.iterate_episodes():` |
| Create dataset from environment | `dataset = env.create_dataset('frozenlake/test-v0')` |

When iterating through episodes, access specific fields such as `observations`, `actions`, `rewards`, `terminations`, `truncations`, and `infos`.

## 🚀 Availability

- Join the public Discord server for Q&A and development coordination: https://discord.gg/bnJ6kubTg6.
- Available on PyPI.

#Minari #ReinforcementLearning #Python #FaramaFoundation #OfflineRL

---

*Source: [Farama-Foundation/Minari](https://github.com/Farama-Foundation/Minari)*
