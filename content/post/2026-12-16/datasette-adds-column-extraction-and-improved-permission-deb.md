---
title: "Datasette adds column extraction and improved permission debugging"
slug: "datasette-adds-column-extraction-and-improved-permission-debugging"
description: "A recent release of Datasette introduced column extraction for tables and a new system for tracking and debugging permission checks."
date: 2026-12-16T22:11:09+05:30
tags: [Datasette, Database, Plugin, API, SQLite]
categories: ["AI", "Databases", "Developer Tools", "Open Source"]
author: "Shoubhik Banerjee"
draft: false
---

# Datasette adds column extraction and improved permission debugging

A recent release of Datasette introduced column extraction for tables and a new system for tracking and debugging permission checks.

## 🧩 How it works
- **Column Extraction**: Users can select one or more columns in a table and extract them out to another table, with the new table referenced by a foreign key.
- **Permission Tracking**: Datasette tracks the 200 most recent permission checks performed. Users holding the `permissions-debug` permission can use this to debug permissions policies.
- **Filtering Noise**: Previously, the interface was noisy because a single page might run dozens of permission checks for minor elements, such as determining visibility of an "edit" button. Core now marks permission checks as "used" only when they gate a real user action, such as updating or deleting a row.

## ⚙️ Key details
- **API Explorer**: The release features a new API explorer for users to try out.
- **Plugin Support**: Plugins can utilize a new `request_permission_checks()` hook to take custom actions against the list of checks used during a request.

#Datasette #Database #Plugin #API #SQLite

---

*Source: [Release: datasette 1.0a49](https://simonwillison.net/2026/Dec/16/datasette/)*
