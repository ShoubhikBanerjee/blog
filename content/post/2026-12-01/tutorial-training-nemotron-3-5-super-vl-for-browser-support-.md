---
title: "Tutorial: Training Nemotron 3.5 Super VL for Browser Support Workflows"
slug: "tutorial-training-nemotron-3-5-super-vl-for-browser-support-workflows"
description: "NVIDIA has released a tutorial demonstrating how to customize the Nemotron 3.5 Super VL model for computer-use agents. The process involves using NeMo Gym and NeMo RL to adapt a model to specific..."
date: 2026-12-01T22:12:08+05:30
tags: [NVIDIA, NeMo, Nemotron, ReinforcementLearning, AIAgents]
categories: ["AI", "Large Language Models", "AI Agents", "Reinforcement Learning", "Computer Vision"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/agentic-ai-tech-blog-post-training-vlm-csi-nemotron-600x338-5983241.gif"
author: "Shoubhik Banerjee"
draft: false
---

# Tutorial: Training Nemotron 3.5 Super VL for Browser Support Workflows

NVIDIA has released a tutorial demonstrating how to customize the Nemotron 3.5 Super VL model for computer-use agents. The process involves using NeMo Gym and NeMo RL to adapt a model to specific business workflows, such as navigating browser-based applications to retrieve customer data and submit forms.

## 🎯 Overview
The tutorial focuses on building an agent that completes a support-request workflow in a browser-based test application called "Support Desk Lab." The agent’s objective is to:
* Find the customer record for "Example Company."
* Create a support request for an open billing issue.
* Use the contact listed on the account, set the priority to Normal, and confirm the request was saved.

The output of this process includes a customized model artifact, a reusable environment and training configuration, and a comparison against the original model. The environment code is available in a companion repository, and the task data is found in the `support-workflow-v1` dataset.

## 🧩 How It Works
The methodology relies on reinforcement learning (RL) with verifiable rewards. The model attempts a task, the environment checks the outcome, and the training system uses the resulting reward to update the model. This post-training process changes the model’s trainable parameters to adapt its behavior, potentially making it more likely to:
* Select the correct interface element.
* Fill a form accurately.
* Recover after an action fails.

NeMo Gym provides the environment components for evaluation and training, while NeMo RL integrates with Gym for multi-step rollout collection, including GRPO workflows.

## ⚙️ Key Details
To set up the training pipeline, developers must:
* Access the starting model checkpoint.
* Prepare GPU infrastructure for training and inference.
* Use a test application that can be reset between attempts.

Before running a batch of tasks, the setup requires executing one known successful sequence of actions and one known failure to validate the harness. This includes checking that the application resets correctly and that the verifier returns expected scores. For visual tasks, developers must inspect the screenshot received by the model; if the harness resizes images, action coordinates must map back to the browser correctly, as mismatches can simulate model failure.

## 📊 Validation Strategy
To ensure the training improves the agent without overfitting, tasks are split into training, validation, and test sets. 
* **Validation Set:** Used for development decisions.
* **Test Set:** Reserved for the final comparison of the original and customized models.
* **Splitting Logic:** Related customer records or task variants are grouped so that near-duplicates do not appear on both sides of the split.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/10/Nemotron-3-5-Super-VL-e1792075881894-657x370.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/07/agentic-ai-rl-gym-660x370.png)

#NVIDIA #NeMo #Nemotron #ReinforcementLearning #AIAgents

---

*Source: [Post-Train NVIDIA Nemotron 3.5 Super VL for Specialized Computer-Use Agents | NVIDIA Technical Blog](https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/)*
