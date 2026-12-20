---
title: "rsc is a new MIT-licensed meta-harness for 19 AI assistants"
slug: "rsc-is-a-new-mit-licensed-meta-harness-for-19-ai-assistants"
description: "rsc is a new MIT-licensed meta-harness designed to provide a coherent project setup for users working with AI assistants. It supports 19 assistant targets, including Claude Code and Codex, and..."
date: 2026-12-20T18:07:06+05:30
tags: [rsc, AIharness, ClaudeCode, Codex, DevTools]
categories: ["AI", "AI Agents", "Developer Tools", "Workflow Automation"]
image: "https://avatars.githubusercontent.com/u/20164590?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# rsc is a new MIT-licensed meta-harness for 19 AI assistants

rsc is a new MIT-licensed meta-harness designed to provide a coherent project setup for users working with AI assistants. It supports 19 assistant targets, including Claude Code and Codex, and operates via a project-local setup that users can inspect, share, and maintain.

## 🧩 How it works
The harness is installed locally by running `npx @ericrisco/rsc@latest onboard`. Rsc-harness makes its choices explicit by reading evidence within your project root, asking about your goals and assistants, and preparing an inspectable plan before applying it. If project evidence changes before acceptance, the system requires a review of a fresh plan. Later, users can run `rsc reassess` to report new needs without silent installations. 

The setup includes specific conventions for project management:
- A local `02-DOCS/` wiki for project context, decisions, and evidence.
- A `01-TOOLS/` convention for documenting real connections and their checks.
- Working rules and provider-specific hooks with explicit support limits.

## ⚙️ Key details
Rsc is built to preserve your existing environment, meaning you keep your editor, model, and existing project. The tool supplies the harness around these existing elements. It also offers a selection of skills from 273 available options, loaded progressively when relevant. Users can install an individual skill into an existing rsc project without adopting a whole workflow. 

| Component | Function |
| :--- | :--- |
| `02-DOCS/` | Stores project context, decisions, and evidence |
| `01-TOOLS/` | Documents real connections and their checks |
| `rsc reassess` | Reports new needs without silently installing them |

## 💡 Why it matters
It can equip both software projects and business workflows. Model and external-service costs remain with their providers. Use rsc when you already work with an assistant and want a coherent, inspectable project setup.

#rsc #AIharness #ClaudeCode #Codex #DevTools

---

*Source: [ericrisco/rsc-harness](https://github.com/ericrisco/rsc-harness)*
