---
title: "Spec Workflow MCP Server Enforces Plan-First Development"
slug: "spec-workflow-mcp-server-enforces-plan-first-development"
description: "Spec Workflow is a Model Context Protocol (MCP) server designed to enforce a structured, spec-driven development workflow for AI-assisted software development. The tool requires AI coding agents to..."
date: 2027-01-01T18:07:03+05:30
tags: [MCP, AIcoding, SpecWorkflow, DeveloperTools, LLMops]
categories: ["AI", "AI Agents", "Developer Tools", "Software Engineering", "Model Context Protocol"]
image: "https://avatars.githubusercontent.com/u/141590831?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Spec Workflow MCP Server Enforces Plan-First Development

Spec Workflow is a Model Context Protocol (MCP) server designed to enforce a structured, spec-driven development workflow for AI-assisted software development. The tool requires AI coding agents to write a plan before writing code, featuring a real-time web dashboard and VSCode extension for monitoring project progress.

## 🔍 Overview
The core function of Spec Workflow is to ensure that an AI coding agent writes a plan before it writes code. When you request a spec, such as "Create a spec for password reset by email," the agent generates three distinct documents in sequence:

*   **Requirements**: The initial document outlining the necessary features.
*   **Design**: The technical architecture or design document.
*   **Tasks**: The actionable list of steps to complete the implementation.

## 🧩 How it works
The workflow operates through a review cycle where the user controls the agent's progression:

1.  The agent writes the three documents one after another.
2.  The user reviews each document in the dashboard.
3.  The user approves the document or comments to request changes.
4.  The agent waits for this decision before proceeding to the next step.

Once approved, the agent works through the tasks. The dashboard displays the progress and maintains a log of what has been built. All documents are stored as Markdown files in the `.spec-workflow` folder of the project.

## ⚙️ Key details
The dashboard serves as a central hub for managing multiple projects:

*   **Central Management**: One dashboard shows all your projects and acts as the MCP server for them.
*   **Review Interface**: The overview shows items waiting for review and the status of each spec.
*   **Task Tracking**: The task list follows the agent as it works.
*   **Search**: Users can find any spec, document, task, or review using the `Ctrl+K` shortcut.
*   **Configuration**: The "Connect" section in the dashboard provides the setup for each AI tool with your address, ready to copy. After adding the configuration, the AI tool must be restarted.

## 🚀 Availability
Spec Workflow is free and maintained by one person. To use it, you need Node.js 26 or newer and an AI tool that supports MCP, such as Claude Code, Codex, or Cursor.

To start the dashboard, run the following command in a terminal and keep it open:

```bash
npx -y @pimzino/spec-workflow-mcp@latest --dashboard
```

This opens `http://localhost:5000` in your browser. Alternatively, if you use VS Code, you can review specs directly within the Spec Workflow extension. For tools that start a server for each project over stdio, the guide provides an alternative configuration method.

#MCP #AIcoding #SpecWorkflow #DeveloperTools #LLMops

---

*Source: [Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)*
