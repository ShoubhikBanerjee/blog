---
title: "EvoX Genesis 0.14.3 Enables Recursive AI-Driven Software Evolution"
slug: "evox-genesis-0-14-3-enables-recursive-ai-driven-software-evolution"
description: "EvoX has released version 0.14.3 of its autonomous system, EvoX Genesis, adding recursive agent coordination and new interface features."
date: 2026-12-01T06:13:27+05:30
tags: [AIAgents, Rust, WebGL, OpenSource, SoftwareEvolution]
categories: ["AI", "Machine Learning", "AI Agents", "Software Engineering", "Programming Languages"]
image: "https://avatars.githubusercontent.com/u/67092931?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# EvoX Genesis 0.14.3 Enables Recursive AI-Driven Software Evolution

EvoX has released version 0.14.3 of its autonomous system, EvoX Genesis, adding recursive agent coordination and new interface features.

## 🔍 Overview
- EvoX Genesis is an autonomous system for long-horizon software evolution that recursively builds, continues, and transforms complex software from high-level objectives.
- It uses open-source AI agents for software development.
- Genesis coordinates agents to build, validate, and evolve the described software.

## 🧩 How it Works
- The local MCP endpoint exposes task submission, progress, messaging, pause/resume, and cancellation to compatible coding agents.
- Genesis runs the development work with its own configured models; the caller supplies context and checks returned changes.
- Managers break down the goal, delegate tasks, and review results.
- Executors implement and validate candidate changes in isolated Git worktrees.
- An accepted software version records what has been built; a repository path defines context, responsibility, and scope.

## ⚙️ Key Details
- Start a new project or bring an existing repository. Describe the outcome and constraints; Genesis decomposes the work as needed.
- Watch the recursive agent tree, inspect tasks and model usage, review diffs, and monitor running processes in the dashboard.
- Continue from accepted results, refine the objective, or move execution to a server while keeping your local dashboard.
- The current main branch also brings project history and Git changes, branches, and commits into the project workbench, with GitHub Issues accessible from its Git panel.
- The latest interface changes follow the v0.14.3 release.
- Resumable tasks also preserve agent checkpoints so an interrupted run can continue with its saved context.

## 🚀 Availability
- Download Genesis for macOS, Linux, or Windows from the website; the installer is selected for your platform and all published builds are available in GitHub Releases.
- Use a current desktop or headless release (v0.14.3 includes MCP), or build from source, then follow the guide to configure a local credential and connect your MCP host.
- Configure a provider profile in Settings (API key or supported subscription OAuth), then choose its default model and, where supported, reasoning effort.

## 💡 Related Work
- A Rust-based C compiler built from scratch passes 220 / 220 c-testsuite.
- 13 Fortran modules redeveloped in Rust.
- 1,052 / 1,052 (0 failures) Rust test suite.
- A software WebGL renderer in TypeScript achieves 2,017 / 2,019 (99.90%) Khronos WebGL CTS.
- Latest evidence: EvoX Compiler – 2026-10-28.

| Software | Test Results |
|---|---|
| Rust-based C compiler | 220 / 220 c-testsuite |
| Fortran modules (redesveloped) | 13 modules |
| Rust test suite | 1,052 / 1,052 (0 failures) |
| WebGL renderer | 2,017 / 2,019 (99.90%) Khronos WebGL CTS |

#AIAgents #Rust #WebGL #OpenSource #SoftwareEvolution

---

*Source: [EMI-Group/genesis](https://github.com/EMI-Group/genesis)*
