---
title: "Databricks Announces General Availability of Ontology Manager for Unity Catalog"
slug: "databricks-announces-general-availability-of-ontology-manager-for-unity-catalog"
description: "Databricks has announced the General Availability of Ontology Manager, the control plane for building, governing, and continuously improving Unity Ontology — the open, governed context layer for..."
date: 2026-12-16T22:11:09+05:30
tags: [Databricks, UnityCatalog, Ontology, AIAgents, DataGovernance, GenAI]
categories: ["AI", "Data Management", "AI Agents", "Enterprise AI", "Data Governance"]
image: "https://www.databricks.com/sites/default/files/blog_images/introducing-ontology-manager-the-control-plane-for-blog-img-og.png"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks Announces General Availability of Ontology Manager for Unity Catalog

Databricks has announced the General Availability of Ontology Manager, the control plane for building, governing, and continuously improving Unity Ontology — the open, governed context layer for enterprise AI built into Unity Catalog. A lightweight version of the Ontology Manager UI is also included in the initial open-source release of Unity Ontology in Unity Catalog OSS.

## 🔍 Overview

- Ontology Manager provides a single place to explore business knowledge by domain, monitor ontology performance, and act on recommendations to improve it.
- It delivers a single view of the ontology organized by business domain and subdomain.
- Within each domain, users can explore knowledge the ontology has learned automatically alongside knowledge teams govern, seeing how the two relate within the current workspace.
- The system shows domains Unity Ontology has inferred on its own and knowledge not yet associated with any domain, helping identify where to organize next.
- Ontology Snippets inherit the permissions of the assets they were learned from, so people and their agents only see knowledge derived from data they can access.

## 🧩 How It Works

### Domain Structure and Creation
- The starting point is the domain structure.
- Domains can be created manually or conversationally with Genie Code, which asks questions about the organization, proposes a structure, and lets users iterate before applying changes.
- Once domains are in place, relevant tables, Metric Views, dashboards, and Genie agents can be associated with each one so agents know which sources to trust for each business area.
- Where agents need context beyond what they have learned, Pages can document business concepts, definitions, and processes.
- Pages can be authored manually, created programmatically via APIs, or drafted by Genie Code from files, free-form text, or existing documentation accessible through MCP connections.
- Organizations with existing business glossaries can bulk import them.

### Delegated Governance
- Rather than relying on a central team to model and maintain knowledge across the entire business, stewardship of each domain can be delegated to the experts who know that area best.
- Domains are governed in Unity Catalog, and curator permissions control who can manage each domain, so Finance and Marketing can each curate their own definitions without waiting on a central team.

## ⚙️ Key Details

### Health Metrics
- Ontology Manager's health metrics show how the ontology is used in conversations over time.
- Across the whole ontology: conversations count, how many needed the ontology, and how many cited ontology content (asset, Page, or Ontology Snippet) in the final answer.
- Within a domain: conversations that retrieved content from that domain and how many cited it.
- Most frequently cited Pages and Ontology Snippets are surfaced both across the full ontology and within individual domains.
- Top contributors to each domain are visible, making it easier to identify the right people to involve when knowledge needs review or updates.

### Insights and Recommendations
- The Insights section recommends specific actions to close gaps.
- Insights surfaces three types of recommendations based on the organization's data estate and how people use agents like Genie.

## 🚀 Availability
- Ontology Manager is now Generally Available.
- A lightweight version of the Ontology Manager UI is included in the initial open-source release of Unity Ontology in Unity Catalog OSS.

![figure](https://www.databricks.com/sites/default/files/inline-images/Hero.gif?v=1797375704)

![figure](https://www.databricks.com/sites/default/files/inline-images/Health-Metrics.png?v=1797387777)

![figure](https://www.databricks.com/sites/default/files/blog_images/introducing-ontology-manager-the-control-plane-for-blog-img-2.gif?v=1797362994)

#Databricks #UnityCatalog #Ontology #AIAgents #DataGovernance #GenAI

---

*Source: [Introducing Ontology Manager: The control plane for your enterprise ontology](https://www.databricks.com/blog/introducing-ontology-manager-control-plane-your-enterprise-ontology)*
