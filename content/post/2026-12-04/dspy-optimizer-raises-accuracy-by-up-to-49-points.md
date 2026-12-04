---
title: "DSPy Optimizer Raises Accuracy by Up to 49 Points"
slug: "dspy-optimizer-raises-accuracy-by-up-to-49-points"
description: "DSPy introduces `SideQuestions`, an optimizer for programs using system one models like Jev. It raises accuracy by up to 49 points, at about twice the cost per call and 1.0 to 1.2 times the latency."
date: 2026-12-04T12:07:14+05:30
tags: [DSPy, SideQuestions, SystemOneModels, AI, Optimizer]
categories: ["AI", "Machine Learning", "AI Agents", "Natural Language Processing"]
image: "https://avatars.githubusercontent.com/u/233113908?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# DSPy Optimizer Raises Accuracy by Up to 49 Points

DSPy introduces `SideQuestions`, an optimizer for programs using system one models like Jev. It raises accuracy by up to 49 points, at about twice the cost per call and 1.0 to 1.2 times the latency.

## 🔍 Overview
- `SideQuestions` is a DSPy optimizer for programs that call system one models.
- It reviews program traces and creates additional yes/no questions.
- These questions are evaluated for their ability to contribute valuable information.
- A small regression model compiles the answers into final decisions.

## 🧩 How it works
- `SideQuestions` runs the program on training examples and scores each output with your metric.
- A reflection LLM reviews the results and suggests yes/no side questions.
- The decision model answers the suggested questions on the training examples.
- `SideQuestions` measures how much each answer helps, gives it a weight, and drops questions that add nothing.
- A small regression model combines the original answer with the accepted side answers to produce the final answer.
- GEPA runs this loop several times, evolving new lists of side questions from the best lists so far.
- At the end, a held-out check set decides for each output whether to use the side questions, a reanchored answer or the student's original answer.

## ⚙️ Key details
- System one models are fast, cheap, and structured.
- They read an input once and return typed answers as probabilities.
- Extra questions cost little.
- A request has one state, the task description and the input, plus any number of questions.
- The model reads the state once and answers each question against it independently.
- A call with 11 questions costs about twice as much as a call with one.
- They do not reason.
- An LLM can work through a question from several angles before it answers.
- A system one model answers each question in one pass, so it struggles when a question is more complicated or can benefit from multiple assessments.
- `SideQuestions` is an optimizer built for these unique attributes of system one models.
- Thanks to the caching behavior of system one models, adding additional questions does not scale our cost or latency linearly.
- A system one model reads the review once and answers with a probability, and on its own it gets 57% of reviews right.
- The optimizer shows a reflection LLM the program's mistakes and asks it to write yes/no questions about those clues.

## 💡 Why it matters
- `SideQuestions` raises accuracy by up to 49 points.
- It is an optimizer built for system one models, which are fast, cheap, and structured.
- It does not scale cost or latency linearly due to the caching behavior of system one models.


#DSPy #SideQuestions #SystemOneModels #AI #Optimizer

---

*Source: [cmpnd-ai/dspy-side-questions](https://github.com/cmpnd-ai/dspy-side-questions)*
