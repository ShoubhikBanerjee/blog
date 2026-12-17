---
title: "Tactile shear-lag detector distinguishes local slip from grasp failure in simulation"
slug: "tactile-shear-lag-detector-distinguishes-local-slip-from-grasp-failure-in-simulation"
description: "Fingertip tactile sensors can detect local slip before a grasp fails, but local slip can also occur during successful grasps. A new study distinguishes these two phenomena using a heuristic tactile..."
date: 2026-12-17T22:13:15+05:30
tags: [Robotics, TactileSensing, Simulation, GraspControl, MuJoCo]
categories: ["AI", "Robotics", "Sim-to-Real", "Machine Learning", "Control Systems"]
author: "Shoubhik Banerjee"
draft: false
---

# Tactile shear-lag detector distinguishes local slip from grasp failure in simulation

Fingertip tactile sensors can detect local slip before a grasp fails, but local slip can also occur during successful grasps. A new study distinguishes these two phenomena using a heuristic tactile shear-lag detector across a large simulated dataset.

## 🔍 Overview
The research investigates the distinction between local slip in failed grasps versus successful ones. The study was conducted using 2,800 simulated MuJoCo episodes, covering five different grippers and seven manipulation tasks. All experiments were performed in simulation.

## 🧩 How it works
The system utilizes a heuristic tactile shear-lag detector to identify slip. When combined with tactile-wrist concatenation, the method evaluates failures on held-out Stribeck test episodes. The approach also explores control strategies for rescue slips, including a bounded proportional reflex and cost-aware PPO.

## ⚙️ Key details
- **Detection Accuracy**: The shear-lag detector achieved an AUROC of 0.978 against zero-slip holds. When all held grasps are included, the AUROC drops to 0.640.
- **Failure Warning Times**: At a 5% target false-positive rate, tactile-wrist concatenation catches 53.4% of failures with a median warning of 58.0 ms. FiLM fusion catches 51.7% of failures with a median warning of 75.0 ms.
- **Reflex Performance**: A bounded proportional reflex rescues 41.3% of feasible slips without crushing, compared to 38.7% for cost-aware PPO.
- **PPO Effects**: PPO reduces slip crush from 26.7% to 24.0% and decreases excess grip impulse from 0.82 N s to 0.69 N s.

## 💡 Why it matters
A separate 60-episode 3D simulation demonstrates a similar evaluation gap and illustrates bounded reflex control. However, this simulation does not establish the transfer of the trained 1-DoF PPO policy.

#Robotics #TactileSensing #Simulation #GraspControl #MuJoCo

---

*Source: [Separating Benign Micro-Slip from Grasp Failure: Cross-Gripper FiLM Tactile-Wrist Fusion and Cost-Aware Reflex Control under Stribeck Contact](https://arxiv.org/abs/2612.25707v1)*
