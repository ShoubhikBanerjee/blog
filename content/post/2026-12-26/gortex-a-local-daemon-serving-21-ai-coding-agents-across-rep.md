---
title: "Gortex: A Local Daemon Serving 21 AI Coding Agents Across Repositories"
slug: "gortex-a-local-daemon-serving-21-ai-coding-agents-across-repositories"
description: "A new local daemon, Gortex, has been introduced to serve multiple AI coding agents simultaneously, indexing repositories into a graph and providing fresh, cross‑service context."
date: 2026-12-26T06:07:12+05:30
tags: [Gortex, AIagents, LocalDaemon, CodeIndexing, OpenSource]
categories: ["AI", "Software Development", "AI Agents", "Open Source", "Programming Tools"]
image: "https://avatars.githubusercontent.com/u/510788?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Gortex: A Local Daemon Serving 21 AI Coding Agents Across Repositories

A new local daemon, Gortex, has been introduced to serve multiple AI coding agents simultaneously, indexing repositories into a graph and providing fresh, cross‑service context.

## 🔍 Overview
- 258 languages supported
- 21 coding agents out of the box (Claude Code, Codex CLI, Cursor, VS Code / Copilot, Copilot CLI, Gemini CLI, Antigravity, Kiro, Windsurf, Zed, Cline, Continue, Kilo Code, OpenCode, Aider, Hermes, Kimi, Muse, OpenClaw, Pi and Oh My Pi)
- One local daemon serves all agents in parallel
- Eight agents share one index, not eight
- 100 % local, no npm, pip or dependency chain
- Signed binary, Apache‑2.0 license

## 🧩 How it Works
- Gortex indexes repositories into a graph of symbols, calls, types, routes and cross‑service contracts
- The graph is kept current as files change via a file watcher that updates on every save
- Edits made through Gortex appear in the next read
- Each agent receives the exact source, callers and blast radius in one call, fresh after every edit
- Every answer includes a freshness indicator, so an agent can wait for the index instead of trusting an old one
- HTTP routes, gRPC, GraphQL, message topics, WebSocket events, env vars, OpenAPI and Temporal workflows are matched across repositories, enabling cross‑service “who calls this endpoint?” queries
- Every edge records how it was resolved (tree‑sitter, Gortex’s own resolvers, a language server or SCIP index)
- Agents can edit by symbol, preview what a change would break, find the tests to run, and review a pull request against the graph
- Gortex provides functions such as `find_usages`, `get_callers`, `get_call_chain` and `verify_change` (broken callers and interface implementors across the repo)
- One background process serves every agent session and every git worktree on the machine, each with its own view

## ⚙️ Key Details
- Communication via MCP or a plain CLI
- Installer checks the SHA‑256 sum and the cosign signature
- Builds: Linux and Windows are statically linked; macOS is notarized
- Every release is cosign‑signed with SLSA 3 provenance, allowing verification before execution
- Supported installation methods: Homebrew, .deb / .rpm / .apk, Scoop, the Claude Code plugin and source builds
- Management commands: `gortex doctor` checks the setup, `gortex upgrade` updates in place, and `gortex uninstall` removes Gortex from a repository

## 🚀 Availability
- One signed binary serves all agents; no separate installations needed
- The installer configures every agent it finds
- All releases are available for Linux, Windows, macOS and various package managers

## 💡 Why it Matters
- A single daemon reduces resource usage and simplifies configuration
- Agents share one up‑to‑date index, improving performance and consistency
- Freshness information lets agents decide whether to trust cached data
- Cross‑service call mapping enhances understanding of complex codebases
- Open‑source, signed, and provenance‑verified builds provide security and trust

#Gortex #AIagents #LocalDaemon #CodeIndexing #OpenSource

---

*Source: [zzet/gortex](https://github.com/zzet/gortex)*
