---
title: "Red Hat AI Innovation Team releases SDG Hub for synthetic data"
slug: "red-hat-ai-innovation-team-releases-sdg-hub-for-synthetic-data"
description: "The Red Hat AI Innovation Team has released SDG Hub, a Python framework designed for building synthetic data generation pipelines. The tool is available as a plugin for coding agents, allowing users..."
date: 2026-12-10T06:09:58+05:30
tags: [SyntheticData, Python, RedHat, LLM, DataPipelines]
categories: ["AI", "Machine Learning", "Developer Tools", "Data Engineering", "AI Agents"]
image: "https://avatars.githubusercontent.com/u/197450170?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Red Hat AI Innovation Team releases SDG Hub for synthetic data

The Red Hat AI Innovation Team has released SDG Hub, a Python framework designed for building synthetic data generation pipelines. The tool is available as a plugin for coding agents, allowing users to integrate synthetic data generation directly into their development workflow.

## 🧩 How it works
SDG Hub enables users to chain LLM, parsing, transform, filtering, and agent blocks into YAML-defined flows. These flows allow for the generation of training data at scale using composable blocks.

## ⚙️ Key details
*   **Installation**: Installable via `pip install sdg-hub`.
*   **Skills**: Includes three specific skills:
    *   `setup-guide`: Guided first-time configuration to configure LLM provider and model.
    *   `data-generation`: Runs synthetic data generation using a flow.
    *   `flow-browser`: Browses and inspects available flows.
*   **License**: Apache License 2.0.
*   **Creator**: Built by the Red Hat AI Innovation Team.

## 🚀 Availability
SDG Hub is available as a plugin for coding agents. The evidence supports three methods for adding the plugin marketplace and installing the plugin:

| Method | Commands / Steps |
| :--- | :--- |
| Via org marketplace | `/plugin marketplace add Red-Hat-AI-Innovation-Team/plugins`<br>`/plugin install sdg-hub@Red-Hat-AI-Innovation-Team/plugins` |
| Via repo directly | `/plugin marketplace add Red-Hat-AI-Innovation-Team/sdg_hub`<br>`/plugin install sdg-hub@Red-Hat-AI-Innovation-Team/sdg_hub` |
| From local clone | `git clone https://github.com/Red-Hat-AI-Innovation-Team/sdg_hub.git`<br>`/plugin marketplace add /path/to/sdg_hub` |

For Codex users, the command is:
`codex plugin marketplace add Red-Hat-AI-Innovation-Team/plugins`
Then install the plugin from the marketplace.

#SyntheticData #Python #RedHat #LLM #DataPipelines

---

*Source: [Red-Hat-AI-Innovation-Team/sdg_hub](https://github.com/Red-Hat-AI-Innovation-Team/sdg_hub)*
