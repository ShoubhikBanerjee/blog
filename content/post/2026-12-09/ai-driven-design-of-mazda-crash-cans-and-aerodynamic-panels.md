---
title: "AI‑driven design of Mazda crash cans and aerodynamic panels"
slug: "aidriven-design-of-mazda-crash-cans-and-aerodynamic-panels"
description: "AI agents helped Mazda engineer safer crash cans and more efficient aerodynamic panels."
date: 2026-12-09T22:09:01+05:30
tags: [AI, Astra, Mazda, Aerodynamics, CrashSafety]
categories: ["AI", "Machine Learning", "AI Agents", "Automotive Engineering", "Simulation"]
image: "https://images.ctfassets.net/kftzwdyauwt9/1bnaBYCERiCxW37ZXdSIFr/77e342c3a6ef97573d2b02a24a586029/mazda-openai-automotive-design-astra-social.png?w=1600&h=900&fit=fill"
author: "Shoubhik Banerjee"
draft: false
---

# AI‑driven design of Mazda crash cans and aerodynamic panels

AI agents helped Mazda engineer safer crash cans and more efficient aerodynamic panels.

## 🔎 Overview

- Forward Deployed Engineers worked alongside Mazda’s aerodynamics and crash safety teams to understand their engineering challenges and explore how AI could work within their existing tools, workflows, and design constraints.

## 🧩 How it Works

- Crash‑can design: started with a simple rectangular blank and asked Astra to find a shape that would absorb as much energy as possible while keeping the peak force it transmits to the rest of the vehicle below a specified limit.
- Incorporated Mazda’s design and simulation guidelines into Codex skills.
- Astra used those skills to autonomously explore different crash‑can shapes in Siemens NX, prepare them for simulation using HyperMesh (meshing) and run complex crash simulations.
- Aerodynamic panel design: started with the face upper (panel that connects the grille and the hood), Astra reshaped it, ran OpenFOAM simulations of the front of the car, and analyzed airflow to guide the next iteration.

## ⚙️ Key Details

| Feature | Result |
|---------|--------|
| Crash‑can energy absorption | nearly twice as much as rectangular blank |
| Crash‑can weight | less |
| Crash‑can peak force transmission | same as baseline |
| Aerodynamic panel pressure deficit | 12.8% lower than production panel |
| CX‑5 drag reduction | 9.3% lower than baseline design |

- In about 24 hours, Astra tested dozens of designs for the panel and found one with a 12.8% lower local pressure deficit.
- Mazda then used STAR‑CCM+ to run higher‑fidelity simulations of airflow around the entire car, confirming the airflow pattern that disrupted the wake behind the car.
- For the 2017 Mazda CX‑5, four teams of four agents (powered by an internal OpenAI model) collaborated to reduce vehicle drag, sharing designs and iterating on spoiler and wheel modifications.

## 🚀 Outcomes

- Astra’s crash‑can design absorbed nearly twice as much energy while weighing less and transmitting the same peak force.
- The aerodynamic panel redesign achieved a 12.8% lower pressure deficit.
- The CX‑5 redesign estimated a 9.3% lower drag than the baseline model.
- The process relied on the open‑source DrivAerML dataset, which contains high‑fidelity CFD simulations of 500 geometrically varied versions of the DrivAer reference car.

![figure](https://images.ctfassets.net/kftzwdyauwt9/4Wec3v9DYaFOTV5L22dR3z/2fb339a114e5c0052d009a32e00d029c/mazda-04-agent-team-workflow-textured-2026-12-01.png?w=3840&q=90&fm=webp)

#AI #Astra #Mazda #Aerodynamics #CrashSafety

---

*Source: [How Mazda and OpenAI are rethinking automotive design with Astra](https://openai.com/index/mazda-openai-automotive-design-astra/)*
