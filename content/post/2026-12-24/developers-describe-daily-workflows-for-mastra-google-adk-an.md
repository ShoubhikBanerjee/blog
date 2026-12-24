---
title: "Developers Describe Daily Workflows for Mastra, Google ADK, and OpenHands"
slug: "developers-describe-daily-workflows-for-mastra-google-adk-and-openhands"
description: "Recent accounts from backend and solutions engineers detail their daily development workflows using three distinct open-source and commercial AI agent frameworks: Mastra, Google ADK, and OpenHands...."
date: 2026-12-24T22:10:46+05:30
tags: [AIAgents, Mastra, GoogleADK, OpenHands, TypeScript]
categories: ["AI", "AI Agents", "Developer Tools", "Open Source", "Software Engineering"]
image: "https://avatars.githubusercontent.com/u/371981452?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Developers Describe Daily Workflows for Mastra, Google ADK, and OpenHands

Recent accounts from backend and solutions engineers detail their daily development workflows using three distinct open-source and commercial AI agent frameworks: Mastra, Google ADK, and OpenHands. These developers highlight specific practices for building, debugging, and deploying AI agents and coding tools, with a strong emphasis on evaluation sets and tracing for quality control.

## 🔍 Overview

The evidence describes three distinct use cases:
*   **Mastra:** A backend engineer at a small logistics software shop uses the TypeScript framework for internal tooling, specifically support-triage agents and document lookup over shipping contracts.
*   **Google ADK:** A solutions engineer at a mid-sized logistics firm builds internal support agents for multi-agent routing, shipping them to Windows desktop fleets and cloud runtimes.
*   **OpenHands:** A backend engineer at a logistics SaaS automates dependency bumps, CI fixes, and endpoint rewrites in a monorepo using the open-source coding agent.

## 🧩 How it works

Each framework supports different development patterns:
*   **Mastra Workflows:** Developers start in the local dev playground, running agents against saved prompts. The process involves editing tools and tweaking workflow steps in TypeScript. When agents misbehave, users utilize the tracing view to see exactly which step returned what data, rather than guessing from the final output.
*   **Google ADK Architecture:** Work centers on agent definition files. Support triage agents route tickets to smaller specialist agents. Engineers tune the orchestrator's routing instructions and run test prompts in a local runner. Debugging involves reading the runner's event stream to identify which agent fired and what arguments tools received. If sub-agents grab wrong requests, the fix is typically sharper routing instructions in the orchestrator rather than added code.
*   **OpenHands Automation:** Users point the agent at a local repo and wait for a repo-aware scan. They write a two or three-step plan to define boundaries. The agent executes steps in a sandbox. If the plan goes sideways, the user stops execution, edits the plan, and restarts from the last checkpoint. The sandbox snapshot ensures bad runs do not touch the working tree, and all changes land as reviewable patches.

## ⚙️ Key details

Specific technical practices recommended or observed include:
*   **Mastra:** Scaffold projects with the CLI and keep the generated structure. Wire up a real model provider in the config early, as odd behavior often traces back to default settings.
*   **Google ADK:** Copy existing agent folders rather than starting empty. Keep tool definitions at defaults. Use the local runner for smoke tests, as local tool paths behave differently from cloud ones.
*   **OpenHands:** Set sandbox disk and memory limits before the first real task, capping them at half the machine's resources to prevent long runs from consuming hardware. Review diffs in the built-in patch viewer, which takes longer than writing prompts.

## 🧪 The Role of Evaluation

All three engineers emphasize the non-negotiable need for evaluation sets before shipping:
*   **Mastra:** Run workflows against a fixed set of test cases with a scorer attached before merging to ensure prompt tweaks do not break other cases.
*   **Google ADK:** Export the agent bundle and run the eval set one last time. This habit catches routing regressions that look fine in manual tests but fail when agents compete for requests.
*   **OpenHands:** While focused on code generation, the workflow concludes with a human review of the diff, running the local test suite, and committing from the terminal or opening a PR. The final merge decision remains human.

## 🚀 Availability

*   **Mastra:** An open-source TypeScript framework maintained by its own team.
*   **Google ADK:** An open agent development kit from Google for building agents across Windows and cloud runtimes. This write-up is independent and not affiliated with Google.
*   **OpenHands:** An open-source AI coding agent maintained by its community and contributors, supporting terminal and desktop workflows with sandboxed execution.

#AIAgents #Mastra #GoogleADK #OpenHands #TypeScript

---

*Source: [l0ud-fox03/mastra-ai](https://github.com/l0ud-fox03/mastra-ai)*
*Source: [dongsheikh27/google-adk](https://github.com/dongsheikh27/google-adk)*
*Source: [adelcetin/openhands](https://github.com/adelcetin/openhands)*
