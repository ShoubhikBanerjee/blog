---
title: "Ragvia v2.0.0 launches enterprise ontology and RAG hybrid retrieval"
slug: "ragvia-v2-0-0-launches-enterprise-ontology-and-rag-hybrid-retrieval"
description: "Ragvia v2.0.0 has been officially released to the main branch, introducing a warm paper-themed enterprise workspace and a closed-loop integration between enterprise ontologies and knowledge bases...."
date: 2026-12-06T22:07:20+05:30
tags: [Ragvia, EnterpriseRAG, KnowledgeGraph, HybridRetrieval, Ontology]
categories: ["AI", "Retrieval Augmented Generation", "Knowledge Management", "Enterprise Software", "Data Engineering"]
image: "https://avatars.githubusercontent.com/u/103022245?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Ragvia v2.0.0 launches enterprise ontology and RAG hybrid retrieval

Ragvia v2.0.0 has been officially released to the main branch, introducing a warm paper-themed enterprise workspace and a closed-loop integration between enterprise ontologies and knowledge bases. The update focuses on hybrid retrieval capabilities, including ontology-based querying, agent constraints, and vector database fusion.

## 🧩 Core Capabilities
The platform now supports a comprehensive set of enterprise data and retrieval tools:
- **Hybrid Retrieval**: Combines Milvus vectors with native BM25, sparse recall, ColBERT, and RRF fusion.
- **Ontology Management**: Supports modeling, fixed-version execution, and bidirectional binding between knowledge bases and ontologies.
- **Re-ranking**: Utilizes 13 types of re-rankers and 86 chunking strategies.
- **Parsing**: Covers 30 parsing backends, including MinerU, DeepDoc, Docling, and MarkItDown.

## ⚙️ Key Features
Users can manage complex knowledge workflows through the unified workspace:
- **Ontology Assets**: Models 11 types of enterprise ontology assets, including objects, relationships, data sources, metrics, rules, and functions. Published versions are immutable and exportable as "asking Skill packages".
- **Knowledge Graph**: Allows multi-dimensional exploration of entities, events, and relationships with path discovery and cross-version snapshot comparison.
- **Governance**: Includes document-level ACL, security trimming, RBAC, SCIM/OIDC/SAML SSO, PII masking, and audit logs.
- **Observability**: Provides full-chain monitoring from pre-check scanning to isolated queues and dead-letter retries.

| Feature | Details |
| :--- | :--- |
| Parsing Backends | 30 backends |
| Chunking Strategies | 86 strategies |
| Re-rankers | 13 types |
| Ontology Assets | 11 categories |
| Evaluation | 80-question public re-test set |

## ⚙️ Deployment Requirements
The system requires specific infrastructure to run effectively:
- **Docker**: Version 20.10+ and Docker Compose 2.0+.
- **Python**: 3.9+ for configuration generation; 3.11+ for source development mode.
- **Node.js**: 20+ and pnpm 10.26 for source development mode.
- **Hardware**: Minimum 4-core CPU, 16 GB RAM, and 50 GB disk space.

## 💡 Operational Context
Ragvia originated from real government and industrial knowledge base deliveries. The system is designed to help teams quickly locate errors, whether they stem from parsing missing tables, governance rule omissions, semantic chunking breaks, missing evidence in recall, re-ranking errors, or generation deviation from the source. High-risk materials still require manual verification.

#Ragvia #EnterpriseRAG #KnowledgeGraph #HybridRetrieval #Ontology

---

*Source: [skygazer42/ragvia](https://github.com/skygazer42/ragvia)*
