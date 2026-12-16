---
title: "EOS Builds Custom Databricks AI Agent to Support Global Field Service Teams"
slug: "eos-builds-custom-databricks-ai-agent-to-support-global-field-service-teams"
description: "EOS GmbH has developed a custom AI agent on Databricks to support its field service teams. The new assistant integrates technical documents, 130,000 past service cases, spare parts data, and training..."
date: 2026-12-16T12:08:26+05:30
tags: [Databricks, AIAgents, FieldService, EnterpriseAI]
categories: ["AI", "AI Agents", "Data Engineering", "Enterprise AI", "Manufacturing"]
image: "https://www.databricks.com/sites/default/files/blog_images/how-eos-built-an-ai-agent-for-blog-img-og.png"
author: "Shoubhik Banerjee"
draft: false
---

# EOS Builds Custom Databricks AI Agent to Support Global Field Service Teams

EOS GmbH has developed a custom AI agent on Databricks to support its field service teams. The new assistant integrates technical documents, 130,000 past service cases, spare parts data, and training videos into a unified platform, allowing field service teams to access cited answers in seconds.

## 🔍 Overview
EOS GmbH, headquartered in Krailling near Munich, Germany, manufactures industrial 3D printing systems for metals and polymers, along with materials, software, and services. More than 250 service employees across more than 60 countries install, maintain, troubleshoot, and optimize these systems. To assist them, EOS built a custom AI agent on Databricks that searches past service cases, manuals, spare parts data, and training videos to quickly provide cited answers to technical queries.

## 🧩 How it works
All data sources are ingested into Databricks and governed in Unity Catalog, providing full lineage from the source system to the generated answer. The data flows through a structured three-tier architecture:

| Layer | Function |
| :--- | :--- |
| **Bronze** | Stores raw data from ERP, CRM, the document repositories, the knowledge repository, and the training platform. |
| **Silver** | Standardizes, cleans, and enriches raw data while applying quality checks and privacy controls. |
| **Gold** | Prepares search-ready datasets, embeddings, and summaries for answer generation. |

Automated pipelines keep these layers reliable and up to date, enabling the system to refresh service knowledge as sources change. The document parsing and structuring process involves several key steps:
* Databricks `ai_parse_document` extracts text, tables, figures, and document structure from technical PDFs.
* Approximately 1,000 technical PDFs are converted into 42,000 heading-based chunks, and 74 structured tables are extracted.
* Documents are split by section headings instead of fixed page windows to preserve their original structure.
* Diagrams, screenshots, and illustrations are made searchable through AI-generated descriptions.

## ⚙️ Key details
The custom assistant features the following deployment and query verification characteristics:
* **Deployment and Infrastructure:** The agent logic is packaged with MLflow and runs on a CPU Model Serving endpoint. It calls AI Search and a Databricks-hosted large language model (LLM) through Unity Gateway. Engineers interact with it via a chat application on Databricks Apps, secured by enterprise single sign-on.
* **Serial Number and Product Validation:** The agent looks up tickets by machine serial number and can filter search results by serial number, allowing a fix found in one country to assist engineers worldwide. It also normalizes product names (such as converting "P7" to "P770") and cross-references each part number against the product structure.
* **Component Tracking:** EOS created a searchable product-structure view where every replaceable component carries its assembly lineage. The assistant combines semantic search over natural-language part descriptions with structured filters for machine type and attributes, verifying each result against the product structure and replacement relationships.

![figure](https://www.databricks.com/sites/default/files/blog_images/how-eos-built-an-ai-agent-for-blog-img-3.png)

![figure](https://www.databricks.com/sites/default/files/blog_images/how-eos-built-an-ai-agent-for-blog-img-4.png)

#Databricks #AIAgents #FieldService #EnterpriseAI

---

*Source: [How EOS built an AI agent for field service](https://www.databricks.com/blog/how-eos-built-ai-agent-field-service)*
