---
title: "AWS adds agent-guided optimizer for ML workflows"
slug: "aws-adds-agent-guided-optimizer-for-ml-workflows"
description: "Amazon SageMaker AI now offers an optimizer, an agent-guided experience for machine learning engineers and data scientists. You describe your task and quality bar, and an AI agent proposes a plan,..."
date: 2026-12-17T22:13:15+05:30
tags: [AWS, SageMaker, MachineLearning, AIOptimization]
categories: ["AI", "Machine Learning", "AI Agents", "Cloud Services", "Model Optimization"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/07/ML-21378-part2-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS adds agent-guided optimizer for ML workflows

Amazon SageMaker AI now offers an optimizer, an agent-guided experience for machine learning engineers and data scientists. You describe your task and quality bar, and an AI agent proposes a plan, tests off-the-shelf models, and tries experiments ranging from prompt optimization to fine-tuning.

## 🔍 Overview
- The optimizer helps users deploy models that meet specific quality thresholds.
- It demonstrates capabilities on a customer intent classification use case, such as routing contact center complaints to the correct team.
- The workflow uses the Banking77 dataset, consisting of online banking queries labeled with one of 77 fine-grained intents.
- The model's job is to return exactly one of the 77 predefined labels for each query.

## 🧩 How it works
- Users start a conversation with the AI agent by describing the use case.
- After asking clarifying questions, the agent generates a step-by-step plan and creates a project.
- A project groups datasets and experiments, provides a leaderboard to rank evaluated models, and includes a Git repository storing Markdown files, scripts, and notebooks.
- The agent suggests evaluation metrics and thresholds, creating evaluators using LLM judges, custom scoring functions, or benchmark evaluators.
- Users can provide an existing dataset for the agent to analyze and reformat, or the agent can generate a synthetic dataset if none is available.
- The agent suggests off-the-shelf models from Amazon Bedrock or Amazon SageMaker JumpStart to create a baseline.
- Each model is evaluated against validation data and compared against success metrics.
- If a baseline model meets the thresholds, users can skip fine-tuning and deploy that model with monitoring in production.
- If no baseline model meets the criteria, the agent advises running a prompt optimization job, generating new prompt versions based on baseline failures.
- If prompt optimization is insufficient, the agent recommends fine-tuning techniques and runs the selected jobs.
- Fine-tuned models are evaluated against the same success criteria and added to the overall leaderboard.
- The agent identifies the highest-ranking models, checks thresholds, and deploys the chosen model to an endpoint with monitoring capabilities enabled.
- Users and the agent can return to a previous step to change earlier decisions if issues arise.

## 🚀 Availability
- The experience is available in Amazon SageMaker Studio (choose Optimize from Applications).
- It is also accessible through the SageMaker Python SDK.
- It can be used through SageMaker Agent Skills in coding agents such as Claude or Codex.

#AWS #SageMaker #MachineLearning #AIOptimization

---

*Source: [Where to split large models across GPU nodes, Part 2: Inference | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-2-inference/)*
*Source: [From baseline to best model: Customizing and hosting models with SageMaker AI optimizer | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/)*
