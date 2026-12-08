---
title: "Datasette adds user interface for managing LLM model permissions"
slug: "datasette-adds-user-interface-for-managing-llm-model-permissions"
description: "Users with the new manage-llm-models permission can now interact with LLM settings directly within Datasette, choosing default models for specific purposes and controlling which models are allowed or..."
date: 2026-12-08T18:10:43+05:30
tags: [Datasette, LLM, Permissions, AI]
categories: ["AI", "Database", "LLM Management", "Web Development", "AI Tools"]
image: "https://static.simonwillison.net/static/2026/datasette-llm-ui.webp"
author: "Shoubhik Banerjee"
draft: false
---

# Datasette adds user interface for managing LLM model permissions

Users with the new manage-llm-models permission can now interact with LLM settings directly within Datasette, choosing default models for specific purposes and controlling which models are allowed or blocked.

## ⚙️ Key details

- Accessible at the `/-/llm` endpoint
- Settings defined in `datasette.yaml` take priority over user-selected options
- Changes are stored in Datasette's internal database
- The page displays a history of who changed what

## 💡 Why it matters

This feature centralizes LLM configuration management, allowing users to track changes and enforce model allow/block lists while maintaining a clear audit trail.

#Datasette #LLM #Permissions #AI

---

*Source: [Release: datasette-llm 0.3a0](https://simonwillison.net/2026/Dec/7/datasette-llm-2/)*
