---
title: "NVIDIA Releases Nemotron 3.5 Decision, an Open 8B Model for Fast AI Decisions"
slug: "nvidia-releases-nemotron-3-5-decision-an-open-8b-model-for-fast-ai-decisions"
description: "Decision models surged from zero to over 20% of all requests on OpenRouter between mid-September and late October 2026, and NVIDIA has answered the growing demand with its first entry in the..."
date: 2026-12-15T22:12:05+05:30
tags: [NVIDIA, Nemotron, DecisionModels, AIAgents, MachineLearning, OpenModel]
categories: ["AI", "Machine Learning", "AI Agents", "Model Architecture", "Enterprise AI"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/agentic-ai-tech-blog-nemotron-3-5-decision-600x338-6062924.gif"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Releases Nemotron 3.5 Decision, an Open 8B Model for Fast AI Decisions

Decision models surged from zero to over 20% of all requests on OpenRouter between mid-September and late October 2026, and NVIDIA has answered the growing demand with its first entry in the category: Nemotron 3.5 Decision, an open, customizable 8B model available today that makes fast, accurate choices from a set of options you define.

## 📈 Market context

- The decision-model category emerged in mid-September 2026.
- By late October it was drawing more requests on OpenRouter than any other model type except text models.
- Nemotron 3.5 Decision is designed to make routine calls quickly, including security checks before an agent acts, making agents more efficient and more secure.
- Its probability outputs let an application hand low-confidence calls to a larger model or a person.

## 🧩 How it works

- The model reads all input at once and returns a probability for every option without generating any text.
- It operates in two switchable modes:
  - **Fast mode:** reads the state once and answers every question about it in the same pass, saving time and compute when you ask several questions about the same input.
  - **Accurate mode:** reads the state together with each question so it can interpret the evidence in light of what is being asked.
- Because it is open, you can post-train it on your own examples using the open recipes in NVIDIA NeMo AutoModel.

## ⚙️ Performance

- On the Decision Index on Hugging Face, Nemotron 3.5 Decision has a median latency of about 18 ms per decision on one NVIDIA RTX PRO 6000, the lowest of any model with 5 billion to 10 billion parameters.
- In EXO Labs' independent local.ai benchmark on NVIDIA DGX Spark, it lands on the speed-accuracy frontier. The benchmark averages four evaluations and times each task end to end on DGX Spark.
- In a banking-assistant benchmark from Thoughtworks, it caught 59 of 66 hidden prompt injections and 72 of 72 instances of customers typing sensitive data, and ran all checks in 0.48 seconds per message versus 14.2 seconds for Nemotron 3.5 Lightning on the same checks.
- SAP tested it in an invoice-to-pay workflow: with the business rule stated in the prompt, it answered 98.7% of 4,062 held-out decisions correctly and caught duplicate invoices in nearly 100% of cases.

## 🏢 Adoption

| Company | Use case / result |
|---|---|
| CrowdStrike | Fine-tuned the model to triage cybersecurity detections, achieving a 15% relative improvement in accuracy at approximately one-fifth of the compute on an evaluation dataset. |
| Harvey | Tested on legal safety checks; reported it had the fewest false positives of the models compared. |
| Factory | Used inside its frontier coding agent Droid to select tools and skills and to triage team-chat messages. |
| ServiceNow | Delivered as part of Arc, a secure enterprise AI agent; pairs with NVIDIA RTX Spark and Switchyard to route tasks to local models when possible. |
| SAP | Decided in an invoice-to-pay workflow; 98.7% accuracy on 4,062 held-out decisions; ~100% duplicate-invoice detection. |
| Thoughtworks | Banking-assistant benchmark; caught more hidden prompt injections and sensitive-data entries than Nemotron 3.5 Lightning, at 0.48 s per message. |

Docusign, Plurai, and WRITER are also listed among organizations working with the model across security, routing, and reranking use cases.

## 🔗 Integration

- Pair Nemotron 3.5 Decision with NVIDIA NeMo Switchyard, which can use a decision model as the classifier that picks a model for each task.
- ServiceNow's Arc uses Switchyard to match each task to the right model and route work to more cost-efficient options on each deployment.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/fig1-what-is-decision.gif)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/Figure-2-local.ai-Decision-Index-on-DGX-Spark-EXO-Labs-final-1-3.webp)

#NVIDIA #Nemotron #DecisionModels #AIAgents #MachineLearning #OpenModel

---

*Source: [NVIDIA Nemotron 3.5 Decision Brings Fast, Accurate Decisions to AI Agents | NVIDIA Technical Blog](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/)*
