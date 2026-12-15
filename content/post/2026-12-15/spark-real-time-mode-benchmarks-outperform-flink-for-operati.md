---
title: "Spark Real-Time Mode benchmarks outperform Flink for operational workloads"
slug: "spark-real-time-mode-benchmarks-outperform-flink-for-operational-workloads"
description: "Apache Spark introduces Real-Time Mode in Structured Streaming and Spark Declarative Pipelines, designed to handle operational workloads with sub-second latency. This update allows teams to replace..."
date: 2026-12-15T18:07:40+05:30
tags: [ApacheSpark, RealTimeData, DataEngineering, ApacheFlink, LatencyOptimization]
categories: ["AI", "Data Engineering", "Streaming Data", "Machine Learning", "Big Data"]
image: "https://www.databricks.com/sites/default/files/2026-12/2-OG-Image-2026-12-Blog-Guide-to-Real-Time-Data-Processing-Tools-OG-1200x628-2x.png"
author: "Shoubhik Banerjee"
draft: false
---

# Spark Real-Time Mode benchmarks outperform Flink for operational workloads

Apache Spark introduces Real-Time Mode in Structured Streaming and Spark Declarative Pipelines, designed to handle operational workloads with sub-second latency. This update allows teams to replace separate engines like Apache Flink with a single stack, eliminating the need for dual maintenance, codebases, and on-call rotations for analytics and real-time operations.

## 🧩 How it works
Real-Time Mode runs on the same APIs that teams already use for batch and streaming workloads. The primary shift is from micro-batch processing to true event-driven processing:
- Events are processed up to 100x faster than micro-batch mode.
- In Databricks benchmarks, Real-Time Mode is up to 92% faster than Apache Flink.
- Moving an existing pipeline to real-time processing is a configuration change; the code remains the same.
- The goal is continuous ingestion, transformation, and delivery of data so applications and AI agents can act on each event in under a second.

## ⚙️ Key details
When applications require sub-second answers, Spark's traditional micro-batch mode proved too slow. For example, MakeMyTrip measured latencies of 1 to 2 seconds even after extensive tuning, leading many teams to adopt Apache Flink as a second engine. Real-Time Mode addresses this gap by ensuring that if a machine acts on each event and a few seconds of delay changes the outcome, the workload belongs in this mode.

| Customer/Entity | Result/Metric |
| :--- | :--- |
| Coinbase | Computes 250+ machine learning features on streaming data at under 100 ms P99; 80%+ reduction in end-to-end latency |
| DraftKings | Uses Real-Time Mode and Lakebase to provide fresh transaction data for fraud AI agents; built unified feature pipelines for ML training and online inference |
| MakeMyTrip | Cut P50 latency from about 1.23 seconds to 44 ms; saw a 7% lift in click-through rate |
| Dutch Railways (NS) | Processes 100B+ telemetry data points a day from 10,000+ sensors per train |
| Databricks Feature Store | Reaches 200 ms P99 latency from Kafka to the online store |
| Air Traffic Control demo | Processes live flight telemetry with sub-300 ms end-to-end latency |

## 💡 Why it matters
Running real-time workloads on the same stack used for analytics reduces operational overhead. Most mature engines can process events in under a second, meaning performance gaps often force workarounds or the adoption of second tools. By consolidating onto one stack, organizations can scale as real-time workloads grow without fragmenting their governance or engineering resources.

The focus here is on operational workloads, distinct from direct ingestion into a lakehouse (e.g., via Zerobus Ingest) or querying data after it lands. The sub-second target applies from source to sink, requiring each layer of the architecture to spend part of that budget.

#ApacheSpark #RealTimeData #DataEngineering #ApacheFlink #LatencyOptimization

---

*Source: [The guide to real-time data processing tools in 2027](https://www.databricks.com/blog/guide-real-time-data-processing-tools-2027)*
