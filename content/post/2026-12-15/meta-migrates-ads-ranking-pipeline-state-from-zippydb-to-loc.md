---
title: "Meta Migrates Ads Ranking Pipeline State from ZippyDB to Local RocksDB"
slug: "meta-migrates-ads-ranking-pipeline-state-from-zippydb-to-local-rocksdb"
description: "Meta has extended the migration methodology it previously applied to its data ingestion system to a very different kind of infrastructure: the real-time streaming pipelines that power ads ranking...."
date: 2026-12-15T06:15:01+05:30
tags: [Meta, StreamingPipelines, RocksDB, DataInfrastructure, AdsRanking, Migration]
categories: ["AI", "Data Engineering", "Machine Learning Infrastructure", "Cloud Architecture", "Distributed Systems"]
image: "https://engineering.fb.com/wp-content/uploads/2026/12/From-Batch-to-Streaming-Meta.png"
author: "Shoubhik Banerjee"
draft: false
---

# Meta Migrates Ads Ranking Pipeline State from ZippyDB to Local RocksDB

Meta has extended the migration methodology it previously applied to its data ingestion system to a very different kind of infrastructure: the real-time streaming pipelines that power ads ranking. The core change moves pipeline state from a remote distributed key-value store to local on-disk storage, reducing network overhead at scale.

## 🧩 How It Works

Ads ranking is how Meta decides which ads to show each person. Machine learning models score candidate ads using signals about recent activity, such as which ads someone engaged with in the past hour or week. Those signals are computed continuously by streaming pipelines running on XStream, Meta's stream processing platform.

Many of these pipelines are stateful. To compute a signal like "how many times did this person interact with this kind of ad in the past week," a pipeline must remember what it has already seen. That memory used to live in ZippyDB, Meta's distributed key-value database. Every lookup or update required a network request. Because a general-purpose remote database serves many access patterns and reserves capacity per shard for peak load, this added up to a significant share of overhead at Meta's scale, especially for large pipelines.

Each pipeline now keeps its state on the local disk of the machine it runs on, using the open-source RocksDB storage engine, and periodically backs that state up to cloud storage. If a machine fails, the pipeline restores from the most recent backup. This fully leverages the high locality of stream-processing database access and reduces the amount of storage needed.

## ⚙️ Migration Methodology

The hard part was moving hundreds of live pipelines onto the new storage without any downtime. In both the old and new systems, the output should not change; only the machinery underneath does. The team carried over the migration lifecycle idea from the data ingestion migration, giving every job a clear lifecycle, defining objective success criteria, testing new jobs side by side with old ones, automating the process, and planning migrations in batches.

Every job went through three phases:

- **Shadow** – run the new pipeline alongside the old and compare outputs.
- **Reverse shadow** – validate the transition back or confirm parity from the other direction.
- **Cleanup** – remove the old pipeline once the new one is verified.

Several challenges made side-by-side comparison non-trivial:

- A streaming pipeline never stops, so there is no natural moment to compare results.
- Two live pipelines processing the same stream are usually a few seconds apart, so their latest results can differ slightly even when both are correct.
- New pipelines need time to warm up; a pipeline that counts the past week of activity is not useful until it has seen a week of data.
- Health checks are complex: a pipeline's status tells you whether it is running, not whether its output is complete and correct.
- XStream runs several kinds of pipelines that compute and deliver results differently, so the migration had to handle each type.

## 💡 Why It Matters

By replacing a remote database call with local storage, Meta reduces per-lookup and per-update network overhead for stateful streaming pipelines. At the scale of ads ranking—where signals must stay fresh and pipelines run continuously—the savings compound across hundreds of pipelines. The migration methodology, now proven on two very different system types, provides a reusable playbook for moving live stream-processing workloads without downtime.

![figure](https://engineering.fb.com/wp-content/uploads/2026/12/From-Batch-to-Streaming-figure-1.png)

![figure](https://engineering.fb.com/wp-content/uploads/2026/12/From-Batch-to-Streaming-figure-3.png)

![figure](https://engineering.fb.com/wp-content/uploads/2026/12/From-Batch-to-Streaming-Table-1.png)

#Meta #StreamingPipelines #RocksDB #DataInfrastructure #AdsRanking #Migration

---

*Source: [From Batch to Streaming: Reusing a Migration Methodology at Meta Scale](https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/)*
