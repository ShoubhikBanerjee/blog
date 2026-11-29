---
title: "AgentSkillsHub launches directory for open-source AI agent tools"
slug: "agentskillshub-launches-directory-for-open-source-ai-agent-tools"
description: "AgentSkillsHub (also referred to as Agent Skills Hub, the Claude Skills Hub, or the Claude Skills Marketplace / Library) is a new open-source directory that collects meaningful open-source AI agent..."
date: 2026-11-29T12:08:28+05:30
tags: [AIagents, OpenSource, ClaudeSkills, MCP, DeveloperTools]
categories: ["AI", "AI Agents", "Developer Tools", "Open Source", "Large Language Models"]
image: "https://avatars.githubusercontent.com/u/24306647?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# AgentSkillsHub launches directory for open-source AI agent tools

AgentSkillsHub (also referred to as Agent Skills Hub, the Claude Skills Hub, or the Claude Skills Marketplace / Library) is a new open-source directory that collects meaningful open-source AI agent skills, MCP servers, Codex skills, AI coding assistants, and agent frameworks from GitHub. The platform aims to allow users building with agentic IDEs like Claude Code, Cursor, Windsurf, Cline, or OpenAI Codex to find the right tools in under 30 seconds without manually searching GitHub topics.

## 🔍 Overview
The hub currently indexes over 267,000 projects, which are security-graded and quality-scored across 10 dimensions. The directory is continuously updated via an automated pipeline that refreshes data every 8 hours. 

## 🧩 How it works
Each project in the directory undergoes a multi-step processing pipeline:
*   **Classification:** Projects are classified into one of 7 categories: mcp-server, claude-skill, codex-skill, agent-tool, prompt-library, ai-coding-assistant, or uncategorized.
*   **Scoring:** Projects are scored on 10 weighted signals and 6 quality dimensions.
*   **Comparison:** Users can compare projects side-by-side through specific features and landing pages.
*   **Sync:** The system runs a 6-phase sync every 8 hours via GitHub Actions, using incremental syncs on weekdays and full syncs on Sundays.

## ⚙️ Key details
The quality scoring system assigns specific weights to various metrics to determine a project's score:

| Metric | Weight | Description |
| :--- | :--- | :--- |
| README Structure | 23% | Sections, code blocks, badges, TOC |
| Quality | 20% | Aggregate of 6 dimensions |
| Agent Readiness | 20% | API docs, config, install, MCP compliance |
| Stars | 18% | log₁₊ₓ normalization |
| Completeness | 15% | README size, license, description, stars |
| Clarity | 15% | Description quality, topics, naming |
| Specificity | 15% | Language, topic count, category, size |
| Examples | 12% | Code examples, commits, contributors |
| Recency | 11% | Exponential decay |
| Forks | 10% | log₁₊ₓ |
| Commits | 10% | log₁₊ₓ |
| Issue Resolution | 10% | Resolved to total ratio |
| Momentum | 8% | Z-score star growth |
| Author Followers | 8% | log₁₊ₓ |
| Size Bonus | 5% | Smaller projects receive higher scores |

Additional technical features include platform inference for 17 platforms, token estimation, and composability analysis using TF-IDF and 8-signal skill pairing.

## 🏗️ Technical Architecture
The platform utilizes a dual-mode API client where production uses Supabase PostgREST and RPCs directly, while development uses a FastAPI backend.
*   **Backend:** Python 3.12, FastAPI, SQLAlchemy, httpx.
*   **Frontend:** React 18, TypeScript, Vite, TailwindCSS v4.
*   **Database:** Supabase (PostgreSQL) or SQLite for local use. Full-text search is handled via PostgreSQL tsvector and GIN index.
*   **Deployment:** Hosted on GitHub Pages with GitHub Actions triggering updates every 8 hours.
*   **Email:** Uses Resend API and Supabase pg_net.

#AIagents #OpenSource #ClaudeSkills #MCP #DeveloperTools

---

*Source: [zhuyansen/agent-skills-hub](https://github.com/zhuyansen/agent-skills-hub)*
