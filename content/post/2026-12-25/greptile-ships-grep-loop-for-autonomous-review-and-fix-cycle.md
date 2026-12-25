---
title: "Greptile Ships Grep Loop for Autonomous Review-and-Fix Cycles"
slug: "greptile-ships-grep-loop-for-autonomous-review-and-fix-cycles"
description: "Greptile released Grep Loop, a shipped feature that automates the cycle where its code reviewer flags a bug, a coding agent pushes a fix, and the reviewer checks the result again. The team built it..."
date: 2026-12-25T12:08:06+05:30
tags: [Greptile, AIcodeReview, AIAgents, GrepLoop, DevTools]
categories: ["AI", "AI Agents", "Developer Tools", "Code Quality", "Automation"]
image: "https://latent.space/og/card/post/greptile/405efea0fa2ab10bd3cc5b261c938d112d768bdfaf6b4212d1b9d336eb84653e.png"
author: "Shoubhik Banerjee"
draft: false
---

# Greptile Ships Grep Loop for Autonomous Review-and-Fix Cycles

Greptile released Grep Loop, a shipped feature that automates the cycle where its code reviewer flags a bug, a coding agent pushes a fix, and the reviewer checks the result again. The team built it after observing customers assembling that loop on their own.

## 🔍 Overview

- In the summer of 2024, a developer at a London medtech company used Greptile's API to review pull requests.
- By the end of that year, review bots accounted for most of the API usage.
- Customers then started wiring Greptile's reviewer back into their coding agents, creating a self-iterating loop.
- After watching customers build that loop, the Greptile team shipped it as Grep Loop.
- Greptile's customers also gave the bot permission to merge pull requests before Greptile officially enabled that capability.

## 🧩 How it works

The core loop is straightforward:

1. Greptile reviews a diff and flags a bug.
2. The coding agent pushes a fix.
3. Greptile re-checks the result.

A key design consideration: a human can roll their eyes at a nitpick and move on, but an agent might dutifully rewrite working code in response to the same comment. That changes how you'd score a reviewer when the audience is an agent rather than a person.

## ⚙️ Key details

| Detail | Fact |
|---|---|
| Version | Greptile released v6 since the original recording |
| Validation Bench (Base, $1) | 69.8% of severe and critical bugs caught |
| Pricing question | Turning down reasoning to get an $8 review down to 50 cents raises the question of which bugs slip through |
| Multi-agent question | Whether a second agent will catch a mistake the first one made remains open |

During an interview with cofounder and CEO Daksh Gupta, his answer on which changes he would let through autonomously depends a lot on whether the diff touches billing. The people who built Greptile knew all the ways it could be wrong.

## 💡 Why it matters

Grep Loop turns a code reviewer from a passive annotation tool into an active participant in the fix cycle. The open questions—how much reasoning to spend per review, whether a second agent reliably catches first-agent mistakes, and how to score a reviewer whose only reader is another agent—will shape how teams configure autonomous review pipelines going forward.

![figure](https://i.ytimg.com/vi/-qR0XiuQCDo/maxresdefault.jpg)

#Greptile #AIcodeReview #AIAgents #GrepLoop #DevTools

---

*Source: [The Death of Human Code Review? — Greptile CEO Daksh Gupta — Latent Space](https://latent.space/p/greptile/)*
