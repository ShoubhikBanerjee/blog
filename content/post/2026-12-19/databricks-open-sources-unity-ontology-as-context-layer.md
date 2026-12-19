---
title: "Databricks Open-Sources Unity Ontology as Context Layer"
slug: "databricks-open-sources-unity-ontology-as-context-layer"
description: "This week, Databricks announced the open-sourcing of Unity Ontology, a context layer for data previously known as Genie Ontology. The company also revealed that it surpassed an $8 billion revenue..."
date: 2026-12-19T06:09:00+05:30
tags: [Databricks, UnityOntology, EnterpriseAI, ContextLayers, OntoRank]
categories: ["AI", "Data Engineering", "AI Agents", "Enterprise Software", "Funding"]
image: "https://latent.space/og/card/post/databricks-unity-ontology/010a47a8ef35af2439194be294bb0c035499ea085c9bccd2e6140dc5882c5266.png"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks Open-Sources Unity Ontology as Context Layer

This week, Databricks announced the open-sourcing of Unity Ontology, a context layer for data previously known as Genie Ontology. The company also revealed that it surpassed an $8 billion revenue run-rate, an increase of more than 70% year-over-year, alongside securing $4 billion in strategic funding at a $236B valuation.

## 🤖 Overview
Databricks describes Unity Ontology as "an open, governed context layer that every business can own." The system was launched shortly after the release of Genie One, which expanded the original Genie beyond conversational analytics. In an announcement, CTO Zaharia noted that "context layers are increasingly the bottleneck for enterprise AI and are so important that we believe they will need to be open and easily extendable by every company."

## 🧱 Key Details
The two products together "bring data, AI, and enterprise context under one open governance model." The overall package includes:
*   **Ontology Manager**: The control plane.
*   **Unity Ontology MCP**: Enables any agent to connect to Unity Ontology.
*   **Various APIs**: Supporting the broader ecosystem.

Databricks plans to support ontology import and export in formats including RDF, OWL, OKF, and Apache Ossie.

## 🤩 How It Works
An initial implementation of Unity Ontology has been released on a branch in Unity Catalog OSS, Databricks' existing governance platform. The system features a component named **OntoRank**, which functions like a self-updating knowledge base used by both Genie and external agents. Similar to Google's PageRank algorithm, Unity Ontology automatically learns organizational knowledge and ranks its authority. When ranking data, OntoRank takes into account organizational context, specifically how much pieces of information are referenced and used.

## 💡 Why It Matters
The name change from Genie Ontology to Unity Ontology signifies that the tool "now goes beyond Genie to power agents from any vendor." Snowflake, Palantir, Microsoft, and NVIDIA offer the closest comparisons to this system. While Atlassian's Teamwork Graph focuses on connecting work across apps, Databricks' approach is distinct in its automatic ranking and cross-vendor agent accessibility.

![figure](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/4d7aaf9a-f071-4f80-ac60-c5f930ffaecf/context-layers-feature2.png?t=1797615652)

![figure](https://latent.space/brand/portraits/matei-zaharia-50ae021d.webp)

#Databricks #UnityOntology #EnterpriseAI #ContextLayers #OntoRank

---

*Source: [The Battle for the Context Layer: Why Databricks Open-Sourced Unity Ontology — Latent Space](https://latent.space/p/databricks-unity-ontology/)*
