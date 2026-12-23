---
title: "Datasette Uses OpenTelemetry to Diagnose Slow SQL Queries"
slug: "datasette-uses-opentelemetry-to-diagnose-slow-sql-queries"
description: "Alex Garcia added OpenTelemetry support to Datasette earlier this year. In the Datasette Advent Day 22 video, this capability is demonstrated to track down and fix a slow SQL query within a dashboard..."
date: 2026-12-23T12:07:02+05:30
tags: [Datasette, OpenTelemetry, Database, Performance, SQL]
categories: ["AI", "Data Engineering", "Databases", "Web Development", "Observability"]
image: "https://img.youtube.com/vi/37mhB09h6E4/maxresdefault.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Datasette Uses OpenTelemetry to Diagnose Slow SQL Queries

Alex Garcia added OpenTelemetry support to Datasette earlier this year. In the Datasette Advent Day 22 video, this capability is demonstrated to track down and fix a slow SQL query within a dashboard built on 7 million flights.

## 🧩 How it works
The demonstration uses OpenTelemetry Traces to identify performance bottlenecks. Once the slow query was located, it was fixed by adding indexes.

## ⚙️ Key details
The video features three plugins created by Alex Garcia to facilitate trace debugging and export:

| Plugin Name | Function |
| :--- | :--- |
| datasette-otel-viewer | Debugging traces locally |
| datasette-otel-otlp-exporter | Sending traces to OTLP endpoints |
| datasette-otel-file-exporter | Exporting traces to JSON or Parquet, locally or in S3 |

#Datasette #OpenTelemetry #Database #Performance #SQL

---

*Source: [Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)](https://simonwillison.net/2026/Dec/22/opentelemetry-traces/)*
