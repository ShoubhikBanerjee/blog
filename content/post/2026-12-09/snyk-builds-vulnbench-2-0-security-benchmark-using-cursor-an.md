---
title: "Snyk Builds VulnBench 2.0 Security Benchmark Using Cursor and Multi-Model AI Agents"
slug: "snyk-builds-vulnbench-2-0-security-benchmark-using-cursor-and-multi-model-ai-agents"
description: "Snyk has developed and run VulnBench 2.0, a public benchmark of 108 attacker-reachable vulnerabilities across 20 applications, using the Cursor development environment. Built primarily by a single..."
date: 2026-12-09T22:09:01+05:30
tags: [Snyk, Cursor, AIagents, VulnBench, Cybersecurity]
categories: ["AI", "AI Agents", "Software Security", "Generative AI"]
image: "https://res.cloudinary.com/snyk/image/upload/v1671638862/wordpress-sync/SnykIaCCLIEnhancements-GA_feature.svg"
author: "Shoubhik Banerjee"
draft: false
---

# Snyk Builds VulnBench 2.0 Security Benchmark Using Cursor and Multi-Model AI Agents

Snyk has developed and run VulnBench 2.0, a public benchmark of 108 attacker-reachable vulnerabilities across 20 applications, using the Cursor development environment. Built primarily by a single researcher utilizing multiple AI models and agents in one workspace, the project measures how effectively security tools and AI coding agents identify vulnerabilities across Go, JavaScript, TypeScript, Python, and Java.

## 🔍 Overview
Snyk VulnBench 2.0 provides a public, reproducible reference set to evaluate how well security tools and AI coding agents discover vulnerabilities that an outside attacker can reach.

* **Scope:** 108 reference vulnerabilities across 20 applications.
* **Languages:** Go, JavaScript, TypeScript, Python, and Java.
* **Structure:** Every reference vulnerability has an annotated source-to-sink flow, totaling 447 flow locations.
* **Open Access:** The reference set, scorer, and execution runs are public, allowing anyone to re-score the results.

## 🧩 How it works
The build was led by Liran Tal, who leads Developer Relations & Community at Snyk, with four co-authors contributing applications, exploit write-ups, and review. Using Cursor allowed the work to be completed in a single workspace while moving between six different models.

* **Agent Orchestration:** Before changing code, Liran Tal used Plan Mode to agree on an approach with the agent. Agents then launched 51 subagents (33 of them in the background) to explore codebases in parallel.
* **Usage Activity:** Cursor usage data shows that three commands were run 16 times across 13 chats, and agents read skill files approximately 100 times during the build.
* **Repeatable Workflows:** Each new application followed the same steps as the one before it to ensure consistency.

## ⚙️ Key details
The project utilized a mix of OpenAI, Anthropic, and other models, matching specific models to different phases of the work within the same workspace:

| Project Phase | Models Utilized |
| :--- | :--- |
| **Exploit write-ups** | GPT-5.6 Luna, GPT-5.6 Terra, GPT-5.6 Sol, and Composer 2.5 Fast |
| **Running the benchmark** | GPT-5.6 Sol, with Composer 2.5 Fast for quick edits |
| **Adjudication** | Grok 4.7, Claude Opus 5.5, and GPT-5.6 Sol |

Once the corpus was in place, the benchmark executed four tools across 20 applications and 9 configurations. Agents managed the orchestration and diagnosis of executions, which included tracing termination signals disguised as timeouts and recommending how to resume without losing data.

## 💡 Why it matters
Building the ground truth is typically the most labor-intensive part of creating a security benchmark. Snyk estimates that manually executing this process across 20 applications would take a small research group several months. By utilizing Cursor's multi-model agentic workspace, the team kept their attention on research questions while automating the repetitive work required to generate a high-quality, verified corpus.

![figure](https://res.cloudinary.com/snyk/image/upload/f_auto,c_limit,w_2560,q_auto/v1796760355/blog/jafyj5x9hmopixrl5upk.png)

![figure](https://res.cloudinary.com/snyk/image/upload/f_auto,c_limit,w_2560,q_auto/v1796760355/blog/vyhpsnjgxridi5kgwi6q.png)

#Snyk #Cursor #AIagents #VulnBench #Cybersecurity

---

*Source: [Snyk Builds a 180-Run Security Benchmark with Cursor | Snyk](https://snyk.io/blog/180-run-security-benchmark-cursor/)*
