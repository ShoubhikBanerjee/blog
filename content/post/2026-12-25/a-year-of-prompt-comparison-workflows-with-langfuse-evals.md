---
title: "A Year of Prompt Comparison Workflows with Langfuse Evals"
slug: "a-year-of-prompt-comparison-workflows-with-langfuse-evals"
description: "An ML platform engineer working in-house for a coding assistant product describes a year of using Langfuse Evals to run LLM evaluations, score comparisons, and experiment tracking across prompts and..."
date: 2026-12-25T06:07:43+05:30
tags: [Langfuse, LLMEvaluation, PromptEngineering, MLOps, AIWorkflows]
categories: ["AI", "Machine Learning", "LLM Evaluation", "Developer Tools", "MLOps"]
image: "https://avatars.githubusercontent.com/u/372025521?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# A Year of Prompt Comparison Workflows with Langfuse Evals

An ML platform engineer working in-house for a coding assistant product describes a year of using Langfuse Evals to run LLM evaluations, score comparisons, and experiment tracking across prompts and datasets before anything ships.

## 🔍 Overview

Langfuse Evals is used here for LLM evaluations, scoring, and experiment comparisons across prompts and datasets. The engineer has relied on the tool for about a year, using it to compare prompt versions and dataset runs as part of the pre-release process for a coding assistant product.

## 🧩 How it works

The described morning routine follows a consistent sequence:

- Start with a few queued runs in the Experiments view.
- Open one run, scan the score columns, and jump into the traces where a grader flagged something odd.
- Compare two prompt versions side by side before deciding which one goes into the release.
- Create a dataset first, usually by importing a JSONL file through the Datasets panel, then attach a prompt version from the Prompts tab.
- Set the scoring criteria before running anything, using the Score Configs screen, because backfilling scores after the fact is a chore nobody on the team wants to do twice.
- When two runs disagree on the same example, pull the trace side by side and check which rubric the model grader is actually applying.

## ⚙️ Key details

- Half the time a disagreement between two runs is a vague rubric, not a bad model output. Fixing the rubric beats rerunning everything.
- Set a version tag on every prompt before the first run — not later, not "once it works." Two untagged runs with similar names in the Experiments list can cost an afternoon of figuring out which was which. Tags take five seconds.
- Export a comparison CSV and drop it into the review doc.
- If the team is shipping, link the winning run and the specific traces behind it so the other team can regrade without asking for access, which saves a meeting on Friday.

## 💡 Why it matters

The workflow keeps evaluation structured and repeatable: scoring criteria are set up front, version tags prevent confusion, and trace-level inspection replaces blind reruns. The engineer notes that the ability to share a linked run with supporting traces lets a second team regrade independently, removing a recurring meeting from the release cadence.

*Langfuse is a trademark of its respective owner. This is an independent write-up and is not affiliated with or endorsed by the Langfuse project or its maintainers.*

#Langfuse #LLMEvaluation #PromptEngineering #MLOps #AIWorkflows

---

*Source: [rawilliams486/langfuse-evals](https://github.com/rawilliams486/langfuse-evals)*
