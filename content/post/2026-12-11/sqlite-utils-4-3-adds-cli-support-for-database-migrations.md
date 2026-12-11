---
title: "sqlite-utils 4.3 Adds CLI Support for Database Migrations"
slug: "sqlite-utils-4-3-adds-cli-support-for-database-migrations"
description: "On 10 December 2026 a blog post announced that sqlite-utils version 4.3 adds command‑line support for creating and updating migration files, extending the migrations feature first introduced in..."
date: 2026-12-11T18:15:43+05:30
tags: [sqliteutils, databasemigrations, cli, adventcalendar]
categories: ["AI", "Software Development", "Database Tools", "Open Source"]
image: "https://img.youtube.com/vi/cHWTj4e5B2Q/maxresdefault.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# sqlite-utils 4.3 Adds CLI Support for Database Migrations

On 10 December 2026 a blog post announced that sqlite-utils version 4.3 adds command‑line support for creating and updating migration files, extending the migrations feature first introduced in version 4.

## 🔍 Overview
- sqlite-utils migrations enable repeatable schema changes to a SQLite database (Advent Day 10).
- The feature was first added in version 4 in July.
- Version 4.3 adds CLI commands for creating new migrations.

## 🛠️ How it works
- The CLI command `sqlite-utils create-table` with the `-R` (or `--record`) flag writes the table‑creation statement to a `migrations.py` file instead of applying it immediately.
- Example: `sqlite-utils create-table creatures.db creatures id integer name text --pk id -R`.
- Adding a column works similarly: `sqlite-utils add-column creatures.db creatures weight float --record`.
- `-R` is short for `--record`; it records the change rather than modifying the database.
- After one or more changes are recorded, the accumulated migrations can be applied with `sqlite-utils migrate creatures.db`.

## 📋 Key details
- CLI flags: `-R` equals `--record`.
- Recorded changes are stored in a `migrations.py` file.
- The `sqlite-utils migrate` command applies all recorded migrations to a target database.
- The new commands were demonstrated in an Advent calendar video released on 10 December 2026.

## 🚀 Availability
- Included in sqlite-utils version 4.3, announced on 10 December 2026.

#sqlite-utils #database-migrations #cli #advent-calendar

---

*Source: [sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10)](https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/)*
*Source: [Release: sqlite-utils 4.3](https://simonwillison.net/2026/Dec/10/sqlite-utils/)*
