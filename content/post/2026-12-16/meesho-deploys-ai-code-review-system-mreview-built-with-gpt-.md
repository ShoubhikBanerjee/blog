---
title: "Meesho Deploys AI Code Review System mReview Built With GPT-6.1 Sol"
slug: "meesho-deploys-ai-code-review-system-mreview-built-with-gpt-6-1-sol"
description: "Meesho, an Indian e-commerce marketplace, has built an automated code review system called mReview using GPT‑6.1 Sol and the Codex SDK. The system checks for proven bugs during development and flags..."
date: 2026-12-16T18:08:19+05:30
tags: [Meesho, AICodeReview, GPT6, CodexSDK, DeveloperTools, SoftwareEngineering]
categories: ["AI", "AI Agents", "Software Development", "E-commerce", "Code Review"]
image: "https://images.ctfassets.net/kftzwdyauwt9/1ZxLeBjivfDXeYCjecRiM5/97480570d4b4c9a6afa77ecb7b76e762/meesho-vellum-seo-layout-proof.png?w=1600&h=900&fit=fill"
author: "Shoubhik Banerjee"
draft: false
---

# Meesho Deploys AI Code Review System mReview Built With GPT-6.1 Sol

Meesho, an Indian e-commerce marketplace, has built an automated code review system called mReview using GPT‑6.1 Sol and the Codex SDK. The system checks for proven bugs during development and flags higher‑risk changes for human review, aiming to catch problems before they merge.

## 🔍 Overview
- Meesho created mReview to catch bugs while developers are still working on a change.
- The system tracks two metrics: the share of bugs mReview catches on its own and the share of its comments that developers resolve.
- Principal engineer Vibin Reddy notes that developers resolve comments only when they trust the tool.
- The team operates on the principle that missing a bug costs more than a false alarm at this stage.

## 🧩 How it works
mReview uses a multi‑agent pipeline:
- A finding agent checks each potential issue; if it cannot point to code that supports the finding, mReview omits it from the pull request comments.
- A second agent combines duplicate findings and selects the most important issues; only blockers and warnings are posted to the pull request.
- The system also assesses the risk level of each pull request.
- When uncertain, it assigns a higher risk level so an engineer can take a closer look.
- A pull request is approved automatically only when it is rated low risk and every comment on it has been resolved.
- Low‑risk changes move faster, while reviewers focus their time on changes that could affect other services.

## ⚙️ Key details
- Built with GPT‑6.1 Sol and the Codex SDK.
- Vibin Reddy: "You can throw very hard problems and also lots of data at it, which previously used to be very costly and just wouldn't scale."
- In one example, a pull request added product prices to an analytics report with a test meant to verify each price stayed aligned with the correct item.
- mReview flagged a blocker: swapping two items would not change the test result, meaning the test would pass even if the order was wrong and never checked which item each price belonged to.
- The engineer added the missing check and pushed the fix within seconds, before the change merged.
- Reddy notes that a test that cannot fail is easy to miss in review because nothing breaks, and catching such tests matters more as coding agents write more of the tests.

## 💡 Why it matters
- Automated review catches subtle logic errors (like tests that cannot fail) that human reviewers often miss.
- Risk‑based routing lets low‑risk changes merge quickly while concentrating human attention on cross‑service impact.
- Trust is measured by developer resolution of comments, creating a feedback loop for tool improvement.

#Meesho #AICodeReview #GPT6 #CodexSDK #DeveloperTools #SoftwareEngineering

---

*Source: [How Meesho lets AI clear low-risk pull requests](https://openai.com/business/customer-stories/meesho-code-review-codex/)*
