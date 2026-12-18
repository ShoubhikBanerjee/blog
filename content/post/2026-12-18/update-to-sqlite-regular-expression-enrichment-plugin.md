---
title: "Update to SQLite regular expression enrichment plugin"
slug: "update-to-sqlite-regular-expression-enrichment-plugin"
description: "On 17th December 2026, an update was released for the enrichment plugin designed for running regular expression transformations against data stored in SQLite."
date: 2026-12-18T12:07:47+05:30
tags: [SQLite, Datasette, Regex, WebAssembly]
categories: ["AI", "Database Tools", "Software Development", "Data Engineering"]
image: "https://static.simonwillison.net/static/2026/datasette-enrichments-re2.webp"
author: "Shoubhik Banerjee"
draft: false
---

# Update to SQLite regular expression enrichment plugin

On 17th December 2026, an update was released for the enrichment plugin designed for running regular expression transformations against data stored in SQLite.

## ⚙️ Key details

This update introduces the following features:
- Integration with hints for Datasette Agent.
- A preview function for expected edits.
- Use of the re2-pyodide library, which enables the plugin to function within Pyodide and WebAssembly environments.

## 🚀 Availability

The plugin utilizes Google's re2 library for data transformations. Users can access a demo of the updated plugin running in Datasette Lite.

#SQLite #Datasette #Regex #WebAssembly

---

*Source: [Release: datasette-enrichments-re2 0.2a0](https://simonwillison.net/2026/Dec/17/datasette-enrichments-re2/)*
