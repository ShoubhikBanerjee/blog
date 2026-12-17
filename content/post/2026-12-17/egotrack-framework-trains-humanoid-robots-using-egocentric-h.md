---
title: "EgoTrack Framework Trains Humanoid Robots Using Egocentric Human Demonstrations"
slug: "egotrack-framework-trains-humanoid-robots-using-egocentric-human-demonstrations"
description: "Researchers have developed EgoTrack, a two-stage framework for learning humanoid loco-manipulation from egocentric human demonstrations with limited teleoperation. The approach leverages a shared..."
date: 2026-12-17T22:13:15+05:30
tags: [Robotics, HumanoidRobots, EgoTrack, WorldModels]
categories: ["AI", "Robotics", "Artificial Intelligence", "Machine Learning"]
author: "Shoubhik Banerjee"
draft: false
---

# EgoTrack Framework Trains Humanoid Robots Using Egocentric Human Demonstrations

Researchers have developed EgoTrack, a two-stage framework for learning humanoid loco-manipulation from egocentric human demonstrations with limited teleoperation. The approach leverages a shared whole-body action space to connect public videos, task demonstrations recorded without a robot, and teleoperated episodes.

## 🔍 Overview
EgoTrack enables humanoid robots to learn complex movements from human-centric video sources. By utilizing a shared whole-body action space, the framework combines multiple types of training data:
* **Public Videos**: The demonstrator's arms are replaced with robot arms that follow the retargeted motion while preserving the recorded viewpoint.
* **Task Demonstrations**: Recorded without a robot.
* **Teleoperated Episodes**.

All of these elements are tied together by **EgoInfra**, which connects capture, alignment, training, and closed-loop deployment through a common episode format.

## 🧩 How it works
The EgoTrack framework operates through a two-stage pipeline:
* **Pretraining**: A 6B-parameter world action model is pretrained on 308K rendered episodes generated from public videos. This model jointly predicts both future video and motion.
* **Task Adaptation**: Tracking errors can shift a humanoid's hands and viewpoint when following a demonstration. To correct this, EgoTrack replays the retargeted motion through the deployment controller in simulation, correcting wrist and pelvis commands using iterative learning control. These corrected commands are paired with simulated body states and images reconstructed from the head-camera poses of the same rollout. The model is then adapted using these examples and a small number of teleoperated demonstrations.

## ⚙️ Key details
The framework's capabilities were tested in real-world scenarios:
* **Evaluation Platform**: Tested on a Unitree G1 humanoid robot across three real-world tasks.
* **Evaluation Method**: Performance is graded with partial credit for completing intermediate stages.
* **Results**: With the same teleoperation budget, EgoTrack achieves a mean process success rate of 63.2%, compared to 32.9% for teleoperation alone.

#Robotics #HumanoidRobots #EgoTrack #WorldModels

---

*Source: [EgoTrack: Learning Humanoid Loco-Manipulation from Human Egocentric Demonstrations](https://arxiv.org/abs/2612.25410v1)*
*Source: [World-Model-Based System Identification and Adaptive Humanoid Control](https://arxiv.org/abs/2612.25700v1)*
