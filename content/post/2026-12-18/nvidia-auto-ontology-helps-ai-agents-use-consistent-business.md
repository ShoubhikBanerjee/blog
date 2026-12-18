---
title: "NVIDIA Auto-Ontology Helps AI Agents Use Consistent Business Definitions"
slug: "nvidia-auto-ontology-helps-ai-agents-use-consistent-business-definitions"
description: "NVIDIA has introduced Auto-Ontology, a component of the NVIDIA Agent Knowledge Foundation, designed to provide AI agents with reusable business context. By defining business concepts and mapping them..."
date: 2026-12-18T06:20:06+05:30
tags: [NVIDIA, AIAgents, DataOntology, SQL, KnowledgeGraphs]
categories: ["AI", "AI Agents", "Data Management", "Enterprise Software", "Natural Language Processing"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/Auto-Ontology.gif"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Auto-Ontology Helps AI Agents Use Consistent Business Definitions

NVIDIA has introduced Auto-Ontology, a component of the NVIDIA Agent Knowledge Foundation, designed to provide AI agents with reusable business context. By defining business concepts and mapping them to underlying data, the tool helps agents avoid misjudging business goals caused by conflicting data definitions across finance, sales, and operations.

## 🔍 The Problem with Definitions
Analytics agents often fail when they do not share the specific definitions used by human teams to measure progress. For instance, sales and finance departments may use different rules for counting customers or calculating revenue. When these definitions are ambiguous, an agent can write syntactically valid SQL that answers a different question than intended. A query might execute successfully but use the wrong location or calculate revenue at the wrong level of detail.

## 🧩 How It Works
Auto-Ontology uses an ontology to record business concepts, map them to specific tables and columns, and document relationships, metric calculations, data lineage, and certification status. This shared context allows agents to retrieve definitions through tools rather than inferring them each time. 

In a structured-data analytics use case, an agent connected via the Model Context Protocol (MCP) can look up the same revenue definition used in a dashboard. The agent can then identify the necessary tables and joins, generate and execute SQL, inspect the results, and return the answer with the supporting SQL and execution steps. If an ontology does not cover a requested topic, such as ad spend, the agent can offer alternatives like revenue or ask whether another source tracks the metric.

## ⚙️ Key Capabilities
The Auto-Ontology open toolkits are designed to be adopted independently in existing data and agent workflows. The primary capabilities include:

*   **Draft Generation:** Generates initial ontology drafts from database schemas, keys, metadata, and available context such as query history for expert review.
*   **Context Provision:** Makes reviewed business context available to agents.
*   **Evaluation:** Compares agent answers against a schema-only baseline to identify where definitions or relationships need refinement.
*   **Exchange:** Facilitates the exchange of definitions across different systems.

## 💡 Practical Example
A documented example uses Microsoft’s Wide World Importers sample database to answer a specific revenue question: "What was revenue for the USB food flash drive—sushi roll in Pennsylvania in June 2015?" 

To answer this, the agent must identify the specific product, select the correct revenue calculation, and connect invoice lines to invoices, customers, cities, and states. Using the ontology, the agent returned a result of $588.80 from three invoice lines, including the SQL and steps used to produce the answer.

This approach is most useful when questions vary, definitions conflict across sources, or several agents need to apply the same definitions consistently.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/auto-ontology-figure-2-source-tables-and-business-concepts.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/figure-1-3.webp)

#NVIDIA #AIAgents #DataOntology #SQL #KnowledgeGraphs

---

*Source: [Ground Agents in Business Context with NVIDIA Auto-Ontology | NVIDIA Technical Blog](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/)*
