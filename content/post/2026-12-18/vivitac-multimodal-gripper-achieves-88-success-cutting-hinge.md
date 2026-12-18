---
title: "ViViTac Multimodal Gripper Achieves 88% Success Cutting Hinged Tools"
slug: "vivitac-multimodal-gripper-achieves-88-success-cutting-hinged-tools"
description: "Researchers have introduced ViViTac, a linear-drive multimodal gripper designed to operate unfixtured hinged tools like scissors and pliers by driving rotating handles while tracking tool geometry..."
date: 2026-12-18T18:32:31+05:30
tags: [RoboticGrippers, MultimodalSensing, HapticFeedback, Automation, ToolManipulation]
categories: ["AI", "Robotics", "Computer Vision", "Sensors", "Automation"]
author: "Shoubhik Banerjee"
draft: false
---

# ViViTac Multimodal Gripper Achieves 88% Success Cutting Hinged Tools

Researchers have introduced ViViTac, a linear-drive multimodal gripper designed to operate unfixtured hinged tools like scissors and pliers by driving rotating handles while tracking tool geometry and stroke progress.

## 🧩 How it works
ViViTac actuates tools through compliant fork slots and senses them inside its fingers using a combination of visual and tactile inputs. Reflective films split each camera frame into two tactile pad views and one visual view, while a PCB-mounted microphone records structure-borne vibration. 

* After pickup, paired visual views identify the tool.
* Tactile probing estimates handle length to establish a planar hinge model.
* During closure, vibration sensing detects the cut event to stop the stroke and set the next advance and turning center.

## 📊 Key metrics
Across five scissors, the system achieved 98.1% test identification accuracy and a 1.11 mm mean absolute error in handle length. It recorded 69 out of 70 cut detections with 0 out of 80 false triggers.

| Configuration | Success Rate |
| :--- | :--- |
| Full ViViTac (Vision + Tactile + Vibration) | 88% |
| Without vision, tactile probing, or vibration | At most 18% |

## 💡 Generalization
The system demonstrated robustness across different tool types. Handle-length error measured 2.55 mm across nine unseen tools. Furthermore, the same grasp and rotation law used for scissors successfully drove straight-handled pliers to unscrew a nut, indicating the underlying control logic is applicable to various hinged implements.

#RoboticGrippers #MultimodalSensing #HapticFeedback #Automation #ToolManipulation

---

*Source: [ViViTac: A Gripper with Vision, Vibration, and Tactile Sensing for Operating Hinged Tools](https://arxiv.org/abs/2612.28134v1)*
