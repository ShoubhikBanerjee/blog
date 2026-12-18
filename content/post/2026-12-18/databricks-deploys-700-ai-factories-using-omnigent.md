---
title: "Databricks Deploys 700 AI Factories Using Omnigent"
slug: "databricks-deploys-700-ai-factories-using-omnigent"
description: "Databricks has built over 700 AI factories that merged 46000 pull requests in the last month to tune service performance, migrate legacy codebases, smooth customer UX friction and run code reviews."
date: 2026-12-18T06:20:06+05:30
tags: [AIFactories, Omnigent, Automation, SoftwareEngineering]
categories: ["AI", "Artificial Intelligence", "Software Engineering", "Data Engineering", "Automation"]
image: "https://www.databricks.com/sites/default/files/blog_images/how-databricks-runs-700-software-factories-on-blog-img-og.png"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks Deploys 700 AI Factories Using Omnigent

Databricks has built over 700 AI factories that merged 46000 pull requests in the last month to tune service performance, migrate legacy codebases, smooth customer UX friction and run code reviews.

## 🔍 Overview
Factories run on Omnigent, an open-source meta-harness that provides one interface for running Claude Code, Codex, and other harnesses and switching models. The post covers how factories work and how engineering teams are automating recurring work using five new features in Omnigent: automations, workflows, Kanban boards, cross-harness memory and orchestration tools.

## 🧩 How it works
Each task starts with an orchestrator session that breaks the task into subtasks and assigns them to workers, each with its own harness and sandbox.
A sandbox isolates the session so an agent can install packages and run builds and tests without affecting anything else, and it stays alive as long as the work takes.
Sandboxes can be customized with a custom image that includes required packages, tools and configuration before the session starts.
Work can be triggered by a schedule or by events such as a Jira ticket, a Slack message or a PagerDuty alert.
Steps are encoded as a workflow, so the agent cannot skip validation or improvise the plan.
Before each task, agents read from their memory and the repository's context.
After completing the task, agents write what they learned to memory so future runs avoid repeating assumptions or mistakes.
Omnigent provides built-in orchestration tools via the Omnigent MCP server, allowing the orchestrator to choose any coordination strategy.
An agent can start new sessions with any harness or model, each in its own git worktree or sandbox to avoid overlapping changes.
The orchestrator can dispatch tasks to multiple workers simultaneously and collect each result as soon as the worker finishes, with a cost budget per worker that requires your approval before spending more.
Every worker is an Omnigent session, so you can open its transcript and steer the agent.
You can @-mention any session in a prompt; the agent can read the session's recent history or send it a message, enabling you to reference earlier findings without copying them.

## ⚙️ Key details
- 700+ factories merged 46000 PRs in the last month.
- 92% of merged PRs required no additional human iteration.
- A reliability factory merged more than 650 PRs (150 bug fixes, 2000 tests) in the last ten days.
- An on-call factory root-caused and fixed 65% of alert issues and prevented repeat outages.
- A support factory resolved 58% of escalation tickets autonomously and improved 24-hour resolution from 27% to 70%.
- Five new Omnigent features enable automation: automations, workflows, Kanban boards, cross-harness memory and orchestration tools.
- Each worker runs under a cost budget that must be approved before additional spending.
- Automations can be configured to run on chosen compute, allowing them to continue after the user shuts down their laptop.

## 🚀 Availability
- Automations can keep running after you shut your laptop.
- Work can be triggered by a schedule or by events such as a Jira ticket, a Slack message or a PagerDuty alert.

## 💡 Why it matters
- Factories merged 46000 PRs for performance tuning, legacy migration and bug fixes.
- 92% of merges required no extra human iteration, showing high automation efficiency.
- On-call factory fixed 65% of alert issues and prevented repeat outages.
- Support factory increased 24-hour resolution from 27% to 70% and resolved 58% of escalation tickets autonomously.

![figure](https://www.databricks.com/sites/default/files/blog_images/how-databricks-runs-700-software-factories-on-blog-img-2.png)

![figure](https://www.databricks.com/sites/default/files/blog_images/how-databricks-runs-700-software-factories-on-blog-img-3.png)

![figure](https://www.databricks.com/sites/default/files/blog_images/how-databricks-runs-700-software-factories-on-blog-img-4.png)

#AIFactories #Omnigent #Automation #SoftwareEngineering

---

*Source: [How Databricks runs 700+ software factories on Omnigent](https://www.databricks.com/blog/how-databricks-runs-700-software-factories-omnigent)*
