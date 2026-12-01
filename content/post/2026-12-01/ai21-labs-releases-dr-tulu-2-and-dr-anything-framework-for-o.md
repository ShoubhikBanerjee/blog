---
title: "AI21 Labs Releases DR Tulu 2 and DR-Anything Framework for Open Deep Research"
slug: "ai21-labs-releases-dr-tulu-2-and-dr-anything-framework-for-open-deep-research"
description: "Today, DR Tulu 2, a state-of-the-art truly open deep research agent, and DR-Anything, the framework used to automatically build and scale its simulated training environments, are being released. This..."
date: 2026-12-01T22:12:08+05:30
tags: [AI21Labs, DeepResearch, OpenSourceAI, ReinforcementLearning, AIAgents]
categories: ["AI", "AI Agents", "Large Language Models", "Machine Learning", "Open Source AI"]
image: "https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/QQq0wmkssD9S-AMbK1H9Q.png"
author: "Shoubhik Banerjee"
draft: false
---

# AI21 Labs Releases DR Tulu 2 and DR-Anything Framework for Open Deep Research

Today, DR Tulu 2, a state-of-the-art truly open deep research agent, and DR-Anything, the framework used to automatically build and scale its simulated training environments, are being released. This launch is the second of four releases as part of the "Beyond the Model" event, a week of fully open research releases designed to enable greater transparency and accountability in AI.

## 🔍 Overview

DR-Tulu2-4B is a 4-billion-parameter model that operates without distillation. It sets a new state of the art among open deep research (DR) agents on 9 of 10 challenging benchmarks. In comparison, DR-Tulu2-4B outperforms the strongest open DR baseline, Tongyi DeepResearch with a page summarizer, by 9.7 points on average across ten benchmarks spanning general web, financial, and scientific research. It also outperforms a DR agent built with the much larger Nemotron 3 Super 120B-A12B by more than 8 points on average.

## 🧩 How it works

Reinforcement learning (RL) for these agents requires training questions with grading criteria, a corpus of candidate documents to search from, and a retriever that executes the agent’s queries. Previously, search environments during training were typically outsourced to commercial web search APIs, which introduced high costs, rate limits, and dependencies on third-party services. For the original DR Tulu, search API fees alone came to around $5,000 per training run, with a single run generating roughly 10 million search queries.

DR-Anything addresses this by starting with a document collection and a small set of seed questions to build a local search environment complete with training questions and grading criteria. It collects target web pages ahead of time and serves them locally during training, eliminating recurring search API fees and exposure to third-party rate limits and outages. In experiments, as few as 100 questions were enough to improve an agent’s performance in a new deep research task. Training in these simulated environments transfers to searching on the live web with no observed sim-to-real gap.

## ⚙️ Key details

- **Cost and Latency Reduction**: In experiments, search API costs were $17.52 in simulation compared with $4,548 on the live web. Rollouts waited an average of 0.8 seconds on search in simulation rather than 186 seconds, making long-horizon RL feasible.
- **Extended Context**: While prior open DR agents trained with context windows of 16,000 to 64,000 tokens and up to 10 tool calls per attempt, DR-Tulu2-4B was trained with a 128,000-token context window and up to 150 tool calls per attempt.
- **Retriever Choice**: The environments use BM25, a deliberately weaker, more efficient retriever, which enables scaling the size of the search environment.

## 🚀 Availability

The DR Tulu 2 model weights, methodology, DR-Anything training infrastructure, and simulated environments are released so researchers and developers can reproduce the training, examine the data, and build environments of their own. DR-Anything generates potential search queries for each question, retrieves the top 10 web results for each query, and adds those pages to the collection before training begins.

![figure](https://www.datocms-assets.com/64837/1796108032-fig-accuracy-vs-cost-linear.png)

![figure](https://www.datocms-assets.com/64837/1796116466-dr-tulu2-four-research-benchmarks-cream.png)

#AI21Labs #DeepResearch #OpenSourceAI #ReinforcementLearning #AIAgents

---

*Source: [Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments](https://huggingface.co/blog/allenai/dr-tulu2)*
