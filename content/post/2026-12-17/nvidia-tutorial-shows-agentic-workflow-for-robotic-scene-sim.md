---
title: "NVIDIA Tutorial Shows Agentic Workflow for Robotic Scene Simulation"
slug: "nvidia-tutorial-shows-agentic-workflow-for-robotic-scene-simulation"
description: "A new tutorial demonstrates an NVIDIA Nemotron-powered agent that uses OpenShell to contain model-written code, controls network access, utilizes NVIDIA NeMo Relay to trace model and tool calls, and..."
date: 2026-12-17T22:13:15+05:30
tags: [NVIDIA, AgenticAI, Robotics, Simulation, OpenUSD]
categories: ["AI", "AI Agents", "Robotics", "Simulation", "Software Architecture"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/03/agentic-ai-enterprise-agents-gtc26-press-1920x1080-1-660x370.png"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Tutorial Shows Agentic Workflow for Robotic Scene Simulation

A new tutorial demonstrates an NVIDIA Nemotron-powered agent that uses OpenShell to contain model-written code, controls network access, utilizes NVIDIA NeMo Relay to trace model and tool calls, and leverages NVIDIA Isaac Sim to validate resulting scenes.

## 🔍 Overview
The system is designed to handle long-running agent tasks by maintaining observability and governance despite various failures. The architecture ensures the agent continues running even when specific components fail or require human intervention.

## 🧩 How it works
The workflow operates through a combination of durable computing, secure sandboxing, and simulation:

*   **Durable Workflow:** The agent loop runs as a Temporal Workflow. If a Worker crashes or is shut down, another Worker picks up the Workflow from its Event History with its state intact. Human decisions are recorded as Workflow Updates in the Event History, resuming the process after failures or review pauses.
*   **Sandboxed Execution:** OpenShell provides a secure runtime for executing agents in sandboxed environments. It runs model-written code with policy-restricted filesystem access and injects the real NIM API key at egress. The sandbox is disposable; the Workflow can delete it during review pauses and rebuild it with exactly the recorded grants.
*   **Scene Generation and Validation:** Each scene-editing step produces an OpenUSD layer that can be traced back to the agent action that created it. Each step becomes one OpenUSD sublayer, which is linted and checked before the scene opens in NVIDIA Isaac Sim, a robotics simulation framework built on NVIDIA Omniverse libraries.
*   **Observability:** NVIDIA NeMo Relay records every model and tool call, including which model answered when a call falls back to Nemotron 3.5 Lightning.

## ⚙️ Key details

| Component | Function |
| :--- | :--- |
| OpenShell | Contains model-written code, enforces filesystem and network policies, and holds NIM API keys outside the sandbox. |
| Temporal | Keeps the workflow durable, resuming after failures and human-review pauses. |
| Isaac Sim | Validates scenes by computing physical constraints and driving a robot through the scene in NVIDIA PhysX. |
| NeMo Relay | Traces model and tool calls, recording fallback events. |
| NVIDIA Nemotron | Writes code through NVIDIA NIM; specifically uses Nemotron 3 Super and Nemotron 3.5 Lightning. |
| RTX Renders | Serve as the agent’s eyes for validation. |

**Security and Policy:**
*   The user can write a deterministic set of filesystem and network rules, called a policy, that holds even if the agent is compromised.
*   The exec sandbox has no network rules at all (`network_policies: {}`), verified by OpenShell’s prover.
*   The agent sandbox reaches the network only through grants an operator has approved.
*   Rendering and simulation run on the GPU Worker, outside the sandbox, so model-written code never touches the renderer or its credentials.

## 💡 Why it matters
This reference architecture allows complex agentic tasks to remain resilient. By separating the agent’s reasoning (Nemotron), execution environment (OpenShell), and validation (Isaac Sim), and using durable workflows (Temporal), the system prevents the agent from grading its own work. Instead, an external simulation framework judges the output by driving an NVIDIA Nova Carter robot through the scene using the sample’s own planner, ensuring physical constraints like static clearance are met from real geometry.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/image1-7.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/image3-6.webp)

#NVIDIA #AgenticAI #Robotics #Simulation #OpenUSD

---

*Source: [Controlling and Tracing Durable Simulation Agents with OpenShell and NVIDIA NeMo Relay | NVIDIA Technical Blog](https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/)*
