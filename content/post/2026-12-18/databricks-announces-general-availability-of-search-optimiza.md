---
title: "Databricks Announces General Availability of Search Optimization for Unity Catalog"
slug: "databricks-announces-general-availability-of-search-optimization-for-unity-catalog"
description: "Databricks has announced the general availability of Search Optimization, a feature that speeds up searches for specific words and substrings in text columns of Unity Catalog managed tables."
date: 2026-12-18T18:32:31+05:30
tags: [Databricks, DataEngineering, SQL, UnityCatalog, Performance]
categories: ["AI", "Data Management", "Big Data", "Database Engineering", "Cloud Computing"]
image: "https://www.databricks.com/sites/default/files/2026-12/blog-og-search-optimization_0.png"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks Announces General Availability of Search Optimization for Unity Catalog

Databricks has announced the general availability of Search Optimization, a feature that speeds up searches for specific words and substrings in text columns of Unity Catalog managed tables.

## 🔍 Overview
Search Optimization allows users to search for an error code, a trace ID, or a phrase across billions of log lines while Databricks reads only the data that might contain a match. Partitioning and clustering help narrow queries by time or other columns but cannot determine where a word or phrase appears inside free-form text. This feature enables faster searches across the table without requiring users to maintain extra pipelines or lookup tables.

## 🧩 How it works
When a user turns on Search Optimization for a text column, Predictive Optimization builds the supporting data structures in the background. The system picks which supporting data structures to build, such as search indexes, and can decide that none are needed. It can also change that choice later without any change to the user's queries. The statement that enables Search Optimization returns right away, and queries continue to return the correct results all the time.

With Search Optimization, queries return the same results while reading significantly less data. For example, on 1 TB+ datasets, queries can run over 20x faster or up to 95% lower latency. The speedup depends on how selective the pattern is; the fewer rows that match, the more data a query can skip.

## ⚙️ Key details
Search Optimization works on STRING columns with UTF8_BINARY collation and on searchable fields inside VARIANT, STRUCT, ARRAY, and MAP columns. The feature supports two modes for filtering:

| Mode | Requirements | Description |
| :--- | :--- | :--- |
| `search_substring` | Patterns need at least 5 characters | Default option. Supports `contains`, `startswith`, `endswith`, `LIKE`, and `ILIKE`. |
| `search_word` | Words need at least 3 characters | Allows a column to use both modes simultaneously. |

To enable the feature, users execute SQL statements such as:
- `ALTER TABLE logs ALTER COLUMN message ENABLE SEARCH OPTIMIZATION;`
- `ALTER TABLE logs ALTER COLUMN message ENABLE SEARCH OPTIMIZATION SUBSTRING;`
- `ALTER TABLE logs ALTER COLUMN message ENABLE SEARCH OPTIMIZATION WORD;`

Search Optimization does not require users to learn a new query language. Filters that dashboards, alerts, and notebooks already use get faster once SUBSTRING Search Optimization is turned on on the column. Examples include:
- `SELECT * FROM logs WHERE contains(message, 'connection refused');`
- `SELECT * FROM logs WHERE startswith(message, 'connection refused');`
- `SELECT * FROM logs WHERE message LIKE '%timeout after%ms%;'`

## 💡 Why it matters
By reducing the amount of data read, Search Optimization provides faster query returns for existing workflows without structural changes to how queries are written.

![figure](https://www.databricks.com/sites/default/files/inline-images/03-how-search-optimization-works_0.gif)

![figure](https://www.databricks.com/sites/default/files/inline-images/04-query-latency-20x_0.png)

![figure](https://www.databricks.com/sites/default/files/inline-images/05-fresh-data-complete-results_0.gif)

#Databricks #DataEngineering #SQL #UnityCatalog #Performance

---

*Source: [Accelerating Full-Text Search in the Lakehouse with Search Optimization](https://www.databricks.com/blog/accelerating-full-text-search-lakehouse-search-optimization)*
