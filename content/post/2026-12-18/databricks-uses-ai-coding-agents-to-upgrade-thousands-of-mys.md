---
title: "Databricks Uses AI Coding Agents to Upgrade Thousands of MySQL Databases to 8.4"
slug: "databricks-uses-ai-coding-agents-to-upgrade-thousands-of-mysql-databases-to-8-4"
description: "Databricks upgraded its fleet of MySQL instances from 8.0 to 8.4 across 70+ regions using AI‑powered coding agents."
date: 2026-12-18T06:20:06+05:30
tags: [MySQL, AIAgents, Databricks, MultiCloud]
categories: ["AI", "Database Engineering", "Artificial Intelligence", "Cloud Computing"]
image: "https://www.databricks.com/sites/default/files/blog_images/how-we-upgraded-thousands-of-mysql-databases-blog-img-og.png"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks Uses AI Coding Agents to Upgrade Thousands of MySQL Databases to 8.4

Databricks upgraded its fleet of MySQL instances from 8.0 to 8.4 across 70+ regions using AI‑powered coding agents.

## 🔍 Overview
- Thousands of database instances support business‑critical OLTP services.
- Majority run MySQL.
- MySQL 8.0 entered Oracle Sustaining Support in April 2026; 8.4 is the next long‑term support target.

## 🧩 How AI Coding Agents Were Used
- Agents scanned the upgrade checklist (deprecated SQL, authentication changes, schema restrictions, tooling gaps).
- They searched the codebase, traced affected call sites, and prepared fixes.
- Fixes were run in MySQL test containers against existing service tests.
- Owning teams performed final review and domain‑specific validation.
- This reduced a multi‑quarter, multi‑team effort to a few weeks.

## ⚙️ Upgrade Process and Control Plane
- Each upgrade runs as an independent, durable workflow on a Temporal‑based control plane.
- Workflow history acts as a state machine, providing checkpoints and automatic resume after interruptions.
- Provider‑specific steps and health gates are encapsulated in the control plane.
- A provider‑agnostic monitoring layer normalizes signals, giving a unified view of engine versions, workflow progress, and database health.

## 🌐 Multi‑Cloud Challenges
- Operations span AWS, Azure, and GCP; each cloud exposes different upgrade primitives and health metrics.
- Individual cloud operations can take hours or fail midway, requiring durable checkpointing.
- Differences in account handling:
| Provider | Account behavior after upgrade |
|---|---|
| GCP | Existing plugin accounts continue; new accounts are rejected |
| Azure | Legacy support retained; new accounts default to `caching_sha2_password` |
| AWS | Legacy support retained; new accounts default to `caching_sha2_password` |

## 📊 Compatibility Checklist & Testing
- Checklist items: deprecated SQL, authentication changes, schema restrictions, tooling gaps.
- MySQL Shell Upgrade Checker ran before each upgrade to find server‑side incompatibilities.
- CI and integration suites executed against both MySQL 8.0 and 8.4 throughout migration.
- Notable MySQL 8.4 changes addressed:
  - Removal of `QUALIFY` and `TABLESAMPLE`.
  - `AUTO_INCREMENT` no longer supported for `FLOAT` and `DOUBLE`.
  - New `restrict_fk_on_non_standard_key` rejects foreign keys referencing non‑unique or partial keys.
  - `innodb_change_buffering` default changed from `all` to `none`; retained by explicit setting.
  - Removal of `SHOW BINARY LOG STATUS` and `CHANGE REPLICATION SOURCE TO`.
- Replication tuned to minimize Blue/Green downtime and a failback path was validated.

## 🚀 Outcome
- Coding agents helped two engineers resolve upgrade issues in weeks, a task that previously required multiple teams over several quarters.
- The fleet‑wide upgrade proceeded safely across 70+ regions, with MySQL 8.0 and 8.4 running side‑by‑side during the transition.
- Engineers focused on compatibility, replication, and recovery rather than low‑level orchestration.

![figure](https://www.databricks.com/sites/default/files/blog_images/how-we-upgraded-thousands-of-mysql-databases-blog-img-1.png)

![figure](https://www.databricks.com/sites/default/files/blog_images/how-we-upgraded-thousands-of-mysql-databases-blog-img-2.png)

#MySQL #AIAgents #Databricks #MultiCloud

---

*Source: [How we upgraded thousands of databases to MySQL 8.4 at Databricks](https://www.databricks.com/blog/how-we-upgraded-thousands-databases-mysql-84-databricks)*
