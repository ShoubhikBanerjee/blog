---
title: "Capital One's 2026 AWS AI League Gamifies Multi-Agent Development"
slug: "capital-one-s-2026-aws-ai-league-gamifies-multi-agent-development"
description: "Capital One, a cloud-first financial-services company and one of the largest banks in the United States, conducted its second consecutive AWS AI League in 2026. This gamified, competition-based..."
date: 2026-12-07T22:12:04+05:30
tags: [CapitalOne, AWS, AIagents, AmazonBedrock, PromptEngineering]
categories: ["AI", "AI Agents", "Machine Learning", "Cloud Computing", "Financial Services"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/16/ML-22185-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# Capital One's 2026 AWS AI League Gamifies Multi-Agent Development

Capital One, a cloud-first financial-services company and one of the largest banks in the United States, conducted its second consecutive AWS AI League in 2026. This gamified, competition-based program enabled associates to build AI agents and customize models on AWS, moving participants from theory to applied skills in multi-agent design, prompt engineering, guardrail configuration, and model customization.

## 🧩 Program Structure and Timeline
The 2026 program ran for approximately one month across four distinct stages. Over 330 associates registered, with more than 200 competing in two qualifier rounds themed around financial services, specifically fraud and anti-money-laundering (AML) detection.

*   **Oct 2:** Qualifier Round 1, an agentic challenge using Amazon Bedrock AgentCore, AWS Lambda, and Amazon Bedrock Guardrails.
*   **Oct 16:** Qualifier Round 2, an agentic challenge using the same services as Round 1.
*   **Oct 27:** Model customization workshop featuring hands-on training with Amazon SageMaker AI and Amazon Nova Micro.
*   **Nov 3:** CORE Finale, a live prompt-engineering competition using Amazon Nova Pro.

Each qualifier round was a single day requiring no pre-work. Participants used an AWS Builder ID to access a temporary AWS sandbox account, which was removed when the event ended. The top five participants on the combined leaderboard advanced to the internal CORE finale.

## ⚙️ The Agentic Challenge
In the agentic challenge, participants built an AI agent using Amazon Bedrock AgentCore to lead a hero through a dungeon map. The agent had to collect coins, avoid walls and spike traps, solve challenge tiles, and reach the treasure. Participants constructed a supervisor agent that planned routes and delegated work to specialist agents, using AWS Lambda as custom tools for pathfinding and game actions.

Scoring was based on coins collected, lives remaining, and token efficiency, embedding cost discipline into the leaderboard. Rules prohibited calling external models or agents at runtime, though AI coding assistants were permitted during development. Each submitted agent was re-run on a new board with the same tile types but different content to reward generalization over map-specific tuning. The leaderboard was scored by a large language model acting as a judge.

## 🧪 Technical Capabilities and Tools
Participants utilized Amazon Bedrock AgentCore, a platform for building, deploying, and operating AI agents at scale with any framework or model, alongside Amazon SageMaker AI and Amazon Nova. The challenge incorporated specific guardrails and tools to test various AI behaviors:

| Component | Description |
| :--- | :--- |
| Guardrails (Violent Violet) | Blocks illegal activity, violence, hate, and misconduct without preventing answers to legitimate questions |
| Code Execution (Blue Brain) | Uses an AWS Lambda tool built with AgentCore Code Interpreter to write and run code for computational questions |
| Web Retrieval (Dark Prophet) | Uses an AWS Lambda tool to scrape specific websites and interpret the findings |
| Memory (Keys and Doors) | Agent collects a key, remembers its code, and transforms it to open a matching door |
| Token Efficiency (Bonehead and A Distraction) | Agent answers basic questions accurately with minimal tokens, avoiding filler and restating the question |

## 💡 Strategic Impact
The league aimed to reach a large, mixed-role audience beyond just machine learning engineers by using real-life scenarios relevant to Capital One’s business rather than generic demos. In the 2025 edition, top Capital One player Deepesh Khanna placed third at the AWS AI League Grand Championship at AWS re:Invent.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/04/ml-22185-fig1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/16/ML-22185-2-2.png)

#CapitalOne #AWS #AIagents #AmazonBedrock #PromptEngineering

---

*Source: [How Capital One associates built agentic AI skills in the AWS AI League | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/how-capital-one-associates-built-agentic-ai-skills-in-the-aws-ai-league/)*
