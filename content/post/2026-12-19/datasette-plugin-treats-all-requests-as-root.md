---
title: "Datasette plugin treats all requests as root"
slug: "datasette-plugin-treats-all-requests-as-root"
description: "A new release of the `datasette-unsafe-root-for-all` plugin, version `0.1a0`, has been published. It is described as an extremely unsafe plugin for Datasette that treats every request as if it were..."
date: 2026-12-19T22:07:48+05:30
tags: [Datasette, SQLite, WebDevelopment, OpenSource, Plugin]
categories: ["AI", "Data Engineering", "Web Development", "Open Source"]
author: "Shoubhik Banerjee"
draft: false
---

# Datasette plugin treats all requests as root

## 🔍 Overview
A new release of the `datasette-unsafe-root-for-all` plugin, version `0.1a0`, has been published. It is described as an extremely unsafe plugin for Datasette that treats every request as if it were made by a root user, including requests from anonymous users.

## 🧩 How it works
The plugin is implemented simply and functions by assigning root-level privileges to all incoming requests, regardless of the user's identity or authentication status. The implementation is minimal enough to be shared as a single snippet.

## ⚙️ Key details
- **Package name**: `datasette-unsafe-root-for-all`
- **Version**: `0.1a0`
- **Purpose**: Useful for local development servers, specifically for testing new plugins that require a root session for all requests.
- **Usage**: The plugin can be run locally using the command `uvx --with datasette-unsafe-root-for-all datasette`.

#Datasette #SQLite #WebDevelopment #OpenSource #Plugin

---

*Source: [Release: datasette-unsafe-root-for-all 0.1a0](https://simonwillison.net/2026/Dec/18/datasette-unsafe-root-for-all/)*
