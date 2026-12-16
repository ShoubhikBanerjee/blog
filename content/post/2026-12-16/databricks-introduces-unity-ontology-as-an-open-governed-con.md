---
title: "Databricks Introduces Unity Ontology as an Open, Governed Context Layer"
slug: "databricks-introduces-unity-ontology-as-an-open-governed-context-layer"
description: "Databricks is introducing Unity Ontology, an open and open-sourced context layer that evolves the Genie Ontology into a managed system where every business can own its context."
date: 2026-12-16T22:11:09+05:30
tags: [Databricks, AIAgents, DataGovernance, Ontology, UnityCatalog]
categories: ["AI", "AI Agents", "Data Governance", "Knowledge Management", "Data Engineering"]
image: "https://www.databricks.com/sites/default/files/blog_images/introducing-unity-ontology-the-open-governed-context-blog-img-og.png"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks Introduces Unity Ontology as an Open, Governed Context Layer

Databricks is introducing Unity Ontology, an open and open-sourced context layer that evolves the Genie Ontology into a managed system where every business can own its context.

## 🔍 Overview
Unity Ontology is built into Unity Catalog, unifying open governance across tables, unstructured data, and AI assets. It brings modeled business knowledge—such as Domains, Pages, and Metric Views—alongside automatically learned Ontology Snippets into the same catalog as the data they describe. The system supports open standards like OWL and RDF, ensuring context remains portable and compatible with external agents.

## 🧩 How It Works
The ontology combines two types of knowledge:
*   **Automatically Learned Knowledge:** Derived from data across the enterprise, including how people and agents use it, the queries they run, and the artifacts they create. This extends to documents, applications, and systems that capture business operations.
*   **Governed Knowledge:** Managed by teams using Domains, Pages, Metric Views, and certified assets in Unity Catalog to define concepts that matter most, such as revenue and active customer.

A component called OntoRank evaluates the authority of both learned and governed knowledge, prioritizing governed definitions while selecting the most relevant context for each agent's question. The new Ontology MCPs expose tools for any MCP-compatible agent to retrieve modeled and learned knowledge, as well as provide feedback and deposit or correct new information.

## ⚙️ Key Details
*   **Performance Benchmark:** This year, Genie, powered by Genie Ontology, answered 91% of business questions correctly in an enterprise benchmark built with Turing. This compares to 45% and 58% for two leading frontier agents, while using less than half the tokens.
*   **Problem Addressed:** Inconsistent definitions (e.g., "active customer") and context leaking are identified as risks similar to bad data. Unity Ontology aims to prevent these by keeping context inside the catalog, governed by the same tags and access controls as data.
*   **Ontology Manager:** Now Generally Available, this control plane allows domain experts and context engineers to view what the ontology knows and how agents use it. It enables teams to enrich the ontology, identify knowledge gaps from agent activity, and measure impact via usage metrics.
*   **Scalability:** Stewardship can be delegated by domain, allowing organizations to scale ontology development and governance without relying on a central team.

## 💡 Why It Matters
The Databricks AI Index notes that 75% of enterprises already use two or more AI models or agent harnesses, with 50% using three or more. In this fragmented landscape, bad context can be as harmful to agents as bad data. By connecting to all data and working with every agent through open standards, Unity Ontology ensures that any MCP-compatible agent—from general-purpose assistants like Claude and ChatGPT to embedded business agents—can draw on a single, continuously improving understanding of the business.

## 🚀 Availability
*   **Unity Ontology:** Now introduced as an open, governed context layer.
*   **Ontology Manager:** Generally Available.
*   **Compatibility:** Works with any MCP-compatible agent.

![figure](https://www.databricks.com/sites/default/files/blog_images/introducing-unity-ontology-the-open-governed-context-blog-img-1.gif)

![figure](https://www.databricks.com/sites/default/files/blog_images/introducing-unity-ontology-the-open-governed-context-blog-img-3.png)

![figure](https://www.databricks.com/sites/default/files/inline-images/ontology-tour-oss2.gif)

#Databricks #AIAgents #DataGovernance #Ontology #UnityCatalog

---

*Source: [Introducing Unity Ontology: the open, governed context layer for enterprise AI](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai)*
