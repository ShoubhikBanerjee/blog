---
title: "AI Agents Raise New Security Risks, Prompting Detection and Response Solutions"
slug: "ai-agents-raise-new-security-risks-prompting-detection-and-response-solutions"
description: "A sales manager asked an AI agent to prepare a customer briefing. The agent searched internal files, the CRM system, and email threads, invoked productivity tools, and summarized the results. While..."
date: 2026-12-01T22:12:08+05:30
tags: [AIagents, Security, AIDR, Snyk, CrowdStrike]
categories: ["AI", "Artificial Intelligence", "Cybersecurity", "AI Agents", "Software Security"]
image: "https://wp.technologyreview.com/wp-content/uploads/2026/11/Crowdstrike-Social-Card-cover.png?resize=1200,600"
author: "Shoubhik Banerjee"
draft: false
---

# AI Agents Raise New Security Risks, Prompting Detection and Response Solutions

A sales manager asked an AI agent to prepare a customer briefing. The agent searched internal files, the CRM system, and email threads, invoked productivity tools, and summarized the results. While the output looked credible, no one could explain which files, identities, applications, or permissions were used, or whether the agent crossed approved boundaries or exposed sensitive information.

## 🔍 Overview
- AI agents are now being used in business functions such as sales briefings.
- In McKinsey’s August 2026 survey, 40 % of respondents at organizations with > $1 billion revenue reported scaling AI agents in at least one function, up from 27 % in 2025.

## 🛠️ How AI agents work
- Receive a user request (e.g., “prepare a briefing”).
- Search internal repositories, CRM data, and email threads.
- Invoke productivity tools to gather and format information.
- Produce a summarized response for the user.

## ⚠️ New risk model
- Agents can access data, invoke tools, and act through existing identities that already have privileged access.
- A single request on an endpoint can trigger a chain of actions; most security controls see only fragments of that chain.
- “These agents are now computer‑using agents,” says Oliver Friedrichs, general manager of AI detection and response at CrowdStrike.
- “They can access many of the same things and perform many of the same actions that we can as end users on Windows, Mac, and Linux operating systems.”

## 🛡️ Emerging defenses
- Governance, posture management, access controls, AI firewalls, and DLP set essential boundaries.
- AI detection and response (AIDR) discovers AI activity, traces agent actions, enforces policy, and detects risky behavior at runtime.
- Endpoint telemetry serves as a foundational view, which can be correlated with identity, SaaS, and cloud activity.

## 🧩 Snyk Evo solutions
| Solution | What it does |
|---|---|
| Evo Agentic AppSec | AI security agents that find, fix, and block vulnerabilities as code is written; includes Snyk Secrets for blocking leaked credentials. |
| Evo Agentic Development Security (ADS) | Governs AI coding agents, the MCP servers and skills they use, and the code they generate; includes Snyk Studio for real‑time guidance. |
| Evo AI‑SPM | Discovers and assesses risk of models, agents, skills, and MCP servers; creates a live AI‑BOM and enforces AI policy as controls. |
| Evo Continuous Offensive Security (COS) | Continuously tests applications and AI agents with Agent Red Teaming, delivering validated proof of exploitable issues. |

## 🚀 Why it matters
- Organizations must secure systems that *take* actions, not only those that *generate* answers.
- Detecting and responding to agent behavior at runtime is essential to prevent data leakage and unauthorized access.
- Deterministic, independent validation layers are needed to verify AI‑generated outputs before they are shipped.
- Snyk’s Evo platform combines frontier‑class AI reasoning with deterministic engines and a decade of security intelligence to help enterprises adopt AI safely.

![figure](https://wp.technologyreview.com/wp-content/uploads/2026/11/Crowdstrike-e-Brief-cover.png)

![figure](https://res.cloudinary.com/snyk/image/upload/v1782313412/black-hat-nav-background_pyg0qi.png)

#AIagents #Security #AIDR #Snyk #CrowdStrike

---

*Source: [Securing the enterprise with AI detection and response](https://www.technologyreview.com/2026/12/01/1149847/securing-the-enterprise-with-ai-detection-and-response/)*
*Source: [Snyk Named a Leader in the 2026 Gartner® Magic Quadrant™ for Application Security Testing (AST) | Snyk](https://snyk.io/blog/snyk-named-leader-2026-gartner-magic-quadrant-application-security-testing/)*
