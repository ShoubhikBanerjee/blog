---
title: "NVIDIA Introduces Groq 3 LPX to Power Decision Models on Vera Rubin"
slug: "nvidia-introduces-groq-3-lpx-to-power-decision-models-on-vera-rubin"
description: "Agentic AI is now doing real work across business functions, from coding agents that transform software engineering to agents that conduct deep research, build spreadsheets, and draft documents. To..."
date: 2026-12-02T22:12:35+05:30
tags: [NVIDIA, AgenticAI, Groq3LPX, Cybersecurity]
categories: ["AI", "Artificial Intelligence", "Hardware", "Cybersecurity"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/featured_image_1600x900-660x370.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Introduces Groq 3 LPX to Power Decision Models on Vera Rubin

Agentic AI is now doing real work across business functions, from coding agents that transform software engineering to agents that conduct deep research, build spreadsheets, and draft documents. To help secure these agents, an ideal system runs safety checks every time an agent sends, receives, or acts on something potentially risky, including checking user prompts, third-party LLM requests and responses, and any tool calls before execution.

![Decision Model Workflow](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/decision-model_v9_1200.gif)

## 🧩 How decision models work
- Decision models process input tokens to generate a single decision rather than a series of output tokens.
- They choose among a discrete number of options, such as deciding whether a tool call is acceptable to run.
- They produce decisions in a single decode step, computationally equivalent to generating a single token.
- Types of decisions include boolean (True or False), a choice between ranked decisions, and a choice between unranked decisions (referred to as noul, score, and choice).
- Each decision includes probabilities associated with the decision; if below a confidence threshold, context and probabilities can be fed into a larger model.

## ⚙️ Key hardware details
- NVIDIA Vera Rubin brings together Vera CPUs, Rubin GPUs, ConnectX SuperNICs, BlueField-4 DPUs, Spectrum-X Ethernet, and NVIDIA Groq 3 LPX into a five rack, seven chip system designed for agentic workloads and security checks.
- At the rack level, 256 NVIDIA Groq 3 LPUs are connected in a low-diameter network with a compiler-scheduled, deterministic execution model.
- Individual LPU accelerators feature dedicated hardware for atomic operations: MXM for matrix multiplications, VXM for vector operations, and SXMs for reshapes and transposes.
- LPX serves decision models up to 20x faster than common hardware setups used in the cybersecurity industry.

## 💡 Why it matters
- Decision models require tens or hundreds of decisions within a single agentic session, needing hardware that processes decisions quickly without slowing down sessions.
- Groq 3 LPX unlocks the capability for the Vera Rubin platform to serve decision models quickly enough to incorporate them into latency-sensitive workflows like agent watchdogs.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/decision-model_v9_1200.gif)

#NVIDIA #AgenticAI #Groq3LPX #Cybersecurity

---

*Source: [Reduce Decision-Model Latency for Agent Security with NVIDIA Groq 3 LPX | NVIDIA Technical Blog](https://developer.nvidia.com/blog/reduce-decision-model-latency-for-agent-security-with-nvidia-groq-3-lpx/)*
