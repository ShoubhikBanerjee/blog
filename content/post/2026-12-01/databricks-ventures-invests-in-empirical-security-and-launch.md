---
title: "Databricks Ventures Invests in Empirical Security and Launches Marketplace Integrations"
slug: "databricks-ventures-invests-in-empirical-security-and-launches-marketplace-integrations"
description: "Databricks Ventures has joined the Series A round led by Brightmind Partners in Empirical Security, alongside the launch of two new Empirical integrations on Databricks Marketplace."
date: 2026-12-01T12:07:23+05:30
tags: [Databricks, Cybersecurity, AIAgents, VulnerabilityManagement]
categories: ["AI", "Security", "Artificial Intelligence", "Cloud Computing"]
image: "https://www.databricks.com/sites/default/files/blog_images/databricks-ventures-invests-in-empirical-security-to-blog-img-og.png"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks Ventures Invests in Empirical Security and Launches Marketplace Integrations

Databricks Ventures has joined the Series A round led by Brightmind Partners in Empirical Security, alongside the launch of two new Empirical integrations on Databricks Marketplace.

## 🔍 Overview

Many security teams prioritize vulnerabilities by Common Vulnerability Scoring System (CVSS) severity. However, CVSS only describes how bad a vulnerability would be if exploited, saying nothing about whether anyone is actually exploiting it. The Exploit Prediction Scoring System (EPSS) addresses this by estimating the probability that a given CVE will be exploited in the wild in the next 30 days. EPSS is a free, data-driven model maintained by Empirical Security and served from the Forum of Incident Response and Security Teams (FIRST). Empirical Security's founders previously pioneered risk-based vulnerability management through Kenna Security and co-created EPSS.

## ⚙️ Key details

- On November 16, 2026, EPSS scored 406,741 published Common Vulnerabilities and Exposures (CVE) entries.
- Each CVE receives a score between 0 and 1, plus a percentile showing its rank against every other scored CVE.
- The current model, EPSS v5, began publishing on June 15, 2026, and is built into products by over 100 security vendors.
- FIRST publishes EPSS once a day, while Empirical updates its Marketplace listing hourly.
- The shared table (`empiricalsecurity.epss`) contains one row per CVE with the current `epss` score, its `percentile`, and the `epss_version`.

| Integration / Offering | What it does |
| :--- | :--- |
| Empirical Security EPSS Model | A free listing delivering EPSS scores through Delta Sharing into a Unity Catalog table |
| Empirical MCP | A Model Context Protocol (MCP) server giving AI agents access to the Empirical platform and its Foundation and Radiant models |

## 🚀 Availability

- Two Empirical integrations are now live on Databricks Marketplace with no files to download, schedule, or pipelines to maintain.
- Installing Empirical MCP in Databricks creates a Unity Catalog connection and a governed MCP service in the chosen catalog and schema.
- Lakewatch is the Databricks security lakehouse built directly on the Databricks Data + AI Platform, which can add Empirical scores to alert context without copying data or building new pipelines.

## 💡 Why it matters

- Foundation is a commercial model outperforming EPSS and CVSS against real-world exploitation, including real-time telemetry of hourly worldwide exploitation.
- In benchmark tests with a fixed budget of 7,500 fixes, Foundation V2 remediated 93% of vulnerabilities exploited in the subsequent 30 days, compared to 59% for EPSS and 5% for CVSS.
- Radiant predicts exposures that will be exploited in your network using a model trained and validated on your own data.
- AI agents can use Empirical MCP to search and filter exposures, look up remediations, generate large exposure datasets, and query custom models or loaded asset and finding data.
- Lakewatch stores security data at scale in open formats in your own cloud storage under Unity Catalog governance, avoiding legacy SIEM ingestion volume charges.

![figure](https://www.databricks.com/sites/default/files/blog_images/databricks-ventures-invests-in-empirical-security-to-blog-img-1.png)

![figure](https://www.databricks.com/sites/default/files/2023-08/databricks-default.png?v=1712162038)

#Databricks #Cybersecurity #AIAgents #VulnerabilityManagement

---

*Source: [Databricks Ventures invests in Empirical Security to bring exploitation prediction to the security lakehouse](https://www.databricks.com/blog/databricks-ventures-invests-empirical-security-bring-exploitation-prediction-security)*
