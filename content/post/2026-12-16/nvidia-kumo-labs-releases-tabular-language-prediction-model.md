---
title: "NVIDIA Kumo-Labs Releases Tabular Language Prediction Model"
slug: "nvidia-kumo-labs-releases-tabular-language-prediction-model"
description: "NVIDIA Kumo-Labs has released the Tabular Language Prediction (TLP) model, a multimodal large language model designed to perform predictions on tabular data."
date: 2026-12-16T22:11:09+05:30
tags: [NVIDIA, AI, MachineLearning, TabularData]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Data Science"]
image: "https://cdn-uploads.huggingface.co/production/uploads/6a3a5406ee74945e9f5fa547/u9vCeCzVpPfYz-xp9lgbe.png"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Kumo-Labs Releases Tabular Language Prediction Model

NVIDIA Kumo-Labs has released the Tabular Language Prediction (TLP) model, a multimodal large language model designed to perform predictions on tabular data.

## 🔍 Overview
While much of the world's operational data, such as orders, payments, and patient records, exists in tables, large language models (LLMs) often struggle to reason over large-scale datasets. Traditional methods like 'textifying' rows can consume excessive context window space and obscure structure. Kumo-Labs TLP addresses these limitations by treating tables as a distinct input modality.

## 🧩 How it works
Inspired by vision-language models like LLaVA, the model architecture utilizes the following components:

* **NVIDIA KumoTabular**: A tabular foundation model (TFM) encoder used for tabular data.
* **NVIDIA Nemotron 3 Nano**: The LLM component.
* **Projector**: A small, trained component that maps the TFM's representation of the query into the LLM's token embedding space as a handful of tokens.

By mapping table data into a fixed number of tokens, the system can process tables that are too large to serialize. For example, a 71,000-row table that would normally require 21 million tokens can be processed within the model's context constraints.

## ⚙️ Key details

| Component | Function |
| :--- | :--- |
| Training Data | Synthetic data based on WorldSCM (World-knowledge-aware Structural Causal Models) |
| Training Method | Fine-tuned with LoRA for TFM and LLM; projectors trained in full |
| Prompting | Uses soft prompt tokens shared across tables |
| Output | A single letter, where probabilities over letters become class probabilities |

## 🚀 Availability
Kumo-Labs TLP is part of the NVIDIA Kumo Structured model collection and is available via an open-source library under the OpenMDW-1.1 license for commercial use. The model is accessible on Hugging Face, with code hosted on GitHub.

#NVIDIA #AI #MachineLearning #TabularData

---

*Source: [NVIDIA Kumo-Labs Tabular Language Prediction Model Brings Tabular In-Context Learning to LLMs](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model)*
