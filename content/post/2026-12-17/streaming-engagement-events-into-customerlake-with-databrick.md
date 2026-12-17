---
title: "Streaming Engagement Events into CustomerLake with Databricks"
slug: "streaming-engagement-events-into-customerlake-with-databricks"
description: "CustomerLake, the Agentic CDP built into Databricks, turns customer behavior into audiences by streaming engagement events in about a minute and syncing fresh audiences back to trigger campaigns in..."
date: 2026-12-17T06:12:31+05:30
tags: [Databricks, CustomerLake, CDP, DataEngineering]
categories: ["AI", "Data Engineering", "Cloud Computing", "Marketing Technology"]
image: "https://www.databricks.com/sites/default/files/2026-12/2026-12-Blog-Just-in-Time-Audiences-with-Iterable-and-CustomerLake-OG-1200x628.png"
author: "Shoubhik Banerjee"
draft: false
---

# Streaming Engagement Events into CustomerLake with Databricks

CustomerLake, the Agentic CDP built into Databricks, turns customer behavior into audiences by streaming engagement events in about a minute and syncing fresh audiences back to trigger campaigns in about 3 1⁄2 minutes end to end.

## 🔍 Overview
In many teams, engagement data reaches the lakehouse in a nightly batch, leaving every audience a day behind. With CustomerLake, audiences move upstream into the lakehouse, built once on the full customer profile and governed in Unity Catalog. Downstream campaign platforms receive the audience and send the message.

## 🧩 How it works
You don't need Kafka or a streaming cluster. A small Databricks App polls your engagement platform's export API and writes batches straight into a Unity Catalog Delta table using Zerobus Ingest. CustomerLake reads that table directly.

Tested with Iterable as the engagement platform, across 3,779,680 load-test events in 23 runs, every event landed.

## ⚙️ Key details
- Fast ingestion keeps the target audience current.
- End to end, two timers matter: how fast events reach CustomerLake, and how often CustomerLake syncs audiences out. Both run in about a minute.
- The export API allows 4 requests per minute per project, shared across every client on that project, so the app spaces calls 15 seconds apart.
- In practice, end-to-end ingestion latency breaks down into three parts: about 10 to 15 seconds for an event to become exportable in the platform, up to 15s × polled_types waiting for that type's turn in the rotation, and under 5 seconds for Zerobus Ingest to write the batch and make it queryable in Delta.
- The starter app also includes a live monitor so your team can watch export calls and row counts as they happen.

| Step | Latency / Test Results |
| --- | --- |
| Event queryable in the lakehouse | 43–86s (4 runs) |
| Shopper added to the engagement platform's list | 94–193s (4 runs) |
| Reminder email sent | 202s, ~3½ min (1 run) |
| Email send event back in the lakehouse | 242s (1 run) |
| Shopper aged out of the list (after 30-min window) | 32–33 min (2 runs) |

## 💡 Why it matters
When clicks and purchases land in about a minute instead of overnight, your marketing can react to what customers are doing right now. In tests, a customer's click put them on the engagement platform's list in 1.5 to 3 minutes, and their reminder email went out in about 3½ minutes.

![figure](https://www.databricks.com/sites/default/files/inline-images/iterable-screenshot-tight.png?v=1797461278)

![figure](https://www.databricks.com/sites/default/files/inline-images/blog_loop-1.png?v=1797461278)

![figure](https://www.databricks.com/sites/default/files/inline-images/blog_pipeline-1.png?v=1797461278)

#Databricks #CustomerLake #CDP #DataEngineering

---

*Source: [Just-in-time audiences with Iterable and CustomerLake: Reach customers while their intent is fresh](https://www.databricks.com/blog/just-in-time-audiences-iterable-databricks-customerlake)*
