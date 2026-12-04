---
title: "Datasette 1.0a47 adds label column support for table summaries"
slug: "datasette-1-0a47-adds-label-column-support-for-table-summaries"
description: "The Datasette project released version 1.0a47, introducing a new feature that allows users to set a 'label column' for a database table. This addition enables Datasette to determine which columns to..."
date: 2026-12-04T22:07:22+05:30
tags: [Datasette, DatabaseTools, SQLite, Python, WebTools]
categories: ["AI", "Database Tools", "Developer Tools", "Open Source", "Data Management"]
image: "https://img.youtube.com/vi/i3dfR7xm3iI/maxresdefault.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Datasette 1.0a47 adds label column support for table summaries

## 🔍 Overview

The Datasette project released version 1.0a47, introducing a new feature that allows users to set a "label column" for a database table. This addition enables Datasette to determine which columns to use when summarizing tables involved in relationships. The feature was highlighted in a video tutorial released on 3rd December 2026, which covered creating tables, data entry, and relationship management in Datasette.

## ⚙️ Key details

- **New Feature**: The ability to set a "label column" for a table was added in Datasette 1.0a47.
- **Functionality**: When a table with a defined label column is included in a relationship, Datasette uses that column to summarize the table.
- **Tutorial Content**: The associated video covered creating tables, inserting and updating data, altering tables, and setting up foreign key and many-to-many relationships.

## 🧩 How it works

Users can launch the latest Datasette alpha without pre-installing it by using the `uvx` command-line tool. The following command structure is used to set up the environment:

```bash
uvx --pre datasette sightings.db --create --root
```

| Flag | Purpose |
| :--- | :--- |
| `--pre` | Retrieves the latest Datasette alpha version. |
| `--create` | Creates the specified database (e.g., `sightings.db`) if it does not already exist. |
| `--root` | Provides a URL in the terminal for signing in as root, ensuring permissions to create/alter tables and insert data. |

#Datasette #DatabaseTools #SQLite #Python #WebTools

---

*Source: [Creating tables and data entry in Datasette (Datasette Advent Day 3)](https://simonwillison.net/2026/Dec/3/creating-tables-and-data-entry/)*
