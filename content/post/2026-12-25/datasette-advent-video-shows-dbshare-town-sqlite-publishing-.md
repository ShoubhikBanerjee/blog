---
title: "Datasette Advent Video Shows dbshare.town SQLite Publishing via AT Protocol"
slug: "datasette-advent-video-shows-dbshare-town-sqlite-publishing-via-at-protocol"
description: "On 24 December 2026, Alex Garcia published a Datasette Advent video (Day 24) demonstrating how dbshare.town works, its integration with Datasette Lite, and how the service leverages the AT Protocol..."
date: 2026-12-25T06:07:43+05:30
tags: [SQLite, ATProtocol, Datasette, Bluesky, DecentralizedWeb, DataPublishing]
categories: ["AI", "Database Technology", "Decentralized Web", "Data Publishing", "Web Development"]
image: "https://img.youtube.com/vi/Vv4sgzu250g/maxresdefault.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Datasette Advent Video Shows dbshare.town SQLite Publishing via AT Protocol

On 24 December 2026, Alex Garcia published a Datasette Advent video (Day 24) demonstrating how dbshare.town works, its integration with Datasette Lite, and how the service leverages the AT Protocol to avoid hosting shared files directly.

## 🔍 Overview

dbshare.town is Alex Garcia's project for publishing SQLite databases using the AT Protocol, the same protocol that backs Bluesky. An earlier article (9 December 2026) first covered the service; this Advent video expands on how it functions in practice.

## 🧩 How it works

- Publishing is done through the AT Protocol, the same infrastructure that powers Bluesky.
- Integration with Datasette Lite allows shared databases to be browsed through that interface.
- Because the AT Protocol handles file distribution, Alex does not host the shared files himself, even though he operates the dbshare.town service.

## ⚙️ Key details

- The demonstration is delivered as a Datasette Advent video (Day 24, 24 December 2026).
- The service is built around SQLite databases.
- The underlying protocol is the AT Protocol.

## 💡 Why it matters

The design offloads file hosting to the AT Protocol network, removing the need for the service operator to store and serve database files. This keeps the dbshare.town service lightweight while still providing a browsable sharing layer via Datasette Lite.

#SQLite #ATProtocol #Datasette #Bluesky #DecentralizedWeb #DataPublishing

---

*Source: [Sharing SQLite databases with others on dbshare.town (Datasette Advent Day 24)](https://simonwillison.net/2026/Dec/24/dbshare-town/)*
