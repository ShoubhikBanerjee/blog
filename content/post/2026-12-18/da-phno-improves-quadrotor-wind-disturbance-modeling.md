---
title: "DA-PHNO improves quadrotor wind disturbance modeling"
slug: "da-phno-improves-quadrotor-wind-disturbance-modeling"
description: "Researchers proposed DA-PHNO, a disturbance-aware port-Hamiltonian neural ordinary differential equation (ODE) designed for quadrotor dynamics modeling under wind. The method was submitted on 17 Dec..."
date: 2026-12-18T18:32:31+05:30
tags: [Robotics, MachineLearning, Quadrotor, NeuralODE, ControlTheory]
categories: ["AI", "Robotics", "Machine Learning", "Computer Science", "Control Systems"]
author: "Shoubhik Banerjee"
draft: false
---

# DA-PHNO improves quadrotor wind disturbance modeling

Researchers proposed DA-PHNO, a disturbance-aware port-Hamiltonian neural ordinary differential equation (ODE) designed for quadrotor dynamics modeling under wind. The method was submitted on 17 Dec 2026 to the Computer Science > Robotics field.

## 🧩 How it works
DA-PHNO addresses the limitation of standard port-Hamiltonian dynamics, which struggle to represent complex aerodynamic disturbances during wind-disturbed maneuvering flight. The model uses port-Hamiltonian dynamics on SE(3) as a structure-preserving backbone. It augments this backbone with a temporal context encoder that infers a latent disturbance context from recent control and motion histories. This context conditions a disturbance-force network that injects an additive generalized force into the momentum dynamics, allowing the model to compensate for aerodynamic disturbances without altering the core port-Hamiltonian structure.

## ⚙️ Key details
*   **Structure Preservation:** The model preserves physical structure and energy-balance properties inherent to port-Hamiltonian methods.
*   **Continuous Time Integration:** The learned dynamics are integrated in continuous time for open-loop rollout prediction.
*   **Data Sources:** Experiments utilized the public wind-tunnel benchmark Neural-Fly and a self-collected fan-wall flight dataset named WindWall-Quad.
*   **Performance:** The method improved position and velocity rollout prediction over the port-Hamiltonian baseline.

| Dataset | Average Position RMSE Reduction | Average Velocity RMSE Reduction |
| :--- | :--- | :--- |
| Neural-Fly | 53.1% | 56.5% |
| WindWall-Quad | 15.4% | 19.7% |

## 💡 Why it matters
Accurate dynamics modeling is essential for quadrotor state prediction, planning, and control. DA-PHNO enables systems to better account for wind-induced aerodynamic disturbances in a structure-preserving manner.

#Robotics #MachineLearning #Quadrotor #NeuralODE #ControlTheory

---

*Source: [DA-PHNO: Disturbance-Aware Port-Hamiltonian Neural ODE for Quadrotor Dynamics Modeling under Wind](https://arxiv.org/abs/2612.28078v1)*
