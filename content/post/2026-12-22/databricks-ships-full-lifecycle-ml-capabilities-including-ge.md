---
title: "Databricks ships full lifecycle ML capabilities including Genie Code and AI Runtime"
slug: "databricks-ships-full-lifecycle-ml-capabilities-including-genie-code-and-ai-runtime"
description: "In 2026, Databricks shipped capabilities across the entire model lifecycle, integrating coding agents, serverless GPU training, managed feature pipelines, and low-latency model serving into a single..."
date: 2026-12-22T12:07:54+05:30
tags: [Databricks, MachineLearning, AIAgents, DataOps, ModelServing]
categories: ["AI", "Machine Learning", "Data Management", "AI Infrastructure", "Agentic AI"]
image: "https://www.databricks.com/sites/default/files/2026-12/2026-12-HolidAIs-Year-in-ML-Recap-OG-1200x628-2x.png"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks ships full lifecycle ML capabilities including Genie Code and AI Runtime

In 2026, Databricks shipped capabilities across the entire model lifecycle, integrating coding agents, serverless GPU training, managed feature pipelines, and low-latency model serving into a single platform.

## 🧩 How it works

The new stack is designed to streamline the machine learning workflow through several integrated components:

- **Genie Code**: An agentic coding partner that understands governed data in Unity Catalog, follows ML best practices (such as handling class imbalance and avoiding leakage), and manages workflows from data exploration to training and deployment.
- **AI Runtime**: Provides serverless, on-demand NVIDIA GPUs with fast startup, multi-node distributed training, and compatibility with the NVIDIA software ecosystem.
- **Feature Views**: Allows teams to define a feature once and reuse that definition for historical training, batch inference, and real-time inference.
- **Model Serving**: Delivers low-latency model serving with sub-second p99 freshness for real-time applications.

| Component | Key Capability | 
|-----------|----------------|
| Genie Code | Agentic coding partner with built-in ML expertise |
| AI Runtime | Serverless, on-demand NVIDIA GPUs within governance perimeter |
| Feature Views | Single definition for training, batch, and real-time inference |
| Model Serving | Sub-second p99 latency for live predictions |

## ⚙️ Key details

- AI Runtime operates inside the Databricks and Unity Catalog governance perimeter, ensuring training data never leaves the platform.
- Streaming features reach 200 ms end-to-end p99 freshness, supporting use cases like fraud detection and real-time personalization.
- Superhuman moved a custom grammar-correction LLM to Databricks Model Serving, achieving more than 200K QPS with sub-second p99 latency and a 60% improvement in per-GPU throughput.
- Customers including AT&T, Robinhood, FactSet, Flo Health, TinyFish, and Tubi use AI Runtime to train and ship deep learning models.
- Skyscanner uses Feature Views to cut feature code and focus on improving recommendations.

## 🚀 Availability

- **Genie Code**: Launched at Data + AI Summit with a new CLI, custom Docker support, and multi-node training; made generally available in October.
- **Feature Views**: Introduced at Data + AI Summit alongside on-demand features that run Python logic at inference time.
- **Online Feature Store**: Powered by Lakebase and works with Custom Model Serving to form a managed stack for real-time ML.

#Databricks #MachineLearning #AIAgents #DataOps #ModelServing

---

*Source: [Production ML for the agentic era: 2026 in review](https://www.databricks.com/blog/production-ml-agentic-era-2026-review)*
