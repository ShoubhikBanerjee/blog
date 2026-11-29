---
title: "PlanExe v2: Open-source local planning tool for complex projects"
slug: "planexe-v2-open-source-local-planning-tool-for-complex-projects"
description: "PlanExe v2 has been released, building upon the v1 repository as an improvement for planning complex projects. This new version is an open-source software tool designed for people and AI agents that..."
date: 2026-11-29T22:08:58+05:30
tags: [PlanExe, OpenSource, ProjectManagement, Claude, AIPlanning, Productivity]
categories: ["AI", "AI Tools", "Software Development", "Project Management", "Productivity"]
image: "https://avatars.githubusercontent.com/u/257401596?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# PlanExe v2: Open-source local planning tool for complex projects

PlanExe v2 has been released, building upon the v1 repository as an improvement for planning complex projects. This new version is an open-source software tool designed for people and AI agents that need to create structured plans for consulting-scale, multi-phase initiatives, rather than everyday task lists or small personal projects.

## 🧩 How it works
PlanExe transforms a plain language project brief into an editable planning baseline in roughly 65–90 minutes. The tool examines a project from several planning perspectives and combines the results into one self-contained interactive report. It is important to note that the result is not a substitute for stakeholder participation or professional sign-off.

## ⚙️ Key details
The output of a PlanExe run commonly includes a structured set of artifacts:

| Component | Description |
| :--- | :--- |
| Executive Summary | Outlines project purpose, assumptions, constraints, and unanswered questions. |
| Strategic Choices | Details strategic choices and alternative scenarios. |
| Work Structure | Includes a work breakdown structure and dependency-aware Gantt chart. |
| Governance | Defines governance bodies, decision rights, and escalation paths. |
| Stakeholders | Covers roles, stakeholders, and engagement approaches. |
| Risk Management | Contains a risk register, SWOT analysis, and mitigation proposals. |
| Critical Review | Features a premortem, expert criticism, premise attack, and self-audit. |
| Documentation | Lists documents to create, find, and data to collect. |
| Source Artifacts | Provides an editable bundle of Markdown, JSON, and CSV source artifacts. |

PlanExe does not hide the planning process inside a chat transcript. Instead, each run produces a folder of readable source artifacts alongside the final report. Users can edit any intermediate file and regenerate only the work that depends on that change, while preserving earlier work that has been accepted. This allows users to refine the reasoning behind a plan, not merely rewrite its final prose. Additionally, users can resume an interrupted run without repeating work already finished and read the log of every prompt and response behind the report.

## ⚙️ Technical Implementation
PlanExe v2 is a small Python program that you clone and run on your own machine. There is no hosted service and no PlanExe account; every generated plan is kept as files on your own disk. The system makes its model calls through the Claude Code CLI, using your Claude subscription. To get started, you only need Python 3.11 and the Claude Code CLI.

## 💡 Why it matters and Limitations
Generated claims, budgets, dates, laws, engineering assumptions, and risk estimates may be wrong or incomplete. The tool is intended to expose assumptions, focus conversations, and accelerate planning—not to serve as proof that a project is safe, feasible, funded, or approved. Because PlanExe v2 sends your project brief and intermediate planning material to Anthropic through the Claude Code CLI, it should not be used for material that must not leave systems you control. Running PlanExe yourself does not remove your legal, ethical, security, or professional responsibilities.

#PlanExe #OpenSource #ProjectManagement #Claude #AIPlanning #Productivity

---

*Source: [PlanExeOrg/PlanExe](https://github.com/PlanExeOrg/PlanExe)*
