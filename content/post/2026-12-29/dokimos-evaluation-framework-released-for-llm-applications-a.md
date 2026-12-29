---
title: "Dokimos Evaluation Framework Released for LLM Applications and AI Agents"
slug: "dokimos-evaluation-framework-released-for-llm-applications-and-ai-agents"
description: "Dokimos is a new evaluation framework designed for LLM applications and AI agents in Java and Kotlin."
date: 2026-12-29T22:07:55+05:30
tags: [Java, Kotlin, LLM, AIAgents, Testing]
categories: ["AI", "Artificial Intelligence", "Software Development", "Machine Learning"]
image: "https://avatars.githubusercontent.com/u/251028074?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Dokimos Evaluation Framework Released for LLM Applications and AI Agents

Dokimos is a new evaluation framework designed for LLM applications and AI agents in Java and Kotlin.

## 🔍 Overview
- Dokimos helps evaluate responses and tool calls, track quality over time, and catch regressions before they reach production.
- It requires Java 17 or later.
- It works with the OpenAI Java SDK and any other LLM client.

## 🧩 How it works
- Integrates with JUnit, Spring AI, Spring AI Alibaba, LangChain4j, Google ADK, Koog, Embabel, and the OpenAI Java SDK.
- Allows running evaluations as part of existing test suites and CI/CD pipelines.
- Requires adding the JUnit module and the module for your framework.
- Kotlin examples also need dokimos-kotlin.
- Use `@DatasetSource` to run an evaluator on every example of a dataset.
- Record an agent run as a trace and compare its tool calls with expected ones using a deterministic evaluator that does not call a judge (tests fail if arguments differ).

## 🚀 Availability
- For Gradle, see the installation guide.
- To run an evaluation without an API key, follow the quickstart.

#Java #Kotlin #LLM #AIAgents #Testing

---

*Source: [dokimos-dev/dokimos](https://github.com/dokimos-dev/dokimos)*
