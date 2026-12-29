---
title: "Databricks Lakebase and Lakehouse//RT Updates for Real-Time Analytics"
slug: "databricks-lakebase-and-lakehouse-rt-updates-for-real-time-analytics"
description: "Databricks Lakebase is introduced as a fully managed, serverless PostgreSQL database built on disaggregated storage that lives in the data lake, replacing the traditional monolithic Postgres..."
date: 2026-12-29T22:07:55+05:30
tags: [Databricks, Lakebase, PostgreSQL, Analytics, DataLake]
categories: ["AI", "Data Management", "Database Systems", "Cloud Computing"]
image: "https://www.databricks.com/sites/default/files/2026-12/image2_0.png"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks Lakebase and Lakehouse//RT Updates for Real-Time Analytics

Databricks Lakebase is introduced as a fully managed, serverless PostgreSQL database built on disaggregated storage that lives in the data lake, replacing the traditional monolithic Postgres architecture. Additionally, firms are adopting Lakehouse//RT to run trading dashboards directly on data kept in Databricks, providing real-time results and historical research on a single copy of data.

## 🧩 How it works
- Lakebase separates compute from multi-AZ, lake-backed storage, enabling sub-second database provisioning, instant zero-copy branching, and compute that autoscales with workload demand.
- Built on the Neon architecture now part of Databricks, Lakebase handles Write-Ahead Log (WAL) ingestion, replay, and page materialization through disaggregated storage consisting of two distributed services backed by cloud object storage.
- Safekeepers act as a WAL distribution service, streaming WAL to Pageservers and directly to attached read nodes.
- Lakehouse//RT runs directly on data kept in Databricks, avoiding data movement and synchronization for real-time serving layers.

## ⚙️ Key details
- A single transaction commit in Lakebase follows a five-step durability path where the WAL is staged and streamed in parallel to three Safekeepers across three availability zones using a quorum protocol.
- Every committed write in Lakebase is multi-AZ durable by default, crossing availability zones.
- Lakebase read replicas are asynchronous, maintaining a consistent point-in-time snapshot while trailing the primary by a small lag.
- Lakehouse//RT queries generate when a user clicks, calculating results typically in under a second for dashboards.

| Component | Function |
| :--- | :--- |
| Safekeepers | Act as a WAL distribution service to stream WAL to Pageservers and attached read nodes |
| Lakehouse//RT | Calculates trading dashboard results on demand directly on data in Databricks |

## 💡 Why it matters
- Lakebase provisions a new cloud Postgres instance in under a second, supports instant branching and snapshots, and reduces total cost of ownership.
- Traders and quants using Lakehouse//RT are no longer limited to fixed time periods, can add custom metrics without waiting on engineering, and can view dashboards covering 100x more data in the same amount of time.

![figure](https://www.databricks.com/sites/default/files/inline-images/Screenshot-2026-12-28-at-3.29.48-PM.png)

![figure](https://www.databricks.com/sites/default/files/inline-images/Screenshot-2026-12-28-at-3.31.05-PM.png)

#Databricks #Lakebase #PostgreSQL #Analytics #DataLake

---

*Source: [How a global trading firm runs real-time dashboards on 100x more data](https://www.databricks.com/blog/how-global-trading-firm-runs-real-time-dashboards-100x-more-data)*
*Source: [Deconstructing Lakebase](https://www.databricks.com/blog/deconstructing-lakebase)*
