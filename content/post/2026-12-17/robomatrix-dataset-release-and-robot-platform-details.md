---
title: "RoboMatrix Dataset Release and Robot Platform Details"
slug: "robomatrix-dataset-release-and-robot-platform-details"
description: "A new supervised fine-tuning dataset for robot learning and a platform configuration have been released."
date: 2026-12-17T22:13:15+05:30
tags: [RoboMatrix, Robotics, AI, ROS2, Dataset]
categories: ["AI", "Robotics", "Machine Learning", "Computer Vision", "Software Development"]
image: "https://avatars.githubusercontent.com/u/189966770?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# RoboMatrix Dataset Release and Robot Platform Details

A new supervised fine-tuning dataset for robot learning and a platform configuration have been released.

## 🔍 Overview

- Release of RoboMatrix supervised fine-tuning (SFT) dataset containing 1,500 high-quality human-annotated demonstration videos.
- Hardware platform consists of DJI’s RoboMaster Engineering Robot (EP) and Warrior Robot (S1).
- Common components: mobile chassis, monocular RGB camera, audio module, controller.
- Unique components: target shooting on S1, target grasping on EP.

## ⚙️ Key Details

- EP robot modified by mounting the camera above the robot to keep its viewpoint fixed relative to the arm.
- Controller used for teleoperation: BEITONG ASURA 2PRO+ GAMEPAD NEARLINK VERSION.
- Developed on ROS2 framework with Ubuntu 20.04; tested successfully on Ubuntu 22.04 (ROS2 Humble).

## 🚀 Availability

- To connect the robots: download RoboMaster official APP, follow instructions to connect to WiFi (WiFi5 only), and connect computer to same WiFi.

### Robot Model Capabilities

| Robot | Unique Capability |
|-------|-------------------|
| Engineering Robot (EP) | Target grasping |
| Warrior Robot (S1) | Target shooting |

#RoboMatrix #Robotics #AI #ROS2 #Dataset

---

*Source: [Robo-Matrix/RoboMatrix](https://github.com/Robo-Matrix/RoboMatrix)*
