---
title: "AWS and Strands Release Agentic OS with Optimized Deep Research Agent"
slug: "aws-and-strands-release-agentic-os-with-optimized-deep-research-agent"
description: "This update details the Agentic OS, an open-source layer designed to run agents with deterministic coordination, alongside a Deep Research agent optimized for performance."
date: 2026-12-07T22:12:04+05:30
tags: [A, W, S, Q, u, i, c, k, A, g, e, n, t, i, c, A, I, O, p, e, n, S, o, u, r, c, e, D, e, e, p, R, e, s, e, a, r, c, h, T, h, r, e, a, d, M, a, n, a, g, e, m, e, n, t]
categories: ["AI", "A", "I", "A", "g", "e", "n", "t", "s", ",", "S", "o", "f", "t", "w", "a", "r", "e", "A", "r", "c", "h", "i", "t", "e", "c", "t", "u", "r", "e", ",", "O", "p", "e", "n", "S", "o", "u", "r", "c", "e", ",", "M", "a", "c", "h", "i", "n", "e", "L", "e", "a", "r", "n", "i", "n", "g"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/04/ML-22494-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS and Strands Release Agentic OS with Optimized Deep Research Agent

This update details the Agentic OS, an open-source layer designed to run agents with deterministic coordination, alongside a Deep Research agent optimized for performance.

## 🔍 Overview
The system, shared as open source under Strands Agents and AI Functions, utilizes a layer called the "agentic OS." The Deep Research capability, capable of generating reports and cited documents, was ported to this OS in two weeks after being a standalone system for six months.

## 🏗️ Architecture and Coordination
The architecture relies on a coordination layer, built as plain code without a model, to ensure deterministic decisions. It assigns threads to workers, manages message passing, and enforces a priority system:

*   **Coordinator:** Makes deterministic decisions about worker allocation for threads based on priority. It passes messages between threads and runs in a supervising process.
*   **Worker Process:** Agents run here to perform intensive operations like model calls, tool calls, and streaming.
*   **Priority:** When threads compete for a worker, it is decided in this order:
    1.  Chat replies
    2.  Background research tracks
    3.  Scheduled routines

## 🧵 Thread Types and Management
Agents function within threads, which encapsulate an agent along with its persistent state. The system defines two primary thread structures:

| Thread Type | Behavior |
| :--- | :--- |
| **Chat Thread** | Stays alive for the entire conversation and wakes up on every new message. |
| **Task Thread** | Runs once to complete a specific objective and then ends. |

*   **Hierarchy:** A parent thread can start a child thread with its own objective, inheriting the conversation, tools, and shared workspace.
*   **Task Groups:** Used when work is split across several tasks. Tools stay hidden until the agent loads a skill for parallel work.

## 🎯 Deep Research Capabilities
Deep Research functionality splits a question into parallel search tracks. It returns cited reports as documents, slide decks, or spreadsheets.

*   **Performance:** Evaluated on the DRACO benchmark against four other agents, the current version scored the highest at 82.2.
*   **Adoption:** Built initially as a standalone system, it was rebuilt as a skill within the agentic OS and loaded on demand.

## ⚙️ User Interaction and Availability
*   **Approval:** When a tool requires user approval—such as sending an email—the thread halts, and the user receives an approval card.
*   **Background Work:** Users can move active replies to the background, where they continue as tasks.
*   **Runtime:** A single runtime serves every application interface, including desktop, web, mobile, browser extensions, Office add-ins, and Teams.
*   **Surfaces:** Applications (surfaces) do not run agents locally; they receive a configuration of available tools, capabilities, and skills.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/04/ml-22494-fig1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/04/ml-22494-fig2.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/04/ml-22494-fig3.png)

#A #W #S # #Q #u #i #c #k #, # #A #g #e #n #t #i #c # #A #I #, # #O #p #e #n # #S #o #u #r #c #e #, # #D #e #e #p # #R #e #s #e #a #r #c #h #, # #T #h #r #e #a #d # #M #a #n #a #g #e #m #e #n #t

---

*Source: [Agentic OS: How AWS Quick runs and coordinates agents | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/agentic-os-how-aws-quick-runs-and-coordinates-agents/)*
