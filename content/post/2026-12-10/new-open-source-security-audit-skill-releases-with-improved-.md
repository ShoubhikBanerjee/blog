---
title: "New open-source security audit skill releases with improved efficiency"
slug: "new-open-source-security-audit-skill-releases-with-improved-efficiency"
description: "A new, improved version of an open-source security-audit-skill has been released, built from lessons learned about finding bugs in source code. This update follows the initial release in June and..."
date: 2026-12-10T12:07:44+05:30
tags: [Security, OpenSource, AIAgents, DevSecOps, CodeAudit]
categories: ["AI", "Cybersecurity", "Software Development", "AI Agents", "Open Source"]
image: "https://blog.cloudflare.com/_emdash/api/media/file/01M9E1GFQXRZM7QRQGZKB03H1B.png"
author: "Shoubhik Banerjee"
draft: false
---

# New open-source security audit skill releases with improved efficiency

A new, improved version of an open-source security-audit-skill has been released, built from lessons learned about finding bugs in source code. This update follows the initial release in June and reflects the growing volume of code being written by AI agents.

## 🧩 How it works
The updated skill shifts the harness into the code itself, meaning that while users still initiate the audit by asking "security audit this codebase," most of the process is handled by code rather than relying solely on the model to run the entire audit. 

*   The skill reads the repository and provides upfront estimates of the number of agents it will run and the approximate time required.
*   It splits the code into small units and assigns a read-only reviewer to each unit, restricted to bug classes that match the specific code.
*   Each reviewer conducts two passes: one following the existing code and another looking for missing checks.
*   A cross-unit pass follows leads that no single reviewer could settle, addressing bugs that only appear between units.
*   A separate checker verifies every finding against the source code, including those discovered in later passes.

## ⚙️ Key details
*   The skill does not require access to a special cyber model; it is designed to run on whatever modern frontier model is already in use.
*   A full audit of a typical service costs approximately $15 to $100 in model spend, making it feasible for large codebases.
*   The new version is more efficient than the first and has been used at scale on internal services to find and fix bugs before they become problems.
*   The first version of the skill, released in June alongside a post on building a vulnerability research harness, has become the most-starred security skill on GitHub with over 80,000 stars.

## 💡 Why it matters
Agents are currently writing code at a fast pace, while models are becoming proficient at finding and exploiting bugs. Historical vulnerabilities like Spring4Shell and Log4Shell demonstrate how fixes can be walked around or how expected behaviors can become attack vectors when attacker input is introduced. This new tool helps proactively identify and fix such issues in codebases.

#Security #OpenSource #AIAgents #DevSecOps #CodeAudit

---

*Source: [Open-sourcing the new security-audit skill: Built from the bugs we found and the ones we missed](https://blog.cloudflare.com/new-security-audit-skill/)*
