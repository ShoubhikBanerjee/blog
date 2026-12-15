---
title: "SunnyData Deploys Databricks Genie Across 30+ Customers with Measurable Results"
slug: "sunnydata-deploys-databricks-genie-across-30-customers-with-measurable-results"
description: "Databricks' AI coworker Genie has been implemented at scale across more than 30 customers by the SunnyData team, which shares four real-world examples of how Genie works across different sectors."
date: 2026-12-15T22:12:05+05:30
tags: [Databricks, Genie, AIagents, UnityCatalog, DataGovernance]
categories: ["AI", "AI Agents", "Data Engineering", "Data Governance", "Business Intelligence"]
image: "https://www.databricks.com/sites/default/files/2026-12/OG-SunnyData.png"
author: "Shoubhik Banerjee"
draft: false
---

# SunnyData Deploys Databricks Genie Across 30+ Customers with Measurable Results

Databricks' AI coworker Genie has been implemented at scale across more than 30 customers by the SunnyData team, which shares four real-world examples of how Genie works across different sectors.

## 🔍 Overview

- Genie is Databricks' AI coworker that lets business users ask questions in plain language and get answers from across their data estate.
- SunnyData has implemented Genie at scale across 30+ customers and shares four real-world examples spanning different sectors.

## 🧩 How it works

Before Genie One was available, SunnyData built a Databricks app with two modes:

- **Search** looks across schema names, table names, table descriptions, column names, and column comments.
- **Ask** takes a plain-language question and uses a supervisor agent to route it to the right Genie Agent, or several Genie Agents, so every answer still comes from Genie.

All searches and answers run under the user's permissions. Analysts can search by business terms, browse by domain, and check lineage to see where a dataset comes from, all within the app, which surfaces Unity Catalog metadata.

## 🏦 Real-world examples

### Bank: automating check processing

The bank cleared around 650,000 checks a month, each accompanied by a deposit slip. The process had not changed in 30 years, and a recent acquisition had meant the manual review team could not realistically grow to keep up.

- Images arrive via an API; Databricks `ai_parse_document` function reads the key fields; a purpose-built computer vision model on Databricks Model Serving checks the signature against the bank's stored signatures; and a rules engine accepts or rejects.
- Unity Catalog tracks every image from raw file to decision.
- A check is escalated to an analyst when it cannot be read cleanly (a missing amount, for example), when it needs human judgment (unclear corrections, or a value above a limit the bank sets), or when its signatures cannot be matched to those on file.
- The operations team uses Genie to ask, in plain language, about volumes, exceptions, and accuracy (how often the check amount the system reads matches what a human reviewer reads).
- Genie Agents were built to support portfolio analytics, finance, and trading.
- The project took 16 weeks with a core team of three.
- The approved business case shows analysis costs falling 93% (from over $1M per year to $60k per year for the platform) with a 4.8× return in year one.

### Multi-client retail data with strict separation

- Tables were in Hive Metastore and had to be migrated to Unity Catalog before Genie could be used; competing clients' data had to stay strictly separate.
- SunnyData migrated about 400 tables into Unity Catalog, which uses row filters and column masks so each client sees only their own data.
- The same row filters and column masks apply to every Genie answer, so a client can never see a competitor's numbers.
- Genie now lets business users query large retail datasets in plain language, and a Genie Agent configured with each client's jargon and acronyms suggests analysis the user may not have thought of.
- Data workflows that used to take 2 hours now take only 10 minutes; 20 data workflows were consolidated to 5; validation time during the migration dropped by 65%.

### Retail pipeline rebuild

- Its account table was rebuilt from scratch only four times a day, and sales orders refreshed every 10 minutes.
- In a five-week head-to-head pilot on real data, SunnyData rebuilt two pipelines on Databricks.
- Analysts can now read the results in BigQuery and also ask questions via three Genie Agents:

| Genie Agent | Covers |
|---|---|
| Sales orders | Sales order data |
| Accounts | Account data |
| Daily sales & demand | Daily sales and demand metrics |

- Daily cost for account data came in 39% lower.
- Sales data was ready in 30 to 90 seconds instead of 10 minutes.
- 99.999% of the 63 million accounts matched.
- Both pipelines are live in production.

## 💡 Why it matters

Across all of the company's data, SunnyData projects about $913,000 in savings over three years.

#Databricks #Genie #AIagents #UnityCatalog #DataGovernance

---

*Source: [Ask don’t wait: four ways organizations are putting Databricks Genie to work](https://www.databricks.com/blog/ask-dont-wait-four-ways-organizations-are-putting-databricks-genie-work)*
