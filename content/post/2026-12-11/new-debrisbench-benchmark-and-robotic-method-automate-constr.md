---
title: "New DebrisBench Benchmark and Robotic Method Automate Construction Waste Sorting"
slug: "new-debrisbench-benchmark-and-robotic-method-automate-construction-waste-sorting"
description: "Researchers have proposed DebrisBench, a new benchmark designed to evaluate robotic sorting and grasping of construction and demolition debris, alongside a new method to improve sorting performance..."
date: 2026-12-11T18:15:43+05:30
tags: [Robotics, ComputerVision, DebrisBench, Automation]
categories: ["AI", "Robotics", "Computer Vision", "Machine Learning"]
author: "Shoubhik Banerjee"
draft: false
---

# New DebrisBench Benchmark and Robotic Method Automate Construction Waste Sorting

Researchers have proposed DebrisBench, a new benchmark designed to evaluate robotic sorting and grasping of construction and demolition debris, alongside a new method to improve sorting performance on irregular heaps. While most sorting robots operate on conveyor belts in recycling plants, off-the-shelf grasp planners and vision-language models are rarely evaluated on debris heaps. DebrisBench bridges this knowledge gap.

## 🔍 Overview of DebrisBench

DebrisBench measures robotic capabilities across three specific areas:
*   **Grasping**: Evaluates the grasping of tabletop-scale debris in 1,400 held-out simulated scenes.
*   **Recognition**: Evaluates recognition performance using real photographs.
*   **Sorting**: Evaluates sorting by injecting measured recognition errors into simulation.

## 📊 Benchmark Findings

Initial evaluations on DebrisBench highlight the difficulties of sorting irregular debris heaps:
*   **Vision-Language Models**: Zero-shot vision-language models reach at most 77.5% accuracy on single pieces and 66.4% when sorting piles.
*   **Standard Grasp Planners**: Planners trained on household objects clear at most 69.6% of the debris, while geometric planners clear at most 88.1%. A top-down grasp oracle clears 96.8%.

## 🧩 How it Works

To overcome these limitations, the researchers proposed a method that enhances a depth-only planner with the following features:
*   **Memory of Failed Attempts**: Gives the planner a memory of its failed attempts.
*   **Success Prediction Network**: Employs a network trained in simulation to predict which grasps are likely to succeed.
*   **Parameter Inference**: Allows the system to infer its pad friction and hand-eye calibration error from its own grasps.

## ⚙️ Key Details and Results

The proposed method demonstrated substantial improvements in testing:
*   **Clearance Rate Upgrades**: Incorporating memory raised the clearance rate from 84.8% to 94.3%, and adding the success prediction network raised it to 95.6%.
*   **High Success Rate**: When configured to reject grasps likely to fail, the method clears 90.9% of the debris with a 98% grasp success rate.
*   **Environmental Robustness**: Under combined challenging conditions—including dust, miscalibration, an uneven floor, and non-convex pieces—inferring both friction and calibration error raised the success rate of accepted grasps from 65% to 92%.
*   **Real-Arm Validation**: Tested on a real Franka Research 3 arm, the proposed method successfully cleared 83 of 84 pieces of debris.

#Robotics #ComputerVision #DebrisBench #Automation

---

*Source: [DebrisBench: Evaluating and Improving Robotic Grasping and Sorting of Construction and Demolition Waste](https://arxiv.org/abs/2612.16100v1)*
