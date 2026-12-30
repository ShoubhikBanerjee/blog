---
title: "EasyR1 Adapts veRL Framework for Vision Language Model Reinforcement Learning"
slug: "easyr1-adapts-verl-framework-for-vision-language-model-reinforcement-learning"
description: "EasyR1 is a clean fork of the veRL reinforcement learning training framework developed to support vision language models. The framework leverages the HybridEngine design and the latest vLLM SPMD mode..."
date: 2026-12-30T22:08:50+05:30
tags: [EasyR1, veRL, VisionLanguageModels, GRPO, vLLM]
categories: ["AI", "Machine Learning", "Computer Vision", "Reinforcement Learning"]
image: "https://avatars.githubusercontent.com/u/16256802?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# EasyR1 Adapts veRL Framework for Vision Language Model Reinforcement Learning

EasyR1 is a clean fork of the veRL reinforcement learning training framework developed to support vision language models. The framework leverages the HybridEngine design and the latest vLLM SPMD mode to achieve efficient and scalable training.

## ⚙️ Requirements and Environment

EasyR1 requires the following dependencies:
- Python 3.9+
- transformers>=4.54.0
- flash-attn>=2.4.3
- vllm>=0.8.3

Environments can be built using the provided Dockerfile or through the recommended pre-built Docker image (`hiyouga/verl`). Model downloads can be directed to the ModelScope hub using `USE_MODELSCOPE_HUB=1`, and alternative Hugging Face endpoints can be configured using `export HF_ENDPOINT=https://hf-mirror.com`.

## 🧩 Hardware and Training Configurations

EasyR1 supports Group Relative Policy Optimization (GRPO) across several fine-tuning precision and scale tiers:

| Training Setup | Supported GPU Memory Configurations |
|---|---|
| GRPO Full Fine-Tuning AMP | 2*24GB, 4*40GB, 8*40GB, 16*80GB, 32*80GB |
| GRPO Full Fine-Tuning BF16 | 1*24GB, 1*40GB, 4*40GB, 8*80GB, 16*80GB |
| GRPO LoRA Fine-Tuning AMP | 1*12GB, 1*24GB, 2*32GB, 2*80GB, 4*80GB |

BF16 training is enabled by passing `worker.actor.fsdp.torch_dtype=bf16` and `worker.actor.optim.strategy=adamw_bf16`. Multi-node training is initialized via Ray commands (`ray start --head --port=6379 --dashboard-host=0.0.0.0` and `ray start --address=<head_node_ip>:6379`), referencing veRL's multi-node and Ray debugger documentation. Finished checkpoint actors can be merged with `python3 scripts/model_merger.py --local_dir checkpoints/easy_r1/exp_name/global_step_1/actor`.

## 📊 Datasets and Baseline Implementations

The project references multiple training datasets hosted on Hugging Face:
- Text: `hiyouga/math12k`
- Image-text: `hiyouga/geometry3k`
- Multi-image-text: `hiyouga/journeybench-multi-image-vqa`
- Text-image mixed: `hiyouga/rl-mixed-dataset`

EasyR1 includes sample scripts for running full and LoRA GRPO training, such as `examples/qwen2_5_vl_7b_geo3k_grpo.sh` and `examples/qwen3_vl_4b_geo3k_grpo_lora.sh`, as well as SwanLab logger integration via `examples/qwen2_5_vl_7b_geo3k_swanlab.sh`. It also reproduces two baselines from the R1-V project using the Qwen2.5-VL-3B-Instruct model: CLEVR-70k-Counting for counting problems and GeoQA-8k for GeoQA tasks.

#EasyR1 #veRL #VisionLanguageModels #GRPO #vLLM

---

*Source: [hiyouga/EasyR1](https://github.com/hiyouga/EasyR1)*
