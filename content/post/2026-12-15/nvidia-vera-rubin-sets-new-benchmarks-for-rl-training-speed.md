---
title: "NVIDIA Vera Rubin Sets New Benchmarks for RL Training Speed"
slug: "nvidia-vera-rubin-sets-new-benchmarks-for-rl-training-speed"
description: "MLCommons added the Qwen3.5 397B GRPO benchmark to the MLPerf Training v6.1 suite to measure large-scale reinforcement learning performance on an agentic AI workload. Submissions using NVIDIA..."
date: 2026-12-15T18:07:40+05:30
tags: [NVIDIA, TensorRT, ReinforcementLearning, MLPerf, VeraRubin]
categories: ["AI", "Machine Learning", "Reinforcement Learning", "High-Performance Computing", "AI Agents"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/techblog_featured2_1520x855-660x370.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Vera Rubin Sets New Benchmarks for RL Training Speed

MLCommons added the Qwen3.5 397B GRPO benchmark to the MLPerf Training v6.1 suite to measure large-scale reinforcement learning performance on an agentic AI workload. Submissions using NVIDIA TensorRT LLM as the rollout engine achieved the fastest times to train on NVIDIA Vera Rubin at 56, 64, and 1,024 GPUs in the GRPO benchmark. This update examines the rollout designs behind these results, focusing on how to balance per-GPU throughput against rollout latency at each GPU scale.

## 🧩 How it works
In large-scale RL training, rollout is often the bottleneck because rollout engine throughput can determine end-to-end training time. In our 64-GPU configuration, a rollout takes about 140 seconds, with decode alone accounting for more than half of that time while tools account for only about 5%. 

The trainer pulls completed trajectories from a replay buffer while rollouts continue, and a weight refit updates the rollout engine in flight after each training step. The rollout engine must match the trainer’s pace: generating faster provides no benefit because generation waits ahead of training, while generating more slowly leaves the trainer waiting.

## ⚙️ Key details
The optimization process uses a three-step approach to select a suitable recipe, which specifies the number of rollouts in flight, the GPUs allocated to prefill and decode servers, and each server’s parallel configuration.

- **Latency Budget**: Derived from the trainer’s step time and single-rollout latency. Higher concurrency gives each rollout more time to finish, capped by a staleness age of four training steps.
- **Batch Size**: The global batch is 512 trajectories per training step; the trainer starts a step only once all 512 have been collected.
- **Goal**: Use the fewest GPUs needed to keep the trainer busy, running each GPU at the highest throughput that enables rollouts to finish within the latency budget.

These constraints make optimizing RL rollout different from optimizing inference for online serving, where decode latency dominates the training step.

## 💡 Why it matters
TensorRT LLM includes features essential for reinforcement learning workflows, such as in-flight weight updates, pausing and resuming generation, and APIs for agentic training. These capabilities are built on an opt-in Ray orchestrator, which provides flexibility for placing different types of workers. 

In MLPerf Training v6.1, our submission using NVIDIA Vera Rubin, NVIDIA NeMo RL, and TensorRT LLM achieved a time to train of 28.47 minutes at 56 accelerators—faster than the submissions using NVIDIA GB300 and NVIDIA GB200 GPUs. A Nebius submission using NeMo RL and TensorRT LLM reached 24.82 minutes at 64 GPUs.

## 🚀 Availability
The final recipes for 56, 64, and 1,024 Vera Rubin GPUs are available in submissions 6.1-0119, 6.1-0121, and 6.1-0117 on the MLPerf Training v6.1 website.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/figure-1-1.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/figure-2-1.webp)

#NVIDIA #TensorRT #ReinforcementLearning #MLPerf #VeraRubin

---

*Source: [NVIDIA TensorRT LLM Delivers Fastest MLPerf v6.1 RL Training on NVIDIA Vera Rubin | NVIDIA Technical Blog](https://developer.nvidia.com/blog/nvidia-tensorrt-llm-delivers-fastest-mlperf-v6-1-rl-training-on-nvidia-vera-rubin/)*
