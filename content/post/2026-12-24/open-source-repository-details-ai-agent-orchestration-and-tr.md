---
title: "Open-source repository details AI agent orchestration and trust measurement"
slug: "open-source-repository-details-ai-agent-orchestration-and-trust-measurement"
description: "A public-domain repository has been released that provides a reference architecture for AI agent orchestration, trust measurement, and tool integration. The project demonstrates how to run a council..."
date: 2026-12-24T22:10:46+05:30
tags: [AIagents, OpenSource, MCP, Security, Docker, CICD]
categories: ["AI", "AI Agents", "Software Development", "Security", "Open Source"]
image: "https://avatars.githubusercontent.com/u/17130859?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Open-source repository details AI agent orchestration and trust measurement

A public-domain repository has been released that provides a reference architecture for AI agent orchestration, trust measurement, and tool integration. The project demonstrates how to run a council of AI agents across a shared codebase, with all code changes authored by AI agents under human oversight.

## 🧩 How it works
The repository utilizes a council of active AI agents, including Claude, OpenCode, and Crush, to manage tasks across a shared codebase. Key operational mechanisms include:
*   Board-driven task delegation using a GitHub Projects v2 work queue.
*   Automated PR review and security hardening.
*   Containerized tooling that ensures all tools and CI/CD operations run in Docker for portability.
*   Integration of legacy software via runtime injection, shared memory IPC, and overlay rendering.

## ⚙️ Key details
The system integrates 19 active MCP servers spanning code quality, content creation, 3D graphics, video editing, and speech synthesis. These servers are configured in `.mcp.json` and auto-started by Claude. The active agent roles are defined as follows:

| Agent | Role |
| :--- | :--- |
| Claude Code | Primary agent; runs security and quality PR reviews |
| OpenRouter | General PR review via `particle-ai/particle-1` |
| OpenCode and Crush | Code generation via OpenRouter |
| GitHub Copilot | PR suggestions |

Gemini and Codex code remains in the repository but is classified as legacy and not allowed for new work. The infrastructure is self-hosted with zero external dependencies, requiring only a Linux system with Docker (v20.10+) and Docker Compose (v2.0+). Hardened CI/CD pipelines for agent-authored code include staged lint, test, and security CI, as well as multi-arch Docker builds.

## 🛡️ Trust and Security
The repository includes mechanisms to measure and enforce trust boundaries for autonomous agents, utilizing wrapper guards, iteration limits, and claim tracking. It also contains standalone research packages for sleeper agent detection, autonomous economic agent simulation, tamper-responsive hardware, and lab automation. In the sleeper-agent research, known-trigger backdoors are confirmed and localized using residual stream analysis and linear probes; however, detecting unknown backdoors is not yet demonstrated. The project notes that working with AI agents introduces risks that differ fundamentally from traditional software and that the repository contains dual-use research and tooling. No external contributions are accepted, and the maintainer assumes no obligation to any downstream user.

#AIagents #OpenSource #MCP #Security #Docker #CI/CD

---

*Source: [AndrewAltimit/template-repo](https://github.com/AndrewAltimit/template-repo)*
