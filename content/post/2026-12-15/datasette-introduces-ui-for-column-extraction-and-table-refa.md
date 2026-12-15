---
title: "Datasette introduces UI for column extraction and table refactoring"
slug: "datasette-introduces-ui-for-column-extraction-and-table-refactoring"
description: "A new feature has been added to Datasette that provides a user interface for refactoring denormalized tables by extracting columns into separate foreign key relationship tables. This development is..."
date: 2026-12-15T12:09:59+05:30
tags: [Datasette, SQLite, DataEngineering, DatabaseRefactoring]
categories: ["AI", "Data Management", "Software Development", "Database Tools"]
image: "https://img.youtube.com/vi/Dp9qQLwf_u8/maxresdefault.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Datasette introduces UI for column extraction and table refactoring

A new feature has been added to Datasette that provides a user interface for refactoring denormalized tables by extracting columns into separate foreign key relationship tables. This development is part of an ongoing effort to improve data cleaning capabilities within the platform.

## 🧩 How it works

The new functionality acts as a user interface layer for the existing sqlite-utils extract mechanism. This approach follows an emerging trend of using the library to power new features within Datasette.

## ⚙️ Key details

Recent updates to support this feature include:

* Integration of a "before_swap" callback for both table.transform() and table.extract().
* The ability to inspect or modify a replacement table after data migration but prior to it replacing the original table.
* Support for extracting one or multiple columns into a separate table.

## 💡 Why it matters

The implementation of column extraction was assisted by the GPT-6.3 Astra model, which suggested the use of a callback function to resolve a specific edge case during development.

#Datasette #SQLite #DataEngineering #DatabaseRefactoring

---

*Source: [Refactoring tables in Datasette with “extract columns” (Datasette Advent Day 14)](https://simonwillison.net/2026/Dec/14/refactoring-tables/)*
*Source: [Release: sqlite-utils 4.4](https://simonwillison.net/2026/Dec/14/sqlite-utils/)*
