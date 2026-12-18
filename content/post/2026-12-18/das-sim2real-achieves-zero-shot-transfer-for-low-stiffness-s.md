---
title: "DAS-Sim2Real Achieves Zero-Shot Transfer for Low-Stiffness SEA Robots"
slug: "das-sim2real-achieves-zero-shot-transfer-for-low-stiffness-sea-robots"
description: "Reinforcement learning has significantly improved the locomotion capability of legged robots, but Sim2Real transfer remains challenging for robots equipped with low-stiffness series elastic actuators..."
date: 2026-12-18T22:09:11+05:30
tags: [Robotics, ReinforcementLearning, Sim2Real, LeggedRobots, Actuators]
categories: ["AI", "Robotics", "Reinforcement Learning", "Control Systems", "Simulation"]
author: "Shoubhik Banerjee"
draft: false
---

# DAS-Sim2Real Achieves Zero-Shot Transfer for Low-Stiffness SEA Robots

Reinforcement learning has significantly improved the locomotion capability of legged robots, but Sim2Real transfer remains challenging for robots equipped with low-stiffness series elastic actuators (SEAs), where large spring deformation causes substantial discrepancies between actuator- and joint-side motions. Researchers have proposed DAS-Sim2Real, a decoupled actuator--spring Sim2Real framework designed to address these challenges by integrating high-gain actuator-space control and decoupled actuator--spring modeling.

## 🧩 How it works
In the decoupled representation, the closed-loop actuator dynamics are modeled as a second-order system with time delay, while the spring torque is computed from spring deflection using Hooke's law. The framework includes corresponding policy action and observation design to facilitate this process.

## ⚙️ Key details
An applicability assessment across three identical SEA units showed that normalized RMS differences between actuator responses under foot-contact and foot-suspended conditions ranged from 0.76% to 2.63%. Additionally, a model identified from a single SEA was reused unchanged across all three units.

## 🚀 Results
A policy trained entirely in simulation demonstrated zero-shot Sim2Real transfer on a 3-DoF single-legged robot equipped with low-stiffness SEAs. The robot maintained continuous hopping throughout all three 5-second hardware trials, with mean flight times of 151, 153, and 156 ms. In contrast, an ideal-actuator ablation that neglected the identified closed-loop actuator dynamics failed to maintain continuous hopping throughout any of the three 5-second hardware trials.

#Robotics #ReinforcementLearning #Sim2Real #LeggedRobots #Actuators

---

*Source: [DAS-Sim2Real: A Decoupled Actuator--Spring Sim2Real Framework for Reinforcement Learning with High-Reduction-Ratio, Low-Stiffness Series Elastic Actuators](https://arxiv.org/abs/2612.28140v1)*
