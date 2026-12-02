---
title: "Datasette 1.0a46 adds large CSV imports via browser"
slug: "datasette-1-0a46-adds-large-csv-imports-via-browser"
description: "Datasette 1.0a46 introduces the capability to import large CSV files directly through the browser, a feature designed to handle data of any size without traditional backend bottlenecks."
date: 2026-12-02T06:14:58+05:30
tags: [Datasette, DataImport, CSV, OpenSource, BrowserTools]
categories: ["AI", "Data Management", "Open Source", "Web Development"]
author: "Shoubhik Banerjee"
draft: false
---

# Datasette 1.0a46 adds large CSV imports via browser

Datasette 1.0a46 introduces the capability to import large CSV files directly through the browser, a feature designed to handle data of any size without traditional backend bottlenecks.

## 🧩 How it works

The new feature allows users to import CSV or TSV files of any size into a Datasette table using the browser upload tool. The process involves streaming and parsing the files locally in the browser. Once processed, the data is sent to the Datasette insert API in batches.

## ⚙️ Key details

- Supports CSV and TSV file formats of any size.
- Files are streamed and parsed in the browser before transmission.
- Data is sent to the Datasette insert API in batches.
- Demonstrated performance includes importing 26,000 rows of iNaturalist observation data in a few seconds.
- Includes new UI for selecting and reordering columns in a table.
- Supports faceting to analyze data.

## 🚀 Availability

This feature was released in Datasette 1.0a46. It is part of a December advent calendar series where new features of Datasette and its plugin ecosystem are demonstrated daily via short videos up to Christmas.

#Datasette #DataImport #CSV #OpenSource #BrowserTools

---

*Source: [Large CSV imports in Datasette (Datasette Advent Day 1)](https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/)*
