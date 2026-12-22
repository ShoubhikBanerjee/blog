---
title: "Narwhal Disaggregated Inference Framework Introduces Dynamic GPU Role Switching"
slug: "narwhal-disaggregated-inference-framework-introduces-dynamic-gpu-role-switching"
description: "Narwhal is a disaggregated inference framework for large language models that features adaptive LLM inference serving with dynamic prefill and decode disaggregation. Because long prompts need more..."
date: 2026-12-22T12:07:54+05:30
tags: [Narwhal, LLM, Inference, vLLM, llamacpp]
categories: ["AI", "Artificial Intelligence", "Machine Learning", "Software Engineering"]
image: "https://avatars.githubusercontent.com/u/370535877?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Narwhal Disaggregated Inference Framework Introduces Dynamic GPU Role Switching

Narwhal is a disaggregated inference framework for large language models that features adaptive LLM inference serving with dynamic prefill and decode disaggregation. Because long prompts need more prefill capacity and long replies need more decode capacity, Narwhal switches GPU engines between prefill and decode roles as traffic shifts, all without reloading model weights.

## 🔍 Overview
- Disaggregated inference framework for large language models.
- Adaptive LLM inference serving with dynamic prefill/decode disaggregation.
- Can run on a single GPU or across multiple hosts.
- Supports vLLM, SGLang, TensorRT-LLM, and llama.cpp.

## 🧩 How it works
- Reassigns prefill and decode roles across a GPU fleet, utilizing NIXL key-value (KV) transfer between them.
- Switches engines between prefill and decode without reloading model weights as traffic shifts.
- Serves completion and chat requests, streamed or buffered, with latency-aware admission.
- Features failover to a warm-standby router, readmits engines using their live process generation, and adds or removes engines without a restart.

## ⚙️ Key details
- Compatibility: Works with vLLM, SGLang, TensorRT-LLM, and llama.cpp.
- Environment requirements: Runs on Linux, WSL2, or an Apple silicon Mac with Python 3.11 or newer.
- Evaluation: Narwhal v0.1.0 was evaluated alongside Dynamo Planner and Ray Serve LLM on identical six-engine hardware under rapidly changing workloads.
- Performance metric: Measured by the share of offered requests that met the SLO with prefix caching on, maintaining a first token within 2.1 s and at most 45 ms per output token.

## 🚀 Availability
- The `demo` command downloads the engine and a model under 1 billion parameters (0.3 GB on the CPU, 1.0 GB with CUDA 12).
- Starts four llama.cpp engines and a router, sends long replies for 30 seconds, then sends long prompts for 30 seconds.
- The live view demonstrates engines switching roles as workloads shift.
- `--delete` removes `runs/dev` and its logs.
- Installed templates are available to run vLLM, SGLang, or TensorRT-LLM engines on one NVIDIA GPU instead.

#Narwhal #LLM #Inference #vLLM #llama.cpp

---

*Source: [narwhal-inference/Narwhal](https://github.com/narwhal-inference/Narwhal)*
