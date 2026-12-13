---
title: "Placer.ai migrates 13 workloads to Lakehouse//RT in five weeks"
slug: "placer-ai-migrates-13-workloads-to-lakehouse-rt-in-five-weeks"
description: "Placer.ai has migrated its online analytics workloads to Databricks' Lakehouse//RT, replacing a fragmented infrastructure of embedded Spark clusters, cloud data warehouses, managed key-value stores,..."
date: 2026-12-13T22:07:43+05:30
tags: [Databricks, Placerai, DataEngineering, RealTimeAnalytics, AI]
categories: ["AI", "Data Engineering", "Artificial Intelligence", "Cloud Computing", "Location Intelligence"]
image: "https://www.databricks.com/sites/default/files/2026-12/og_B_red_squares.png"
author: "Shoubhik Banerjee"
draft: false
---

# Placer.ai migrates 13 workloads to Lakehouse//RT in five weeks

Placer.ai has migrated its online analytics workloads to Databricks' Lakehouse//RT, replacing a fragmented infrastructure of embedded Spark clusters, cloud data warehouses, managed key-value stores, and tools like ClickHouse and DuckDB. By moving to Lakehouse//RT, the company now serves real-time data directly from governed Unity Catalog tables, consolidating multiple systems into a single serving platform.

## 🔍 Overview
Placer.ai helps retailers, commercial real estate firms, and local governments understand how people move through the physical world. Its data and engineering teams have operated a lakehouse on Databricks on Google Cloud since late 2024. Previously, the company maintained multiple systems next to its lakehouse, with each having its own data copy, pipelines, and security model. The goal was to establish one interface, integrated with Unity Catalog, to serve all data.

## ⚙️ Key Details
The migration to Lakehouse//RT, powered by Databricks’ Reyden engine, resulted in the following changes:

*   Replaced most Spark jobs with single SQL statements.
*   Removed precomputed copies from the serving path.
*   Migrated three workloads onto one serving platform: Placer’s natural-language data agent, embedded customer dashboards, and online analytics from the data platform team.
*   Replaced the prior cloud data warehouse, classic SQL warehouses, and DuckDB for online analytics.
*   Removed the managed key-value store from the data agent's main serving path.

| Metric | Result |
| :--- | :--- |
| Time to production | 10 days from first test to production; 13 workloads moved in 5 weeks |
| Request latency (p50) | About 5–6× faster (e.g., foot-traffic metrics went from 18.3 s to 3.2 s) |
| Serving cost | About 8% lower weekly serving cost despite growing load |
| Concurrency in stress test | 500 concurrent queries at p50 < 500 ms; up to 1,500 concurrent at p50 1.5 s / p90 6 s |

## 💡 Why It Matters
For Placer.ai's data agent team, Lakehouse//RT was the first Databricks engine to outperform their OSS Spark cluster on both latency and cost. Most analytical reads now function as single SQL statements. This consolidation supports Placer Intelligence (Pi), the company's AI for the real world, which is built on the Placer Graph—a model covering foot traffic, trade areas, audience demographics, cross-shopping, and spend. Pi allows customers to ask about any store, site, or market in their own words, receiving clear answers with steps and sources shown. Additionally, the Pi MCP server enables users to ask Pi questions from AI assistants like Claude and ChatGPT that support the Model Context Protocol, returning answers with links to full analyses. Placer operates at scale, drawing answers from billions of observed visits, transactions, and trips across tens of millions of US properties and points of interest.

![figure](https://www.databricks.com/sites/default/files/inline-images/image2_132.png)

![figure](https://www.databricks.com/sites/default/files/inline-images/image1_148.png)

#Databricks #Placer.ai #DataEngineering #RealTimeAnalytics #AI

---

*Source: [Placer.ai goes real-time with Databricks](https://www.databricks.com/blog/placerai-goes-real-time-databricks)*
