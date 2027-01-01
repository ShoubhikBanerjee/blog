---
title: "Introducing aicoding-cookbook: A Practical Repository for AI Coding Workflows"
slug: "introducing-aicoding-cookbook-a-practical-repository-for-ai-coding-workflows"
description: "A new practical repository, `aicoding-cookbook`, has been released to collect reusable Agent Skills, global Rules, MCP setup assets, and helper scripts for AI coding workflows across harnesses like..."
date: 2027-01-01T12:06:59+05:30
tags: [AICoding, AgentSkills, DeveloperTools, MCP, Workflows]
categories: ["AI", "AI Agents", "Software Development", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/251334142?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Introducing aicoding-cookbook: A Practical Repository for AI Coding Workflows

A new practical repository, `aicoding-cookbook`, has been released to collect reusable Agent Skills, global Rules, MCP setup assets, and helper scripts for AI coding workflows across harnesses like DeepSeek Harness, Codex CLI, and Claude Code, alongside various model families.

## 🧩 How it works

The repository organizes resources using a "three-zone orthogonal layout" to prevent directory explosion caused by the intersection of harnesses, models, and asset types:

- `harnesses/` — Harness-specific zone for skills and rules tied to specific clients or frameworks like DeepSeek Harness and Codex CLI.
- `universal/` — Cross-harness zone for model-agnostic skills, baseline rules, and multi-client MCP setups.
- `models/` — Single model tuning layer (overlay) for cross-harness rules and skills tailored to specific model families such as GPT, DeepSeek, Claude, and GLM.

Users can compose their local `AGENTS.md` or `CLAUDE.md` by combining `universal/rules/` (universal baseline), `harnesses/<client>/rules/` (harness protocol), and `models/<family>/` (model correction).

## ⚙️ Key details

The repository includes several specific assets across its zones:

| Asset | Type | Scope | Target | Description |
| --- | --- | --- | --- | --- |
| `dsh-upgrade-guard` | Skill + CLI | Harness Specific | DeepSeek Harness | DSH v4.0.0 upgrade troubleshooting and maintenance guard supporting offline rescue. |
| `taskmaster` | Skill + Template | Harness Specific | Codex CLI | v5 multi-form task execution protocol with CSV truth source. |
| `todo-list-csv` | Skill + CLI | Harness Specific | Codex CLI | Lightweight CSV todo synchronization skill and Python CLI. |
| `AGENTS.md` / `AGENT-v2.md` | Rules | Harness Specific | Codex CLI | Global rules for Debug-First, code metrics, structured root cause fixes, and skill routing. |
| `docs-to-book` | Skill + Template | Universal | Cross Harness | Refactors project documents or codebases into structured offline static websites. |
| `skill-creator` | Skill + CLI | Universal | Cross Harness | Guide and scaffolding scripts to create, validate, and package new skills. |
| `augment-mcp` | Config / MCP | Universal | Claude Code / Codex CLI | Augment Context Engine MCP and Codex MCP automatic configuration tutorial and script. |

#AICoding #AgentSkills #DeveloperTools #MCP #Workflows

---

*Source: [lili-luo/aicoding-cookbook](https://github.com/lili-luo/aicoding-cookbook)*
