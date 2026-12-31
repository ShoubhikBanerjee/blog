---
title: "Letta Evals: A Framework for Evaluating Letta Agents"
slug: "letta-evals-a-framework-for-evaluating-letta-agents"
description: "Letta Evals is a new framework for evaluating Letta and Letta Code agents. It allows users to define an evaluation suite with a dataset, target, extractors, graders, and a reward contract, and then..."
date: 2026-12-31T22:07:16+05:30
tags: [LettaEvals, AIagents, EvaluationFramework, LettaCode, Python]
categories: ["AI", "Machine Learning", "AI Agents", "Software Development", "Evaluation Metrics"]
image: "https://avatars.githubusercontent.com/u/177780362?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Letta Evals: A Framework for Evaluating Letta Agents

Letta Evals is a new framework for evaluating Letta and Letta Code agents. It allows users to define an evaluation suite with a dataset, target, extractors, graders, and a reward contract, and then run that suite against one or more model configurations.

## 🔍 Overview
- Letta Evals is a framework for evaluating Letta and Letta Code agents.
- It lets you define an evaluation suite with a dataset, target, extractors, graders, and a reward contract, then run that suite against one or more model configurations.

## 🧩 How it works
- The core flow is: Dataset → Target → Extractor → Grader → Reward → Result
- Datasets can be JSONL or CSV.
- Each row should provide the user input and, for most graders, a ground_truth value.
- For multi-turn evals, set input to a list of user messages; ground_truth stays a single string for the whole conversation.
- Dataset rows may also include fields such as:
- Instead of a local path, dataset: may point at a dataset hosted on the HuggingFace Hub.
- The single manifest file is fetched and cached on the host, then loaded exactly like a local file:
- Private repos work with a standard HF_TOKEN / HUGGING_FACE_HUB_TOKEN in the environment.
- Fetching happens host-side, so nothing is downloaded inside the Modal sandbox.
- An unpinned revision (a bare repo URL, or .../resolve/main/...) warns and surfaces the resolved commit so the run stays reproducible from its logs; the resolved commit SHA is also recorded in suite.json under config.dataset_provenance.
- A bare repo URL is accepted only when the repo holds exactly one .jsonl/.csv manifest.
- Relative rubric_path values still resolve against the suite directory, not the HF cache.
- The supported target is letta_code, which runs the Letta Code CLI against a Letta server.
- Important target fields include:
- Each sample's agent starts in a fresh, empty temporary directory rather than the suite directory,

## ⚙️ Key details
- Python 3.11+
- A running Letta server, either:
  - Self-hosted: follow the Letta installation guide, or
  - Letta Cloud: create an account at app.letta.com and set:
    - Provider API keys for the models you use, such as OPENAI_API_KEY, ANTHROPIC_API_KEY, or GOOGLE_API_KEY.
- For local development or custom eval authoring, clone this repository and install with dev dependencies:
- To run existing evals without editing the repo:
  1. Create a dataset (dataset.jsonl):
  2. Create a suite (suite.yaml):
  3. Validate and run:
- You can also set run defaults in suite.yaml:
- Relative paths in suite YAML are resolved from the suite file's directory.
- CLI flags such as --max-concurrent, --output, --api-key, --base-url, and --num-runs override suite or environment defaults when provided.
- letta-evals run loads a .env file from the directory you run it in, without overriding variables that are already set.
- When you call run_suite or Runner from Python, export the variables or load your own .env, e.g. with python-dotenv's load_dotenv().

## 🚀 Availability
- Letta Evals is available for use with Python 3.11+.
- It can be used with a self-hosted Letta server or the Letta Cloud service.

## 💡 Why it matters
- Letta Evals provides a framework for evaluating Letta and Letta Code agents, which can help improve the performance and reliability of these agents.
- It allows for the creation of custom evaluation suites, which can be tailored to specific use cases and requirements.
- The framework supports the use of datasets hosted on the HuggingFace Hub, which can provide a wide range of evaluation data.
- The core flow of Dataset → Target → Extractor → Grader → Reward → Result provides a clear and structured approach to evaluating agents.


#LettaEvals #AIagents #EvaluationFramework #LettaCode #Python

---

*Source: [letta-ai/letta-evals](https://github.com/letta-ai/letta-evals)*
