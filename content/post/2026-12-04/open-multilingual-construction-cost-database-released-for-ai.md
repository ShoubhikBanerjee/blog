---
title: "Open Multilingual Construction Cost Database Released for AI Agents"
slug: "open-multilingual-construction-cost-database-released-for-ai-agents"
description: "An open multilingual construction cost database has been released, providing over 55,000 work items and 27,000 resources across 30 regions. The dataset is designed to support AI agents and automation..."
date: 2026-12-04T12:07:14+05:30
tags: [AIagents, ConstructionTech, OpenData, Qdrant, n8n, CostEstimation]
categories: ["AI", "AI Agents", "Construction Tech", "Open Data", "Automation"]
image: "https://avatars.githubusercontent.com/u/94158709?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Open Multilingual Construction Cost Database Released for AI Agents

An open multilingual construction cost database has been released, providing over 55,000 work items and 27,000 resources across 30 regions. The dataset is designed to support AI agents and automation pipelines for calculating estimates based on text, images, and CAD files.

## 🔍 Overview
The release includes the DDC CWICR (Construction Work Items, Components & Resources) dataset, which serves as the core data layer for estimating. Key specifications include:

- **Scale**: 55,719 work items and 27,672 resources.
- **Coverage**: 30 countries and 23 languages.
- **License**: CC_BY_NC_4.0 + Commercial.
- **Version**: v0.1.1.
- **Vector Database**: Qdrant.
- **Embeddings**: OpenAI 3072d.

## 🧩 How it works
The system utilizes semantic search via a Qdrant vector database to process inputs and generate cost estimates. It supports three primary input methods through n8n automation pipelines:

| Input Type | Source | Output |
| :--- | :--- | :--- |
| Quick scope-to-estimate | Telegram / chat message | Matched work items + estimate |
| Visual extraction | Site photos, scanned BOQ, photo-PDF | Extracted scope → estimate |
| Quantification | Revit / IFC / DWG model export | 4D/5D estimate + breakdown |

## ⚙️ Key details
- **Automation**: Uses n8n for calculating estimates.
- **Search**: Implemented via Qdrant vector DB.
- **Estimation**: Supports 4D/5D planning and quantification.

## 🚀 Availability
A live demo of the database is available at openconstructionestimate.com. The data is also pre-loaded in an open-source ERP that can be installed via command line:

```
pip install --upgrade openconstructionerp
openestimate
```

The desktop app launches at http://localhost:8080 with the 30 CWICR country tracks pre-installed. The ERP includes a professional BoQ editor, AI-powered photo/PDF/CAD takeoff, 4D/5D planning, and dashboards.

#AIagents #ConstructionTech #OpenData #Qdrant #n8n #CostEstimation

---

*Source: [datadrivenconstruction/OpenConstructionEstimate-DDC-CWICR](https://github.com/datadrivenconstruction/OpenConstructionEstimate-DDC-CWICR)*
