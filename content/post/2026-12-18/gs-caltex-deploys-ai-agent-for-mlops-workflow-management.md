---
title: "GS Caltex deploys AI agent for MLOps workflow management"
slug: "gs-caltex-deploys-ai-agent-for-mlops-workflow-management"
description: "GS Caltex, a Korean energy and petrochemical company, runs machine learning models on Amazon SageMaker AI to predict product quality and yield. Working with GS Neotek, the company implemented a..."
date: 2026-12-18T18:32:31+05:30
tags: [MLOps, AmazonBedrock, AWS, AIAgents, GS_Caltex, Automation]
categories: ["AI", "Machine Learning", "AI Agents", "Cloud Computing", "Automation"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/16/ML-22392-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# GS Caltex deploys AI agent for MLOps workflow management

GS Caltex, a Korean energy and petrochemical company, runs machine learning models on Amazon SageMaker AI to predict product quality and yield. Working with GS Neotek, the company implemented a standardized MLOps workflow using a Claude Code agent built on Anthropic Claude models hosted on Amazon Bedrock to handle project-specific judgment calls.

## 🔍 Overview
The team restructured scattered MLOps work into three distinct areas: a standard template and Jenkins pipeline for repeated code and deployment, a GitLab issue board and AI agent for varying judgment calls, and an MLOps engineer for decisions that are hard to undo.

## 🧩 How it works
* **Standard Pipeline:** A push to GitLab starts a single Jenkins pipeline that moves work from training through production deployment. Every model follows one standard template.
* **AI Agent Role:** A Claude Code agent works from a single GitLab group issue board across model repositories. It handles model-specific build failures, code drift, and training errors.
* **Agent Capabilities:** When the agent looks up internal AWS resources, it uses Model Context Protocol (MCP) servers hosted in Amazon Bedrock AgentCore runtime. These servers offer only read tools; no write operations are exposed.
* **Human Oversight:** People perform all write operations on AWS Management Console or AWS CLI. An engineer approves the Deploy Approval step in Jenkins before live traffic updates.
* **Template Updates:** When a fix applies to several projects, a person reviews it and promotes it into the standard template or a defined skill for the agent.

## ⚙️ Key details
| Component | Role in Workflow |
| :--- | :--- |
| Amazon SageMaker Canvas | Used by process engineers to build models |
| Amazon Bedrock AgentCore | Hosts MCP servers for the agent's read-only resource lookups |
| Jenkins Pipeline | Handles repeated code execution and deployment updates for existing resources |
| GitLab Issue Board | Tracks judgment calls that vary by project |
| Amazon ECR, Lambda, EventBridge, API Gateway | Pre-created by engineers via AWS CloudShell scripts; Jenkins only updates these resources |

## 💡 Why it matters
* Onboarding a new model to the pipeline dropped from a week of work to a median of 4.3 hours across 11 projects.
* Issues filed by the agent on the team's board took a median of about 7 minutes to resolve.
* The team now manages one template plus its deviations instead of separate code and pipelines for each model.

#MLOps #AmazonBedrock #AWS #AIAgents #GS_Caltex #Automation

---

*Source: [Agent-driven MLOps at GS Caltex with Amazon SageMaker AI, part 2 | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/agent-driven-mlops-at-gs-caltex-with-amazon-sagemaker-ai-part-2/)*
