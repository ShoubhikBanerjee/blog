---
title: "GitHub shares internal examples of practical Copilot agent skills"
slug: "github-shares-internal-examples-of-practical-copilot-agent-skills"
description: "GitHub has highlighted practical examples of agent skills built by its employees for internal workflows, including documentation sorting, social media captioning, uptime reviews, and legal summary..."
date: 2026-12-21T22:07:33+05:30
tags: [Copilot, GitHub, agentskills, productivity, automation]
categories: ["AI", "AI Agents", "Developer Skills", "Developer Tools", "Productivity"]
image: "https://blog.github.com/media/blog/these-are-the-copilot-skills-github-employees-use-every-day/header.png"
author: "Shoubhik Banerjee"
draft: false
---

# GitHub shares internal examples of practical Copilot agent skills

GitHub has highlighted practical examples of agent skills built by its employees for internal workflows, including documentation sorting, social media captioning, uptime reviews, and legal summary verification.

## 🧩 How it works
An agent skill is a folder containing a SKILL.md file that instructs Copilot on when and how to execute a task. Once created, a team can share the folder and review changes in a pull request to improve the instructions collectively. In a specific documentation example, a skill named sort-docs teaches Copilot to distinguish between articles and shared snippets by inspecting file paths, categorizing .md files under content/ as articles, .md files under data/reusables/ as shared snippets, and all other files as manual checks. Users trigger and validate these skills by typing /skills reload and asking Copilot to classify specific files.

## 🧩 Employee examples
GitHub staff members use agent skills for various specialized workflows.

| Person | Role | Skill | Function |
| :--- | :--- | :--- | :--- |
| Laura Coursen | Technical Writer | sort-docs | Finds and opens pages she needs to check |
| Dan Velton | GitHub Legal | Eyeball plugin | Puts highlighted screenshots of relevant excerpts next to analysis in a Word document to check AI summaries against source text |
| Amanda Evans Kramer | Social Media | embed-captions | Breaks supplied SRT captions into short cues and burns them into video, using Mona Sans in a rounded box within a safe zone to avoid app UI |
| Mike Crittenden | Engineering Manager | slo-review | Compares a service's uptime target with internal guidelines and lists differences |
| User | - | Cat Herder | Looks for replies across accessible conversations, emails, and GitHub threads |

## ⚙️ Key details
To share a skill with a project, a user opens a pull request with the .github/skills/<name>/SKILL.md file. Each person involved needs access to the repository, Copilot, and any tools or data required for the workflow.

#Copilot #GitHub #agent-skills #productivity #automation

---

*Source: [These are the Copilot skills GitHub employees use every day](https://blog.github.com/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/)*
