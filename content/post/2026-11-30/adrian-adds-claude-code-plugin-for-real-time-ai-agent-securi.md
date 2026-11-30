---
title: "Adrian adds Claude Code plugin for real-time AI agent security"
slug: "adrian-adds-claude-code-plugin-for-real-time-ai-agent-security"
description: "A new Claude Code plugin is now live for Adrian, an open-source, AARM-aligned runtime security monitoring and control engine for AI agents. This update allows developers to drop Adrian into Claude..."
date: 2026-11-30T18:09:48+05:30
tags: [AIsecurity, AIAgents, OpenSource, PromptInjection, ClaudeCode]
categories: ["AI", "AI Agents", "Cybersecurity", "Developer Tools", "Large Language Models"]
image: "https://avatars.githubusercontent.com/u/243947527?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Adrian adds Claude Code plugin for real-time AI agent security

A new Claude Code plugin is now live for Adrian, an open-source, AARM-aligned runtime security monitoring and control engine for AI agents. This update allows developers to drop Adrian into Claude Code to classify every tool call in real time, blocking or holding risky actions for approval directly in the terminal without requiring code changes.

## 🔍 Overview
Adrian is an open-source runtime security tool that monitors and controls AI agents. It catches malicious tool use, prompt injection, and policy drift in real time, stepping in before the agent acts. The tool is described as free forever.

## 🧩 How it works
Most agent monitoring stops at activity logs such as APIs, MCP, DB interactions, and tool calls. Adrian enhances this by also analyzing the agent's reasoning traces to understand why it took an action, under what context, and what it is planning to do next.

- **Detection approach:** Holds a working understanding of what the agent is meant to do and judges each new action against that, correlated across the whole session.
- **Performance:** Claims +35% detection accuracy and catches 4x more nuanced attacks vs behavior-only monitoring, citing OpenAI & DeepMind research.
- **Capability:** Detects prompt injection and jailbreaks (direct and indirect), tool poisoning and unsafe or off-policy tool calls, data exfiltration and secret / credential leakage, and privilege escalation and out-of-remit actions.
- **Logic:** Unlike classifiers trained on prompt-injection datasets that only catch what they have seen before, Adrian identifies out-of-remit actions (e.g., an e-commerce agent resetting user passwords) that training sets would not flag.

## ⚙️ Key details
- **Installation:** Install with `/plugin marketplace add secureagentics/Adrian` then `/adrian-init`.
- **SDKs:** Available for Python (LangChain, Anthropic) and TypeScript.
- **Managed Dashboard:** Sign-up at app.adrian.secureagentics.ai generates an API key; nothing to install beyond the SDK.
- **Self-hosting:** Available for running Adrian on own infrastructure.
- **Configuration:** Set agent remit, audit vs block mode, alerting channels, and accepted behaviours vs known-risks.
- **AI Guide:** A `GET_STARTED_AI_GUIDE.md` file allows coding agents (Claude, Codex, Cursor) to walk through the installation process.

## 🚀 Availability
- **Open source:** Free forever.
- **New Plugin:** Claude Code plugin is now live.
- **Managed Service:** Dashboard available at app.adrian.secureagentics.ai.
- **Documentation:** Video guide and AI-driven installation guide available.

#AIsecurity #AIAgents #OpenSource #PromptInjection #ClaudeCode

---

*Source: [secureagentics/Adrian-OSS](https://github.com/secureagentics/Adrian-OSS)*
