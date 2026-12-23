---
title: "AWS Quick Introduces Agentic BI Migration for Tableau and Power BI"
slug: "aws-quick-introduces-agentic-bi-migration-for-tableau-and-power-bi"
description: "AWS has launched a new agentic BI migration feature in AWS Quick that allows teams to convert existing Tableau and Power BI dashboards into AWS Quick Sight analyses through natural language..."
date: 2026-12-23T22:07:08+05:30
tags: [AWSQuick, BIMigration, AgenticAI, DataViz, Tableau, PowerBI]
categories: ["AI", "Artificial Intelligence", "Business Intelligence", "Data Management", "Cloud Computing"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/21/ML-22668-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Quick Introduces Agentic BI Migration for Tableau and Power BI

AWS has launched a new agentic BI migration feature in AWS Quick that allows teams to convert existing Tableau and Power BI dashboards into AWS Quick Sight analyses through natural language conversations.

## 🧩 How it works

The BI migration skill in AWS Quick transforms the manual rebuild of dashboards into a single conversation. Users upload a Tableau or Power BI file, approve a migration plan, and receive a working analysis along with a report detailing what was migrated and what remains to be finished. 

*   The migration process rebuilds sheets, charts, layout, colors, fonts, calculated fields, filters, and parameters.
*   It supports Tableau level of detail (LOD) expressions, table calculations, and Power BI Data Analysis Expressions (DAX) measures.
*   Quick reads the source file design and checks the user's existing Quick datasets against the fields used in the source.
*   After user approval, Quick builds the analysis, verifies its work against the plan, and corrects items that do not match.
*   The resulting migration report lists each item as migrated, approximated, or not migrated, including a plain-language reason for each status.

## ⚙️ Key details

The migration skill operates on dashboard design only. It does not load data from Tableau extracts or the Power BI data model; instead, the resulting analysis relies on Quick datasets created by the user. These datasets can be prepared from files or connected sources.

| Component | Description |
| :--- | :--- |
| **Migration Scope** | Rebuilds sheets, charts, layout, colors, fonts, calculated fields, filters, and parameters |
| **Expression Support** | Tableau LOD expressions, table calculations, and Power BI DAX measures |
| **Data Handling** | Reads dashboard design only; uses pre-existing Quick datasets rather than source data models |
| **Output** | Working AWS Quick Sight analysis and a migration report (migrated, approximated, or not migrated) |

## 🚀 Availability

*   Access requires an AWS Quick account where agentic features are available.
*   Users can initiate migrations via Quick chat on the web or in Quick Desktop.
*   The feature converts one dashboard per migration.

## 💡 Why it matters

Centralizing dashboards in AWS Quick removes the need for users to see underlying data pipelines. Instead, they interact directly with their dashboards, ask questions in natural language, investigate reasons behind specific numbers, and take action within a single unified intelligence service.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/21/ML-22668-1-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/21/ML-22668-2-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/21/ML-22668-3-1.png)

#AWSQuick #BIMigration #AgenticAI #DataViz #Tableau #PowerBI

---

*Source: [Centralize your dashboards in AWS Quick with agentic BI migration | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/)*
