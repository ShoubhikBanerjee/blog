---
title: "Live Imitation Algorithm Speeds Up Robot Manipulation Learning Without Offline Data"
slug: "live-imitation-algorithm-speeds-up-robot-manipulation-learning-without-offline-data"
description: "Researchers have introduced an algorithm called live imitation that improves both the time and sample efficiency of robot policy learning. The approach allows robots to learn new manipulation tasks..."
date: 2026-12-11T22:18:39+05:30
tags: [Robotics, MachineLearning, ImitationLearning, ReinforcementLearning, AI]
categories: ["AI", "Robotics", "Machine Learning", "Artificial Intelligence"]
author: "Shoubhik Banerjee"
draft: false
---

# Live Imitation Algorithm Speeds Up Robot Manipulation Learning Without Offline Data

Researchers have introduced an algorithm called live imitation that improves both the time and sample efficiency of robot policy learning. The approach allows robots to learn new manipulation tasks efficiently from a randomly initialized policy without requiring offline demonstration collection or pretraining.

## 🔍 Overview

Learning a reliable policy for a new manipulation task typically takes hours or days of wall-clock time. Prior research focused primarily on sample efficiency rather than time efficiency, often relying on offline demonstrations combined with online human interventions and experience using imitation or reinforcement learning (RL). Live imitation offers a simpler alternative that improves both time and sample efficiency compared to these prior approaches.

## 🧩 How it works

The core principle of live imitation is to update the robot policy as quickly as possible. Key aspects of the methodology include:

- Performing gradient steps concurrently with intervention collection.
- Deploying the latest weights at every policy query, even mid-episode.
- Starting directly from a randomly initialized policy, bypassing offline demonstration collection and pretraining.
- Using collected data to seed residual RL without offline data when precise human corrections are difficult to provide.

## ⚙️ Performance and benchmark results

Live imitation, with optional RL, was evaluated across nine real-world bimanual tasks:

- **Fast initial learning:** Reached 88% to 100% success on seven tasks within 17 to 40 minutes from robot power-on.
- **Complex tasks:** Achieved 63% to 69% success on the two hardest tasks within an hour.
- **Head-to-head timing:** On three of the four tasks compared against prior methods, it achieved high success before past methods even began online learning.
- **Accuracy improvements:** Given the same online learning time, live imitation outperformed prior human-in-the-loop imitation and RL methods by 12 to 25 percentage points using comparable or fewer online samples, despite prior methods utilizing significant offline data and training.

#Robotics #MachineLearning #ImitationLearning #ReinforcementLearning #AI

---

*Source: [Live Imitation: Robot Learning in Minutes](https://arxiv.org/abs/2612.16126v1)*
