---
title: "GitHub Copilot Evals Lets You Create and Run Evaluations via Chat"
slug: "github-copilot-evals-lets-you-create-and-run-evaluations-via-chat"
description: "GitHub Copilot Evals has been introduced, allowing users to create, run, and review evaluations by chatting with Copilot. It runs your task and compares the results to what you expect."
date: 2026-12-17T12:07:32+05:30
tags: [GitHub, Copilot, AI, Evals, DeveloperTools]
categories: ["AI", "AI Tools", "Developer Experience", "GitHub"]
image: "https://blog.github.com/media/blog/how-to-use-evals-to-make-github-copilot-more-effective/header.png"
author: "Shoubhik Banerjee"
draft: false
---

# GitHub Copilot Evals Lets You Create and Run Evaluations via Chat

GitHub Copilot Evals has been introduced, allowing users to create, run, and review evaluations by chatting with Copilot. It runs your task and compares the results to what you expect.

## 🔍 Overview
- GitHub Copilot Evals lets you create, run, and review evals by chatting with Copilot.
- The GitHub Copilot Evals Canvas gives you another way to do the same things: draft and save evals, run them, and read the results.
- Running an eval uses your Copilot AI credits.
- By default, nothing runs without your approval, so you can review the tools, permissions, and costs first.

## 🧩 How it works
- An eval in GitHub Copilot Evals tests a skill, so it needs a skill to point at.
- You start with an empty skill: a SKILL.md with only a name and a short description.
- Think about a task you do regularly, especially one where you repeat instructions or make corrections.
- Example task: Turn meeting notes into action items.
  - Job: After a meeting, turn notes into a list of action items.
  - What you provide: Raw meeting notes.
  - What you want back: A bulleted list of action items.
  - Criteria: Lists every task someone agreed to do, gives each item an owner and due date when mentioned, leaves out non-task discussion, nice to have groups by owner.
  - Missing information: If a task has no owner, mark it "Owner needed".
- A grader could be "Every action item names an owner or says Owner needed."
- Graders that ask an AI model to judge the result also use credits, such as whether a summary is clear.
- Make each criterion specific enough that you could look at a result and tell whether it passes.

## ⚙️ Key details
- Install the tools by following the GitHub Copilot Evals getting started guide for: VS Code extension, VS Code Agents, Visual Studio, GitHub Copilot app, or Copilot CLI.
- GitHub Copilot app only: start a session attached to that folder rather than a standalone chat.
- If you want Copilot to find a task in your past sessions, ask: Look through my recent Copilot sessions.
- Paste the prompt you usually use, or name your skill, plus two or three real inputs, including one where you had to correct the result.

## 💡 Why it matters
- It helps with tasks you do regularly, especially ones where you repeat instructions or make corrections, such as preparing your weekly update, summarizing meeting notes into action items, or reviewing a pull request description.
- It allows you to define specific criteria to check results, like "Fits in five bullets or fewer" gives you a clear way to check "Keep it short."

![figure](https://blog.github.com/images/categories/ai-and-ml.png)

![figure](https://blog.github.com/images/categories/developer-skills.png)

![figure](https://blog.github.com/images/categories/engineering.png)

#GitHub #Copilot #AI #Evals #DeveloperTools

---

*Source: [How to use evals to make GitHub Copilot more effective](https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/)*
