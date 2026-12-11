---
title: "mmGrasp Robotic System Retrieves Fully Occluded Objects Using mmWave Radar"
slug: "mmgrasp-robotic-system-retrieves-fully-occluded-objects-using-mmwave-radar"
description: "Researchers have developed mmGrasp, a robotic system that utilizes a commercial off-the-shelf millimeter-wave (mmWave) radar to see through occlusions and retrieve fully occluded objects."
date: 2026-12-11T22:18:39+05:30
tags: [Robotics, mmWaveRadar, ComputerVision, Automation]
categories: ["AI", "Robotics", "Computer Vision", "Artificial Intelligence"]
author: "Shoubhik Banerjee"
draft: false
---

# mmGrasp Robotic System Retrieves Fully Occluded Objects Using mmWave Radar

Researchers have developed mmGrasp, a robotic system that utilizes a commercial off-the-shelf millimeter-wave (mmWave) radar to see through occlusions and retrieve fully occluded objects.

## 🔍 Overview
While robots are expected to retrieve and manipulate items in fully occluded or cluttered settings like warehouses, manufacturing plants, and homes, today's robots mainly perceive their surroundings with cameras, which are limited to the line of sight. mmGrasp addresses this limitation by demonstrating that mmWave radar can guide both robot perception and manipulation, allowing robots to operate effectively where cameras fall short.

## 🧩 How it works
The mmGrasp system introduces two key robotic primitives to enable perception and grasping through occlusions:

| Primitive | Function |
| :--- | :--- |
| **RL-Scan** | Learns where to acquire mmWave measurements of a target whose location and appearance are unknown, perceiving it at high resolution through occlusions without a time-consuming full scan. |
| **OccGrasp** | Converts the through-occlusion mmWave image into grasp candidates and validates them in a physics simulator before execution. |

## ⚙️ Key details
The system's capabilities were demonstrated in real-world evaluations:
- **Hardware setup**: The prototype is built on a Franka arm with a wrist-mounted radar.
- **Success rate**: The system successfully retrieved fully occluded objects in 98 out of 110 real-world trials.
- **Efficiency**: mmGrasp matches the performance of a full scan while halving the scanning time.

#Robotics #mmWaveRadar #ComputerVision #Automation

---

*Source: [Efficient mmWave Perception for Through-Occlusion Robotic Retrieval](https://arxiv.org/abs/2612.16163v1)*
