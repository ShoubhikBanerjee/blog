---
title: "NeoLabHQ Context Engineering Kit v3.1 Adds Code-Reviewer Agent and DDD/SOLID Rules"
slug: "neolabhq-context-engineering-kit-v3-1-adds-code-reviewer-agent-and-ddd-solid-rules"
description: "NeoLabHQ has released version 3.1.0 of its Context Engineering Kit, a marketplace of hand-crafted Claude Code Skills and advanced context engineering patterns designed to improve AI agent result..."
date: 2026-12-25T22:06:45+05:30
tags: [ClaudeCode, AIAgents, ContextEngineering, SpecDrivenDevelopment, LLMTooling]
categories: ["AI", "AI Agents", "Developer Tools", "Code Generation", "Prompt Engineering"]
image: "https://avatars.githubusercontent.com/u/208055522?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# NeoLabHQ Context Engineering Kit v3.1 Adds Code-Reviewer Agent and DDD/SOLID Rules

NeoLabHQ has released version 3.1.0 of its Context Engineering Kit, a marketplace of hand-crafted Claude Code Skills and advanced context engineering patterns designed to improve AI agent result quality and predictability with a minimal token footprint. The update focuses on enhancing the Spec-Driven Development (SDD) plugin by embedding DDD/SOLID rules into the developer agent and adding a dedicated code-reviewer agent that applies functional and OOP best-practices rules together with Muda waste analysis to reduce code complexity and duplication.

## 🔍 Overview

The Context Engineering Kit is a collection of advanced context engineering techniques and patterns built around a minimal token footprint. It is based on prompts that developers at NeoLabHQ have used daily, supplemented by plugins drawn from benchmarked papers and high-quality projects. Each plugin is focused on meaningfully improving agent results in a specific area, and the kit is designed so that users can install only the plugins they need.

The marketplace is compatible with OpenCode, Cursor, Antigravity, Gemini CLI, and others, and includes a CodeRabbit open-source alternative. Skills follow the agentskills.io open specification, and the SDD plugin is based on the Arc42 specification standard for software development documentation.

## 🧩 How It Works

- **Token-Efficient architecture:** The kit prefers command-oriented skills with sub-agents over general information skills, minimizing unnecessary context population. Carefully crafted prompts and architecture keep the footprint low.
- **Granular installation:** Each installed plugin loads only its specific agents, commands, and skills without overlap or redundant skills.
- **Automatically used skills and self-explanatory commands** reduce setup friction. The kit is easy to install and use without any dependencies.
- **DDD plugin** now includes Clean Architecture, DDD, SOLID, Functional Programming, and other pattern examples as rules automatically added to the context during code writing.
- **Tech Stack plugin** automatically injects TypeScript best practices when the agent reads or writes TypeScript files.

## ⚙️ Key Details: Recent Version Changes

| Version | Change |
|---------|--------|
| v3.1.0 | SDD plugin improved: DDD/SOLID rules embedded in the developer agent; dedicated code-reviewer agent added that applies functional and OOP best-practices rules with Muda waste analysis |
| v3.0.0 | Support added for AMP and Hermes agents |
| v2.2.0 | Subagent-Driven Development plugin reworked as a distilled SDD using meta-judge and judge sub-agents for on-the-fly specification generation in parallel to implementation |
| v2.1.0 | SDD plugin agents now include high-level code quality guidelines from the DDD plugin |
| v2.0.0 | SDD plugin rewritten from scratch; produces working code in 99% of cases on real-life production projects |

## 🚀 Availability

Installation is straightforward through the Claude Code plugin system:

- Open Claude Code and add the marketplace: `/plugin marketplace add NeoLabHQ/context-engineering-kit`
- Install any plugin (e.g., reflexion): `/plugin install reflexion@NeoLabHQ/context-engineering-kit`

Each installed plugin loads only its specific agents, commands, and skills into Claude's context.

## 💡 Why It Matters

The kit targets a practical problem: agent output quality and predictability in real development workflows. By combining proven techniques validated by reputable benchmarks and studies with a granular, token-efficient plugin architecture, developers can selectively pull in focused capabilities—such as spec-driven development, code review, or language-specific best practices—without bloating the context window.

#ClaudeCode #AIAgents #ContextEngineering #SpecDrivenDevelopment #LLMTooling

---

*Source: [NeoLabHQ/context-engineering-kit](https://github.com/NeoLabHQ/context-engineering-kit)*
