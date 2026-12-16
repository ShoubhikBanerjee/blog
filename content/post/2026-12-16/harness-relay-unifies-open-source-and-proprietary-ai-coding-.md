---
title: "Harness Relay unifies open-source and proprietary AI coding agents in local workspaces"
slug: "harness-relay-unifies-open-source-and-proprietary-ai-coding-agents-in-local-workspaces"
description: "Harness Relay is a local workspace that unifies real CLI-based coding agents—Claude Code, Codex, Grok, Cursor, Antigravity, Copilot, and Muse Code—with five open-source agents (OpenCode, Goose,..."
date: 2026-12-16T22:11:09+05:30
tags: [AIAgents, CodingTools, MultiAgentSystems, Automation, LLM]
categories: ["AI", "AI Agents", "Software Development", "Automation", "Productivity"]
image: "https://avatars.githubusercontent.com/u/348694116?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Harness Relay unifies open-source and proprietary AI coding agents in local workspaces

Harness Relay is a local workspace that unifies real CLI-based coding agents—Claude Code, Codex, Grok, Cursor, Antigravity, Copilot, and Muse Code—with five open-source agents (OpenCode, Goose, Cline, OpenHands, and Pi). These agents operate on user-selected model backends and function as a collaborative team within a private environment.

## 🔍 Overview
The tool allows users to try the system for free without local installation by opening the newest release in a GitHub Codespace. This environment pre-installs the seven non-open-source agent CLIs and starts the application on an address accessible only to the user's GitHub account. A free desktop app is also available for macOS, Windows, and Linux, and can be accessed on a phone.

## 🧩 How it works
In Harness Relay, a lead agent designs or selects a team from user-defined templates. The team operates in specific modes:
- **Relay Mode:** The lead agent passes messages sequentially to team members. For example, in a PRD task, one agent extracts pain points, the next writes the document, and the last challenges it. Users are consulted before critical decisions, such as prioritizing customers.
- **Parallel Mode:** Agents work simultaneously on isolated tasks. For instance, Cursor, Codex, and Grok each fix a failing test in its own git worktree; the user then reviews the diffs and applies the chosen solution.
- **Read-Only Mode:** Agents access specific data sources, such as competitors’ pricing pages, bank statements, or alert logs, using Harness Relay’s own browser or tools. In a reconciliation example, three agents independently match a bank statement and cash ledger, and a lead review highlights discrepancies for user confirmation.

Automations can be set to run at specific times, such as 09:00 on weekdays, to process emails and generate reminders that wait in an outbox until the user presses Send. Another automation triggers via webhooks when monitoring systems call it, allowing agents to read alerts and logs in read-only mode.

## ⚙️ Key details
The system supports various workflows:
- **Code Engineering:** Branching from replies to create projects where tasks message each other.
- **Marketing & Product:** Writing launch copy, taglines, and PRDs from attached customer interviews.
- **Operations & Research:** Reconciling financial records, summarizing research studies with source links, and preparing for customer calls by reviewing meeting notes and calculating usage numbers.
- **Education:** One agent writes a quiz, another takes it as a student would, and a third marks it, allowing unclear questions to be rewritten.
- **Legal/Contract Review:** Editing vendor drafts to align with a playbook, with subsequent agents checking edits and generating a redline diff.

Users can run every agent, including the lead, on a local model like Qwen3.8 27B served by their own vLLM. The lead agent flags claims that require verification.

## 💡 Why it matters
Harness Relay provides a controlled environment where proprietary and open-source agents collaborate on real work—ranging from coding to everyday operations—using the user's own sign-ins, tools, and data. It supports both immediate execution and confirmation-based workflows, allowing teams to manage multi-agent interactions with structured roles and turn-taking rules.

#AIAgents #CodingTools #Multi-AgentSystems #Automation #LLM

---

*Source: [Agentic-System-Lab/harness-relay](https://github.com/Agentic-System-Lab/harness-relay)*
