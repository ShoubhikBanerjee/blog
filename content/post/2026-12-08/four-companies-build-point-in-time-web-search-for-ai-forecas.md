---
title: "Four Companies Build Point-in-Time Web Search for AI Forecasting"
slug: "four-companies-build-point-in-time-web-search-for-ai-forecasting"
description: "This article examines the 'web time travel' offerings of four companies—Parallel, Perplexity, Exa, and Epochal—and how their tools are being utilized in post-training to improve a model’s ability to..."
date: 2026-12-08T22:07:57+05:30
tags: [AI, Forecasting, PostTraining, WebSearch, RL]
categories: ["AI", "Machine Learning", "AI Agents", "Search", "Post-Training"]
image: "https://latent.space/og/card/post/time-travel/4a38e63ed6f32a4c163c1937a59ddc6b0f40bee27bb98de807842690fe47fea4.png"
author: "Shoubhik Banerjee"
draft: false
---

# Four Companies Build Point-in-Time Web Search for AI Forecasting

This article examines the "web time travel" offerings of four companies—Parallel, Perplexity, Exa, and Epochal—and how their tools are being utilized in post-training to improve a model’s ability to forecast future events.

## 🔍 Overview
The basic concept implemented by these four companies allows agents to answer time-bound questions by searching archived web pages under a specific date cutoff. A separate grader scores the answer against what actually happened, and those scores are used during post-training to enhance forecasting capabilities.

## 🧩 How it works
For forecasting, the process involves using point-in-time data to test models with the benefit of hindsight. Instead of directly calling third-party APIs during post-training, some systems store and serve data from their own databases. This approach turns the web into a verifiable RL environment.

## ⚙️ Key details
- **Parallel**: A $2 billion company focused on building a search index for AI. It announced "Parallel for Model Labs," which includes its core index and a new API product called Lookback. Lookback is a "point-in-time web search" that returns Search and Extract results from a past date and time. It is priced at $1 per 1,000 requests.
- **Perplexity**: A company worth over $20 billion. It recently launched Time Machine on its Search and Context APIs, allowing developers to show the web as it was on a chosen date. It is priced at $5 per 1,000 requests.
- **Exa**: An a16z-backed company worth $2.2 billion. It launched Snapshot in September, which lets users search the web as it was on any date. Exa returns archived page versions but still uses current search signals to find them. Standard search pricing starts at $4 per 1,000 requests.
- **Epochal**: A new company that announced Time Portal, a time-gated sandbox where an agent can search and browse the internet exactly as it existed on a past date. It claims to have indexed over a trillion pages including content across 30 years of history. Bloomberg reports that its CEO, Guodong Zhang, is personally investing $100 million in the company.
- **Mantic**: A London startup that has raised $29 million. It collaborated with Thinking Machines on training a scalable forecasting agent. It described post-training Inkling 2 Small, a Mixture-of-Experts model with 594B total parameters (17B active), using point-in-time data from third-party data APIs such as Wikipedia and unnamed financial sources.

## 🚀 Availability
Parallel’s Lookback and Perplexity’s Time Machine are available via their respective API products. Exa’s Snapshot was launched in September. Epochal’s Time Portal was announced the day before Perplexity’s Time Machine. Parallel launched its Decisions API towards the end of October, described as a "grounded decisions model" combining decision models with web search. Perplexity added web grounding to its Decisions API in November, and Exa Decisions launched recently.

## 💡 Why it matters
Neo labs are among the target customers for these tools, which companies believe will drive demand for forecasting as a market. Point-in-time web search tools complement other data sources for training scalable forecasting agents.

![figure](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/d0e5076b-740d-4d62-9cf1-a799bbf5c00a/time-travel-feature3.png?t=1796655466)

![figure](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/2ee9dfdf-f1c0-462d-b5df-19f6967d2b40/image.png?t=1796655523)

#AI #Forecasting #Post-Training #WebSearch #RL

---

*Source: [How Web Time Travel Helps Post-Train Models in Forecasting — Latent Space](https://latent.space/p/time-travel/)*
