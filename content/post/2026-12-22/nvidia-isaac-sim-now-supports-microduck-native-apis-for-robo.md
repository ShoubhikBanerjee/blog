---
title: "NVIDIA Isaac Sim Now Supports Microduck Native APIs for Robot Development"
slug: "nvidia-isaac-sim-now-supports-microduck-native-apis-for-robot-development"
description: "NVIDIA Isaac Sim now supports Microduck's native APIs, enabling developers to build and test robot applications within a simulation environment. This update allows the use of the same application..."
date: 2026-12-22T06:20:21+05:30
tags: [NVIDIA, IsaacSim, Robotics, AIAgents, Microduck, JetsonOrinNano]
categories: ["AI", "Robotics", "AI Agents", "Computer Vision", "Simulation"]
image: "https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/7fdlWO5mq3dQ8OxnoVmNu.png"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Isaac Sim Now Supports Microduck Native APIs for Robot Development

NVIDIA Isaac Sim now supports Microduck's native APIs, enabling developers to build and test robot applications within a simulation environment. This update allows the use of the same application interface for both simulated and physical robots.

## 🧩 How it works
In this hardware-in-the-loop (HIL) setup, Isaac Sim replaces the physical Microduck while a Jetson Orin Nano runs the agent application and Pollen’s robot control software.

- **Simulation Engine:** A GPU workstation runs Isaac Sim with the Newton Physics Engine to simulate the Microduck and its environment.
- **Physics Modeling:** Newton simulates the duck’s body, modeling joint movement and foot-to-floor contact.
- **Sensors:** A virtual camera is mounted on the head to provide visual context, while a simulated time-of-flight sensor measures scene geometry in an 8×8 grid to estimate object proximity.
- **Control Loop:** When an application requests motion (e.g., walking forward), Pollen’s controller (`robotd`) activates on the Jetson. Isaac Sim then steps the simulation and returns updated joint positions and IMU readings.

## 🤖 AI Agent Capabilities
The system integrates AI capabilities using NVIDIA models that run locally on the Jetson Orin Nano:

| Component | Role |
| :--- | :--- |
| NVIDIA Nemotron 3.5 Bolt E2B 2GB | Language understanding, tool selection, and generating Microduck responses |
| NVIDIA Cosmos 3 Edge | Vision-language model (VLM) that analyzes video from the Microduck’s camera to identify objects |

Developers can add scene understanding, navigation, and scene Q&A features using this Hermes agent architecture.

## ⚙️ Key Details & Deployment
- **Hardware Requirements:** 
  - Linux GPU workstation running NVIDIA Isaac Sim 6.2.
  - NVIDIA Jetson Orin Nano Super Developer Kit with the latest supported JetPack SDK.
- **Shared Interface:** The same interface is used to send motion commands and receive camera images, sensor readings, and robot state.
- **Physical Deployment:** For planned physical deployment, the application will connect to Microduck’s network address and onboard services via a shared WebRTC interface, motion commands, and sensor messages.
- **Development Benefit:** This HIL setup allows developers to evaluate applications on target Jetson hardware and repeat tasks under controlled conditions.

![figure](https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/13zFdu-sLghkHGdT8c4rB.gif)

![figure](https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/m-YQxaN4ZBV4g1Neo0yEK.png)

#NVIDIA #IsaacSim #Robotics #AIAgents #Microduck #JetsonOrinNano

---

*Source: [From Prompt to Action: Agentic Control of Microduck in Isaac Sim and Jetson Orin Nano](https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck)*
