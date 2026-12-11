---
title: "NVIDIA Introduces Halos SAFE Safety Evaluation Framework for Autonomous Vehicle Validation"
slug: "nvidia-introduces-halos-safe-safety-evaluation-framework-for-autonomous-vehicle-validation"
description: "NVIDIA has introduced Halos SAFE, a safety evaluation framework that leverages simulation-based NCAP, DCAS, and SOTIF test suites to accelerate autonomous vehicle (AV) validation. Built to address..."
date: 2026-12-11T06:13:09+05:30
tags: [NVIDIA, AutonomousVehicles, AISafety, Alpamayo, Simulation]
categories: ["AI", "Autonomous Vehicles", "AI Safety", "Simulation", "Machine Learning"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/halos-safe.gif"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Introduces Halos SAFE Safety Evaluation Framework for Autonomous Vehicle Validation

NVIDIA has introduced Halos SAFE, a safety evaluation framework that leverages simulation-based NCAP, DCAS, and SOTIF test suites to accelerate autonomous vehicle (AV) validation. Built to address the challenges of driving policy evaluation, Halos SAFE uses models, datasets, and simulation tools from the NVIDIA Alpamayo Open Platform to help developers test, triage, and analyze driving policies.

## 🧩 How it works

Halos SAFE is comprised of three core components:

| Component | Description |
|---|---|
| Halos Scenario Transfer | A simulation workflow that transfers hazardous interactions captured in real-world dashcam footage from sources including Empiric Earth into neural reconstructions of routine driving logs. |
| Halos Safety Reasoner | A vision-language model (VLM) that analyzes simulation videos and logs to explain potentially unsafe behavior. |
| Halos Data Science | A statistical workflow that combines limited measurements from the policy under test with existing results from other policies or regions and lower-cost simulation measurements. |

## ⚙️ Key details

The framework can be used to evaluate a driving policy—using NVIDIA Alpamayo 2 Edge as the primary end-to-end driving policy under test and Qwen-Drive-1.0 as the comparison policy—through the following steps:

* **Stress-test driving policies with Halos Scenario Transfer:** This workflow combines a video diffusion model built on Cosmos 3 with an agentic workflow that edits simulation assets to transfer a hazardous cut-in captured in dashcam footage into an original reconstructed scene. This variant is provided as USDZ simulation assets from the NVIDIA Physical AI NuRec Dataset. Running the policy in the closed-loop NVIDIA AlpaSim simulator on both the original scene and the cut-in variant helps uncover failures that nominal testing may miss.
* **Triage driving behavior with Halos Safety Reasoner:** Analyze the resulting rollouts in closed-loop simulations to identify risky behavior that collision metrics can miss, using the VLM's reasoning traces to prioritize events for human review.
* **Estimate policy performance with Halos Data Science:** Combine limited policy tests with lower-cost simulation and validation data from earlier policies or other regions to obtain tighter confidence bounds on performance estimates.

## 🚀 Availability

The examples use models, datasets, and simulation tools from the NVIDIA Alpamayo Open Platform, including recorded driving data from the NVIDIA Physical AI Open Datasets. These components will also be integrated into future safety-certified Halos SAFE products for L2++, L3, and L4 systems.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/alpamayo-2-edge-rollouts-nominal-cut-in-avs.gif)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/halos-safety-reasoner-front-camera-video-avs.gif)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/halos-data-science-policy-performance-estimates.webp)

#NVIDIA #AutonomousVehicles #AISafety #Alpamayo #Simulation

---

*Source: [How to Evaluate Autonomous Vehicle Behavior and Safety Performance with NVIDIA Halos SAFE | NVIDIA Technical Blog](https://developer.nvidia.com/blog/how-to-evaluate-autonomous-vehicle-behavior-and-safety-performance-with-nvidia-halos-safe/)*
