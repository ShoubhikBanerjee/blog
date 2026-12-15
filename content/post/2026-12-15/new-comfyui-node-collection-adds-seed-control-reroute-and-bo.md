---
title: "New ComfyUI Node Collection Adds Seed Control, Reroute, and Bookmark Features"
slug: "new-comfyui-node-collection-adds-seed-control-reroute-and-bookmark-features"
description: "A collection of nodes and improvements has been created for ComfyUI, designed to streamline workflow management and image processing tasks. These additions are part of the `rgthree-comfy` project and..."
date: 2026-12-15T22:12:05+05:30
tags: [ComfyUI, rgthreecomfy, WorkflowNodes, StableDiffusion, AIWorkflows]
categories: ["AI", "Generative AI", "Workflow Automation", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/476360?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New ComfyUI Node Collection Adds Seed Control, Reroute, and Bookmark Features

A collection of nodes and improvements has been created for ComfyUI, designed to streamline workflow management and image processing tasks. These additions are part of the `rgthree-comfy` project and are configured via the `rgthree_config.json` file in the `rgthree-comfy` directory. Users can access settings by right-clicking on the empty part of the graph and selecting `rgthree-comfy > Settings (rgthree-comfy)`, or by clicking `rgthree-comfy settings` in the ComfyUI settings dialog.

## 🧩 Core Nodes

The update introduces several specific utility nodes for the ComfyUI environment:

- **Seed Control**: An intuitive seed control node that works similarly to Automatic1111's seed control. Setting the seed to "-1" uses a random seed every time, while any other number acts as a static seed. Values of "-2" and "-3" increment or decrement the last seed value. Images metadata stores the seed value, so dragging an image in will have the seed field already fixed to its seed. Quick actions are available to randomize or reuse the last queued seed.
- **Reroute Node**: A much-improved reroute node that allows for actual rerouting with multiple directions and sizes. Users can right-click to change width, height, and connection layout, toggle resizability (with a minimum size of 40x43), and adjust title or type display.
- **Bookmark Node**: Allows users to place a bookmark anywhere on the screen to navigate to it with a shortcut key. The `shortcut_key` can be defined to jump to the node, which is anchored in the top left. Zoom level can also be defined for the bookmark.
- **Image Comparer**: Compares two images on top of each other.
- **Crop Node**: Crops an input image by either pixel value or percentage value.
- **Text Display**: Displays most any piece of text data from the backend after execution.
- **Lora Loader**: A simply designed node that loads multiple LoRAs at once and allows for quick toggling, all in an ultra-condensed format.

## ⚙️ Compatibility and Help

The `Context` and `Context Big` nodes are backwards compatible with each other. For in-app assistance, users can right-click on many `rgthree-comfy` nodes and select the `🛟 Node Help` menu item when available.

#ComfyUI #rgthree-comfy #WorkflowNodes #StableDiffusion #AIWorkflows

---

*Source: [rgthree/rgthree-comfy](https://github.com/rgthree/rgthree-comfy)*
