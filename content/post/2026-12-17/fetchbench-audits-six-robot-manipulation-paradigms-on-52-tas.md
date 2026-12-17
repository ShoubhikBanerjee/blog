---
title: "FetchBench++ audits six robot manipulation paradigms on 52 tasks"
slug: "fetchbench-audits-six-robot-manipulation-paradigms-on-52-tasks"
description: "A new audit, FetchBench, evaluates how reliably robots can retrieve objects from cluttered shelves, drawers, and deep bins without collisions. The study audits six manipulation paradigms across 52..."
date: 2026-12-17T22:13:15+05:30
tags: [Robotics, Manipulation, FetchBench, AI, Benchmarks]
categories: ["AI", "Robotics", "Computer Vision", "AI Agents", "Benchmarks"]
author: "Shoubhik Banerjee"
draft: false
---

# FetchBench++ audits six robot manipulation paradigms on 52 tasks

## 🔍 Overview

A new audit, FetchBench, evaluates how reliably robots can retrieve objects from cluttered shelves, drawers, and deep bins without collisions. The study audits six manipulation paradigms across 52 tasks, conducted in 74 runs, including 64 open-source runs on NVIDIA GeForce RTX 4090 GPUs and 10 local runs using computer-use agents powered by two cloud model families. The evaluation measures strictly collision-free retrieval (StrictCF) using exact triangle-mesh checks with the FCL library.

## ⚙️ Key Details

The study compares various pipelines and models under different conditions, such as partial point clouds versus oracle grasps, and exact meshes versus partial data:

- **Modular Pipelines:** With partial point clouds and no ground-truth grasps, the best open-source modular pipeline (GraspGen + VAMP RRT-Connect) solves 21.2% of tasks. Given oracle grasps, OMPL RRT-Connect leads on exact meshes at 63.5%.
- **Planners:** On partial point clouds, Neural MP (30.8%), OMPL (28.8%), and VAMP (26.9%) differ by at most two tasks.
- **Grasp Generation:** With OMPL held fixed, VN-EdgeGraspNet leads 6-DoF grasp generation on exact meshes (48.1%) and ties EdgeGraspNet on partial point clouds (17.3%).
- **Detectors:** Under occlusion, three GraspNet-1Billion detectors score between 7.7% and 13.5%.
- **Vision-Language-Action Models:** Three zero-shot vision-language-action models score 0.0%, while Fast-RUA-4B and Fast-RUA-9B each reach 15.4% when used with VAMP.
- **Computer-Use Agents:** Agents relying solely on Cartesian GUI clicks achieve 0.0% to 3.8% and solve none of the 22 shelf tasks. Adding depth-based pregrasp poses, lateral alignment, and VAMP planning raises gpt-6.3-astra's StrictCF score from 3.8% to 25.0% via Codex CLI. With streaming Freefall, the same model scores 42.3% under the original protocol but only 13.5% under StrictCF, a gap of 28.8 percentage points.
- **Reasoning Impact:** DeepSeek-V4.1-Flash reaches 9.6% StrictCF with maximum reasoning and no time cap, versus 0.0% with low reasoning and a 300-second cap.

## 🚀 Availability

The developers released FetchBench++, a drop-free 35 N MuJoCo evaluation stack, along with a signed public leaderboard.

#Robotics #Manipulation #FetchBench #AI #Benchmarks

---

*Source: [Where Does Cluttered Manipulation Stand? A Six-Paradigm SOTA Audit on FetchBench++](https://arxiv.org/abs/2612.25782v1)*
