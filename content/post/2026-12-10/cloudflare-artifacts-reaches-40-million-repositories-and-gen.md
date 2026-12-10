---
title: "Cloudflare Artifacts Reaches 40 Million Repositories and General Availability"
slug: "cloudflare-artifacts-reaches-40-million-repositories-and-general-availability"
description: "Cloudflare has announced that Artifacts is now Generally Available (GA) to all Cloudflare customers, including those on the free tier. Over the last 90 days, the service has grown roughly 5x,..."
date: 2026-12-10T22:09:02+05:30
tags: [Cloudflare, Artifacts, DurableObjects, AIInfrastructure, Git]
categories: ["AI", "Cloud Computing", "Developer Tools", "Infrastructure", "Data Storage"]
image: "https://blog.cloudflare.com/_emdash/api/media/file/01M9G45WW6AWW56079SED65BX9.01M9G45XFPASRBAWM1V9Q9PE3X.png"
author: "Shoubhik Banerjee"
draft: false
---

# Cloudflare Artifacts Reaches 40 Million Repositories and General Availability

Cloudflare has announced that Artifacts is now Generally Available (GA) to all Cloudflare customers, including those on the free tier. Over the last 90 days, the service has grown roughly 5x, surpassing 40 million repositories with more than 500,000 created daily and serving about 1.5 billion operations per month.

## 🧩 How it works
Instead of working inside one giant codebase, platforms and agents spin up repositories on demand for every project, agent session, and task. To support this scale, Cloudflare built Artifacts on Durable Objects, ensuring every repository is backed by its own Durable Object. 

- Durable Objects are lightweight, single-threaded servers with their own private embedded SQLite database.
- They are addressable by name from anywhere on Cloudflare's global network.
- They cost nothing when inactive and run close to users rather than sitting in a single data center.
- Each repository has isolated compute and an embedded SQLite database, preventing a heavy push to one repo from slowing down others.
- Writes are handled one at a time on a single thread, ensuring every push finishes in order before the next starts.
- If two agents update the same branch simultaneously, one succeeds and the other is cleanly rejected, eliminating the need for a separate lock service.

## ⚙️ Key details
The shift to millions of smaller, shorter-lived repositories required optimization for near-instant creation, strict isolation, and zero idle overhead. Most of these repos have a median size of about 120 KB. 

| Feature | Detail |
| :--- | :--- |
| Repository Creation | Peaked at up to 750,000 new repositories in a single day |
| Forking | Platforms fork repositories more than 60,000 times a day |
| Direct API Reads | Grew over 200x since early September to more than 30 million operations a day at 42 ms p50 |
| Security | Hundreds of millions of repo-scoped tokens minted monthly |

Direct API and Workers binding reads (readFile, readTree, readCommit) are now used by more accounts than git pull. These operations query structured SQL tables for commits, directory trees, and history directly, returning results in around 42 ms at p50 without unpacking raw Git blobs. Every sandbox requires a short-lived token locked to one repository, which is now the second busiest operation behind reads.

## 🚀 Availability
Artifacts is GA to all Cloudflare customers, including the free tier. Users can pin a namespace to the EU or U.S., ensuring every repository created in that namespace lives and processes data within that specific jurisdiction.

## 💡 Why it matters
Spinning up dedicated containers or keeping warm replicas on shared fileservers is too slow and expensive for tens of millions of repos. By using Durable Objects and embedded SQLite for storage, Cloudflare enables fast local reads backed by an in-memory cache and durable writes. Standard Git clients can still clone and push against raw objects like any normal Git remote, while programmatic access remains fast without the need to spin up a sandbox for every task.

#Cloudflare #Artifacts #DurableObjects #AIInfrastructure #Git

---

*Source: [What we learned from scaling Git to 40 million repos in 3 months](https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/)*
