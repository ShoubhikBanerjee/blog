---
title: "Datasette Ships Ten Major Features in 2026 Advent Calendar Videos"
slug: "datasette-ships-ten-major-features-in-2026-advent-calendar-videos"
description: "From December 1st to 25th, a series of 25 short daily videos were published to illustrate features added to the Datasette ecosystem in 2026. While the initial goal was to describe work that had taken..."
date: 2026-12-30T18:08:12+05:30
tags: [Datasette, SQLite, Python, LLM, ATProtocol]
categories: ["AI", "Database Tools", "Open Source Software", "AI Integration", "Web Components"]
image: "https://static.simonwillison.net/static/2026/datasette-advent-grid.webp"
author: "Shoubhik Banerjee"
draft: false
---

# Datasette Ships Ten Major Features in 2026 Advent Calendar Videos

From December 1st to 25th, a series of 25 short daily videos were published to illustrate features added to the Datasette ecosystem in 2026. While the initial goal was to describe work that had taken place earlier in the year, the advent calendar videos served as artificial deadlines, resulting in ten major new features being completed and shipped during December.

## 📹 The 25-Video Advent Calendar

The project involved recording 25 short videos, each illustrating a specific feature. 22 of these videos were recorded by the primary author, while Alex Garcia made the other 3. The author utilized Descript for recording, which captures the screen and webcam simultaneously and provides a transcript-driven editing interface for deleting words or editing against an audio waveform.

## 🚀 The Ten Major Features

The following ten projects were completed in December and launched as advent calendar videos:

*   **datasette-llama-server (day 9):** A plugin to run the llama.cpp LLM server as a subprocess managed by Datasette, complete with a UI for searching for and installing models.
*   **sqlite-utils migrations --record (day 10):** New tools in sqlite-utils for building migration files by running and recording individual schema changes using the CLI.
*   **datasette-graphql integration (day 11):** The datasette-graphql plugin now allows Datasette Agent to construct and preview GraphQL queries.
*   **datasette-auth-atproto (day 12):** Enables signing in to Datasette using a Bluesky or other AT Protocol account.
*   **Datasette extract columns (day 14):** A UI in Datasette core for extracting one or more columns into a new foreign key table, shipped in Datasette 1.0a49.
*   **datasette-agent-sandbox-sprites (day 15):** A plugin that makes Fly.io Sprites v2 available as a sandboxed code execution environment for Datasette Agent.
*   **datasette-enrichments redesign (day 16):** A major upgrade to Datasette Enrichments with integration into Datasette Agent.
*   **datasette-import-from-url and datasette-open-data-search (day 18):** Two plugins that allow users to search government open data portals and import data into Datasette with a couple of clicks, or paste in any CSV/TSV/JSON URL.
*   **The <datasette-lite> web component (day 20):** Enables embedding a full WebAssembly+Pyodide version of Datasette on any web page using a `<datasette-lite>` Web Component.
*   **Datasette Edit (day 23):** The launch of edit.datasette.io, a browser-based tool for importing and cleaning data and exporting it as a SQLite database, built on top of Datasette Lite.

## 🧩 Additional Topics and Reflections

Other videos in the calendar covered specific use cases and integrations:
*   **Datasette Paper (day 17):** Demonstrates how Datasette Paper, collaborative markdown documents, integrates with other data by pasting a URL to a Datasette page to display it as an embedded table.
*   **OpenTelemetry Traces:** A video introduced Alex’s work integrating OpenTelemetry into Datasette (from version 1.0a41) to fix slow SQL.
*   **Decentralized Datasette:** Showed how dbshare.town lets users publish a SQLite database to a Bluesky or AT Protocol Personal Data Server and use Datasette Lite to browse it.

The author noted that shipping ten major platform features across 25 videos over a few weeks was not the most effective release strategy, comparing it to a past marketing promotion that combined major launches with minor updates.

![figure](https://static.simonwillison.net/static/2026/descript-broke.webp)

#Datasette #SQLite #Python #LLM #ATProtocol

---

*Source: [Datasette video advent calendar retrospective](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/)*
