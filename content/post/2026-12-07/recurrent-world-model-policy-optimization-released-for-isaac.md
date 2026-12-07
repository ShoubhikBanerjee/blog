---
title: "Recurrent World Model Policy Optimization Released for Isaac Lab 3.1"
slug: "recurrent-world-model-policy-optimization-released-for-isaac-lab-3-1"
description: "A new version of the Recurrent World Model project, `rsl_rl_rwm`, was released as v2.0 for Isaac Lab 3.1 and RSL-RL 6. This update introduces a two-phase training methodology where a recurrent world..."
date: 2026-12-07T06:09:31+05:30
tags: [Robotics, ReinforcementLearning, IsaacLab, WorldModels, PPO]
categories: ["AI", "Machine Learning", "Robotics", "Reinforcement Learning", "Sim-to-Real"]
image: "https://avatars.githubusercontent.com/u/20533298?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Recurrent World Model Policy Optimization Released for Isaac Lab 3.1

A new version of the Recurrent World Model project, `rsl_rl_rwm`, was released as v2.0 for Isaac Lab 3.1 and RSL-RL 6. This update introduces a two-phase training methodology where a recurrent world model learns robot dynamics, and the policy is optimized using both simulated and imagined rollouts.

## 🔍 Overview

- **v2.0 Release**: Released on 2026-12-07 for Isaac Lab 3.1 and RSL-RL 6.
- **Legacy Support**: The version for Isaac Lab 2.2 is tagged v1.0 and remains available on the `legacy` branch.
- **Core Components**: The learning algorithm (`MBPOPPO` and `RecurrentDynamics`) is maintained in `rsl_rl_rwm`, a fork of RSL-RL.
- **Robot Support**: The project registers three tasks per robot, specifically for ANYmal D (`AnymalD`) and Unitree G1 (`G1`).

## 🧩 How it works

The methodology is divided into two distinct phases, transitioning from simulator-dependent training to imagination-based optimization.

### Phase 1: World Model

- **Scale**: 4096 simulated robots run on flat terrain.
- **Training**: The policy is trained with plain PPO on simulator rollouts.
- **Model Fitting**: The world model is fitted to the experience gathered during this phase.
- **Baseline**: This phase corresponds to the `MBPO-PPO` variant where the policy is optimized on a mix of real and imagined rollouts.

### Phase 2: Imagination

- **Scale**: Only 10 simulated robots are used (`scene.num_envs = 10` in `AnymalDFlatImaginationEnvCfg`).
- **Training**: The policy is trained from scratch on rollouts imagined by the world model.
- **Data Source**: The world model keeps being updated on the experience of these few simulated robots, while the replay buffer retains all simulator experience from the run.
- **Uncertainty Penalty**: In the `MOPO-PPO` variant, imagined rewards are penalized using the epistemic uncertainty of a world model ensemble, allowing the policy to be optimized from a fixed dataset without further interaction.
- **Continuation**: Phase 2 takes the world model from a Phase 1 checkpoint, such as the provided `world_model.pt`.

## ⚙️ Key details

- **Backend**: The default environment uses the Newton backend and does not install Isaac Sim.
- **Isaac Lab Tasks**: The tasks utilize the robot, rewards, commands, and events from Isaac Lab's `Isaac-Velocity-Flat-AnymalD` unchanged.
- **Optional Extras**: The project forwards every optional extra of Isaac Lab (e.g., `uv run --extra isaacsim ...` for PhysX).
- **Data Storage**: Datasets and provided checkpoints are stored with Git LFS and can be fetched using `git lfs pull`.
- **Configuration**: Commands for Unitree G1 require replacing `AnymalD` with `G1` and `anymal_d` with `g1`.

## 🚀 Availability

The project is available for use with specific robot configurations, where users can select between ANYmal D and Unitree G1 environments. The default command structure uses the ANYmal D robot unless explicitly modified.

#Robotics #ReinforcementLearning #IsaacLab #WorldModels #PPO

---

*Source: [leggedrobotics/robotic_world_model](https://github.com/leggedrobotics/robotic_world_model)*
