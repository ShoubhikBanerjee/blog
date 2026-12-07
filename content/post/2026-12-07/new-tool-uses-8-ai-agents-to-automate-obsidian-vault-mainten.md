---
title: "New tool uses 8 AI agents to automate Obsidian vault maintenance"
slug: "new-tool-uses-8-ai-agents-to-automate-obsidian-vault-maintenance"
description: "A new tool allows users to dump messy thoughts into a chat interface while 8 AI agents and 14 skills automatically organize their knowledge base. Built by a PhD researcher who found traditional..."
date: 2026-12-07T12:08:23+05:30
tags: [Obsidian, AIAgents, ProductivityTools, Markdown, KnowledgeManagement]
categories: ["AI", "AI Agents", "Productivity", "Knowledge Management", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/39567665?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New tool uses 8 AI agents to automate Obsidian vault maintenance

## 🔍 Overview

A new tool allows users to dump messy thoughts into a chat interface while 8 AI agents and 14 skills automatically organize their knowledge base. Built by a PhD researcher who found traditional second-brain systems too exhausting to maintain, the system handles filing, linking, and inbox triage without requiring manual folder browsing or tag maintenance. It supports multiple AI coding platforms and works in any language.

## 🧩 How it works

The system uses a root dispatcher that routes each chat message to a specific skill for multi-step conversations or an agent for focused single-shot tasks. Follow-up agents are chained when necessary. All agents respond in the language the user writes in. The architecture relies on a single source tree that compiles through platform adapters into native files for supported clients.

## ⚙️ Key details

* **Supported Platforms**: Claude Code, Codex CLI, Antigravity CLI, and OpenCode.
* **File Format**: Works with Obsidian or any plain Markdown folder using standard `.md` files with YAML frontmatter.
* **Onboarding**: The `/onboarding` skill asks about role, language, areas, and integrations, then writes `Meta/vault-map.md`. It maps existing folders without renaming them.
* **Customization**: Users can create domain-specific agents without writing code by using the `/create-agent` command. Custom agents coordinate through the dispatcher and are preserved during updates.

The eight specialized agents perform distinct functions within the vault:

| Agent | Function |
| :--- | :--- |
| Architect | Runs onboarding, creates folders and MOCs, and builds custom agents. |
| Scribe | Turns messy dumps into clean Markdown notes with metadata summaries. |
| Sorter | Files inbox notes, tags confidence, and logs moves for rollback. |
| Seeker | Searches frontmatter metadata first, then falls back to full text. |
| Connector | Finds missing wikilinks and updates MOCs, gating low-confidence notes. |
| Librarian | Audits links, duplicates, frontmatter, and recent filing accuracy. |
| Transcriber | Turns recordings and transcripts into structured meeting notes. |
| Postman | Bridges Gmail, Hey.com, and Google Calendar. |

## 🚀 Availability

Prerequisites include one of the supported agent platforms and a folder for notes (either an Obsidian vault or a plain Markdown directory). The installer asks which platform the user employs (or accepts a flag such as `--platform claude-code`), builds the native files from a single source, and installs them into the vault folder.

#Obsidian #AIAgents #ProductivityTools #Markdown #KnowledgeManagement

---

*Source: [gnekt/My-Brain-Is-Full-Crew](https://github.com/gnekt/My-Brain-Is-Full-Crew)*
