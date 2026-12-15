---
title: "Databricks Launches Auto-TTL for Managed Tables in Unity Catalog"
slug: "databricks-launches-auto-ttl-for-managed-tables-in-unity-catalog"
description: "Databricks has announced the general availability of Auto-TTL, a capability that automatically deletes rows from Unity Catalog managed tables a set number of days after the value in a date or..."
date: 2026-12-15T18:07:40+05:30
tags: [Databricks, DataGovernance, DataRetention, DeltaLake]
categories: ["AI", "Data Engineering", "Data Governance", "Cloud Infrastructure"]
image: "https://www.databricks.com/sites/default/files/blog_images/how-to-implement-data-retention-policies-with-blog-img-og.png"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks Launches Auto-TTL for Managed Tables in Unity Catalog

Databricks has announced the general availability of Auto-TTL, a capability that automatically deletes rows from Unity Catalog managed tables a set number of days after the value in a date or timestamp column.

## 🔍 Overview
Auto-TTL helps organizations automate data retention by handling both halves of the deletion process: removing rows from the table and removing their data from storage. Since its release in June 2026, hundreds of customers have used the capability to clean up petabytes of data.

## 🧩 How it works
Auto-TTL policies are managed and executed automatically in the background:
* **Two-Part Policy**: A policy consists of an expiration period in days and a time-to-live column, which must be of type `DATE`, `TIMESTAMP`, or `TIMESTAMP_NTZ`.
* **Background Optimization**: Predictive Optimization deletes expired rows and clears their files from storage in the background, requiring no cleanup pipeline to write or schedule. It runs `DELETE` and then `VACUUM`. On tables with deletion vectors, it also runs `PURGE` in between to rewrite files without the deleted rows.
* **Execution Timeline**: The `DELETE` and `VACUUM` operations can each lag by up to three days. Between these steps, the table's deleted-file retention duration (seven days by default) keeps deleted rows reachable through time travel. 
* **Physical Removal**: Data is physically removed up to six days plus the deleted-file retention duration after a row expires. With the default seven-day retention, this takes up to 13 days after expiration. To ensure rows are removed from storage within 30 days on a table with default seven-day retention, the policy should be set to 17 days.

## ⚙️ Key details
To deploy and monitor Auto-TTL, the system uses the following specifications:
* **Runtimes & Permissions**: Users need `MODIFY` permission on the table and Databricks Runtime 17.3 or above to set a policy. Earlier runtimes cannot set a policy, but they can still read and write to tables that have one.
* **Supported Tables**: The feature works on managed Delta Lake tables, managed Apache Iceberg tables, and streaming tables in Apache Spark Declarative Pipelines. 
* **Limitations**: Auto-TTL is not supported on materialized views or external tables. However, external tables can be converted using the command `ALTER TABLE ... SET MANAGED`.
* **Observability**: Every Auto-TTL operation, including failures and estimated Databricks Unit (DBU) consumption, is recorded in the Predictive Optimization system table.

## 💡 Why it matters
The feature provides a clear, reliable mechanism for automating data retention and maintaining compliance. According to Gaetan, CTO at Yottaa: "Auto-TTL was simple to set up and has already helped us clean up hundreds of terabytes of data. It has also strengthened our data governance by giving us a clear, reliable way to define and enforce record retention policies."

## 🚀 Next steps
Databricks is currently developing several future updates for this capability, including:
* Tag-based policies to set retention across many tables at once
* More expressive expiration rules
* Automated policy recommendations
* Archival and tiering for rarely read but required data
* Auto-TTL observability in Governance Hub

![figure](https://www.databricks.com/sites/default/files/blog_images/how-to-implement-data-retention-policies-with-blog-img-1.png)

#Databricks #DataGovernance #DataRetention #DeltaLake

---

*Source: [How to implement data retention policies with Auto-TTL](https://www.databricks.com/blog/how-implement-data-retention-policies-auto-ttl)*
