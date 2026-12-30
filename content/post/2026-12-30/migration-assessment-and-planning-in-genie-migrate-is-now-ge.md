---
title: "Migration assessment and planning in Genie Migrate is now generally available"
slug: "migration-assessment-and-planning-in-genie-migrate-is-now-generally-available"
description: "Migration assessment and planning in Genie Migrate is now generally available, bringing automated discovery, dependency mapping, and phased planning to legacy data warehouse migrations."
date: 2026-12-30T06:07:13+05:30
tags: [GenieMigrate, Databricks, Lakehouse, Migration, DataEngineering]
categories: ["AI", "Data Engineering", "Cloud Migration", "AI Agents"]
image: "https://www.databricks.com/sites/default/files/2026-12/image3_0.png"
author: "Shoubhik Banerjee"
draft: false
---

# Migration assessment and planning in Genie Migrate is now generally available

Migration assessment and planning in Genie Migrate is now generally available, bringing automated discovery, dependency mapping, and phased planning to legacy data warehouse migrations.

## 🔍 Overview

Genie Migrate for Lakehouse automatically catalogs legacy code in an analysis report and maps every dependency in a lineage graph. It packages these findings into an editable, phased migration plan that outlines every step of a move to the Databricks Lakehouse, and launches agents to migrate each workload in parallel with one click once the plan is set.

## ⚙️ Key details

- Supports assessment and planning across Microsoft SQL Server, Azure Synapse Analytics, Teradata, Oracle, Snowflake, Amazon Redshift, and Google BigQuery.
- Keeps legacy source code, analysis, plan, and conversion status together in one place within a migration project.
- Flags missing dependencies before you continue; for example, finding missing tables that can be resolved by adding a DDL script.
- Generates a complete inventory in the Report tab, analyzing statements, scripts, objects, and lines of code.
- Displays an interactive graph in the Lineage tab that shows which tables each file reads and writes, allowing you to zoom into any file, table, or view.
- Organizes files into dependency-ordered phases so you can deliver one business outcome on Databricks at a time.
- Executes units of work in parallel using agents, converting files into ANSI SQL with clean first-run rates and adding action items for stored procedures where an engineer should confirm a behavior choice.

## 💡 Why it matters

Moving in phases lets you deliver one business outcome on Databricks at a time instead of waiting to migrate the whole warehouse to realize value. Genie Migrate reads project lineage, organizes files into dependency-ordered phases, and pulls prerequisites into early phases while grouping remaining business areas accordingly.

![figure](https://www.databricks.com/sites/default/files/inline-images/image5_14.gif)

![figure](https://www.databricks.com/sites/default/files/inline-images/image2_133.png)

![figure](https://www.databricks.com/sites/default/files/inline-images/image1_39.gif)

#GenieMigrate #Databricks #Lakehouse #Migration #DataEngineering

---

*Source: [Confidently plan your migration to the Databricks Lakehouse with Genie Migrate Assessment, now generally available](https://www.databricks.com/blog/confidently-plan-your-migration-databricks-lakehouse-genie-migrate-assessment-now-generally)*
