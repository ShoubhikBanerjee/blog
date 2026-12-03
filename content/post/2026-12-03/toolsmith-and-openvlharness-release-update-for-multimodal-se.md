---
title: "ToolSmith and OpenVLHarness Release Update for Multimodal Search Agents"
slug: "toolsmith-and-openvlharness-release-update-for-multimodal-search-agents"
description: "On November 24, 2026, ToolSmith, an automatic tool-generation framework for multimodal search agents built upon OpenVLHarness, was released. This follows previous milestones, including the release of..."
date: 2026-12-03T06:10:54+05:30
tags: [OpenVLHarness, ToolSmith, MultimodalAI, AIAgents]
categories: ["AI", "Machine Learning", "AI Agents", "Computer Vision"]
image: "https://avatars.githubusercontent.com/u/278042933?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# ToolSmith and OpenVLHarness Release Update for Multimodal Search Agents

On November 24, 2026, ToolSmith, an automatic tool-generation framework for multimodal search agents built upon OpenVLHarness, was released. This follows previous milestones, including the release of the paper on arXiv on October 19, 2026, top daily paper rankings on Hugging Face on October 20, 2026, and a talk scheduled for November 13, 2026.

## 🔍 Overview
OpenVLHarness is designed to provide consistent gains across 22 benchmarks in four domains, with seven backbones (GPT-6 Astra, Sol and Luna, GPT-5, Kimi K3, Qwen3-VL-32B and Qwen3-VL-32B, and Qwen3-VL-8B) gaining 9.7 to 12.6 points on average over the same models without tools. It works with the backbone's existing weights through native tool calling without fine-tuning, and the model chooses tools, inspects evidence, and continues until it can answer.

## ⚙️ Key details
- **Cost efficiency:** With GPT-6 Luna, OpenVLHarness at low reasoning effort averages 49.9 across 22 benchmarks, ahead of the base model, Codex, and Visual Sketchpad at max effort (48.0 to 48.8), spending at most 26% of their model-token cost.
- **Flexible capabilities:** Customizable capabilities and backend models based on performance, cost, and latency preferences.
- **Training-free:** Works with existing weights through native tool calling.

## 🧩 How it works
OpenVLHarness uses three components to combine evidence across steps:
- **Capability layer:** Nine task-level interfaces turn tool outputs into readable observations, including annotated images, summaries, and compact numerical data.
- **Multimodal memory:** Images, structured data, and web references remain addressable throughout a question, and each new question starts with fresh memory.
- **Python Coding Agent:** The backbone writes code in a separate context to calculate over stored boxes, masks, depth maps, and other tool results.

| Capability | Description |
| --- | --- |
| Visual Grounding | Locate objects by text; return boxes, masks, and an annotated image. |
| OCR | Read text in an image. |
| Depth Estimation | Estimate per-pixel depth; retain the numerical array and visualization. |
| Camera Trajectory | Estimate camera poses across ordered images. |
| Zoom-in | Crop a region for closer inspection. |

#OpenVLHarness #ToolSmith #MultimodalAI #AIAgents

---

*Source: [shadcn-labs/agentcn](https://github.com/shadcn-labs/agentcn)*
*Source: [uclanlp/OpenVLHarness](https://github.com/uclanlp/OpenVLHarness)*
