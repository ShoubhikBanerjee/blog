---
title: "llama_ros Integrates llama.cpp and llava.cpp GGUF Models into ROS 2"
slug: "llama-ros-integrates-llama-cpp-and-llava-cpp-gguf-models-into-ros-2"
description: "A new ROS 2 package, llama_ros, integrates llama.cpp and llava.cpp into the ROS 2 ecosystem, enabling developers to run GGUF-based language and vision-language models within ROS 2 projects. The..."
date: 2026-12-15T22:12:05+05:30
tags: [ROS2, llamacpp, GGUF, LLM, VLM, Robotics]
categories: ["AI", "Machine Learning", "Robotics", "Open Source", "AI Infrastructure"]
image: "https://avatars.githubusercontent.com/u/362136298?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# llama_ros Integrates llama.cpp and llava.cpp GGUF Models into ROS 2

A new ROS 2 package, llama_ros, integrates llama.cpp and llava.cpp into the ROS 2 ecosystem, enabling developers to run GGUF-based language and vision-language models within ROS 2 projects. The project also exposes an OpenAI-compatible chat completions interface and supports a range of model types including audio-language, embedding, and reranking models.

## 🔍 Overview

The llama_ros repository provides a set of ROS 2 packages that integrate llama.cpp into ROS 2. Using these packages, developers can incorporate GGUF-based LLMs, VLMs, audio-language, embedding, and reranking models into their ROS 2 projects.

## 🧩 Key Features

- OpenAI-compatible chat completions interface supporting tool calling, reasoning, and streaming
- Speculative decoding support
- GBNF grammars
- Real-time LoRA modification
- Decision models including OpenJEV, Lev, Kev, Nimble, Laya, and Clef
- Support for GGUF LLMs via llama.cpp and GGUF VLMs via llava.cpp

## ⚙️ Supported ROS 2 Distributions

| Distribution | Support |
|---|---|
| Humble | Supported |
| Iron | Supported |
| Jazzy | Supported |
| Kilted | Supported |
| Lyrical | Supported |

## 🚀 Availability and Installation

- License: MIT
- Repository: https://github.com/mgonzs13/llama_ros

To install:

```bash
cd ~/ros2_ws/src
git clone https://github.com/mgonzs13/llama_ros.git
cd llama_ros
python3 -m pip install --upgrade pip || python3 -m pip install --break-system-packages --ignore-installed --upgrade pip
pip3 install --break-system-packages --ignore-installed -r requirements.txt
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y
```

## 💡 Why It Matters

By wrapping llama.cpp and llava.cpp in ROS 2 packages, llama_ros gives robotics and embedded-systems developers direct access to optimized GGUF inference within a standard ROS 2 workspace, without needing a separate inference server stack.

#ROS2 #llama.cpp #GGUF #LLM #VLM #Robotics

---

*Source: [AI4ROS/llama_ros](https://github.com/AI4ROS/llama_ros)*
