---
title: "SimpleMemVLA Accepted at ICLR 2027 with Real-Robot Memory Tasks"
slug: "simplememvla-accepted-at-iclr-2027-with-real-robot-memory-tasks"
description: "A new development for vision-language-action models, SimpleMemVLA, has been accepted at ICLR 2027. This work introduces native-video memory using timestamped visual history and exact streaming..."
date: 2026-12-23T18:08:20+05:30
tags: [ICLR, VLA, Robotics, Memory, arXiv]
categories: ["AI", "Machine Learning", "Robotics", "Computer Vision", "Research"]
image: "https://avatars.githubusercontent.com/u/89920203?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# SimpleMemVLA Accepted at ICLR 2027 with Real-Robot Memory Tasks

A new development for vision-language-action models, SimpleMemVLA, has been accepted at ICLR 2027. This work introduces native-video memory using timestamped visual history and exact streaming inference specifically for long-horizon robot manipulation.

## 🔍 Overview
*   **Paper:** "A Simple but Effective Native-Video Memory for Vision-Language-Action Models"
*   **Venue:** Accepted at ICLR 2027
*   **Preprint:** arXiv:2609.05533 (PDF)

## 🧩 How it works
*   **Core mechanism:** The model uses native-video memory, processing timestamped visual history to handle long-horizon tasks.
*   **Inference:** It relies on exact streaming inference during operation.

## ⚙️ Key details
Real-robot deployment was tested on a dual-arm robot across two specific memory tasks:

| Task Description | Success Rate | Total Trials |
| :--- | :--- | :--- |
| Cover Blocks | 58.3% | 35/60 |
| Put Back Block | 70.0% | 28/40 |

*   **Cover Blocks:** Lids must be removed in the order red, green, blue, despite all looking identical. The model was fine-tuned on 180 real-robot demonstrations.
*   **Put Back Block:** The block must return to its specific starting mat among four empty and identical mats. The model was fine-tuned on 308 real-robot demonstrations.
*   **Testing protocol:** Over 10 autonomous trials were conducted per initial position.

## 🚀 Availability
*   **Leaderboard:** Listed on the third-party RoboDojo-Sim leaderboard, ranking 5th of 48 on the Memory dimension and 12th on the overall average.
*   **Initial Release:** Includes the paper, full training and closed-loop evaluation code for five benchmarks, LeRobot-v3 datasets, and one released checkpoint per suite.
*   **Verification:** All rollouts have been published for inspection.

#ICLR #VLA #Robotics #Memory #arXiv

---

*Source: [OpenBMB/SimpleMemVLA](https://github.com/OpenBMB/SimpleMemVLA)*
