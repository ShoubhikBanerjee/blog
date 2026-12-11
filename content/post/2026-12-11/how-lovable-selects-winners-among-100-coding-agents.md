---
title: "How Lovable Selects Winners Among 100 Coding Agents"
slug: "how-lovable-selects-winners-among-100-coding-agents"
description: "At AI Engineer CODE, Lovable cofounder and CTO Fabian Hedin discussed his team's process for selecting winners from a pool of 100 coding agents tackling the same problem. The team utilizes strict..."
date: 2026-12-11T12:10:48+05:30
tags: [Lovable, CodingAgents, FabianHedin, AIEngineering]
categories: ["AI", "AI Agents", "Software Development", "Engineering Culture"]
image: "https://latent.space/og/card/post/lovable/c2d86f53a41b83e268ed7f6bd56fec95aee0200c46138a7826cbb45eda2a515c.png"
author: "Shoubhik Banerjee"
draft: false
---

# How Lovable Selects Winners Among 100 Coding Agents

At AI Engineer CODE, Lovable cofounder and CTO Fabian Hedin discussed his team's process for selecting winners from a pool of 100 coding agents tackling the same problem. The team utilizes strict filtering criteria, including compilation success and specific operational metrics, to determine which agent-generated solutions are viable.

## 🔍 Overview
- The methodology begins by giving 100 coding agents the same problem.
- Any answer that fails to compile is immediately discarded.
- If all 100 agents produce compilable code, the team moves to more complex evaluation criteria.
- Lovable first identified that its multi-agent system actually made the product worse.

## 🧩 How it works
- **Memory Testing**: One specific problem the team tested immediately was measuring how much memory each preview used.
- **Performance Rewrites**: An engineer proposed rewriting Vite in Rust to address performance or efficiency issues.
- **Rapid Prototyping**: Although Fabian Hedin’s first reaction was to open the Vite source code and pause the effort, the engineer had a working version within a week.
- **Forking Mechanism**: The system involves forking the computer along with the agent to manage state and execution.
- **Drafts Feature**: A feature called Drafts allows users to try several directions at once.

## ⚙️ Key details
- **Commercial Viability**: For a business like Lovable, the ultimate test of an agent’s output is whether a customer actually pays, a metric that takes longer to verify than running TypeScript.
- **Visual Homogeneity**: AI-generated apps often look alike, which is a known characteristic of current generation methods.
- **Pricing Impact**: A billing model of one credit per message resulted in Lovable losing money.
- **Future Capabilities**: The discussion included the requirements for an agent to incorporate a company.

## 💡 Why it matters
- The shift from simple compilation checks to business outcomes (like customer payment) highlights the maturing of AI coding agents.
- The ability to fork the computer and use Drafts for multiple directions improves the development workflow for complex tasks.
- The anecdote regarding the Rust rewrite demonstrates that engineers can rapidly validate and implement significant architectural changes proposed or facilitated by agent workflows.

#Lovable #CodingAgents #FabianHedin #AIEngineering

---

*Source: [Inside Lovable: Engineering the $13B Vibe Coding Machine — A Latent Space × Syntax.fm Special — Latent Space](https://latent.space/p/lovable/)*
