---
title: "FLAMEHAVEN FileSearch Adds 34‑Format Support, Optional LLM Answers, Self‑Host Docker"
slug: "flamehaven-filesearch-adds-34format-support-optional-llm-answers-selfhost-docker"
description: "FLAMEHAVEN FileSearch, an open‑source tool for local document indexing and AI‑powered search, now ships with comprehensive support for 34 file formats, optional LLM answer generation, and a..."
date: 2026-12-24T22:10:46+05:30
tags: [AI, OpenSource, LLM, Python, DocumentSearch]
categories: ["AI", "Artificial Intelligence", "Software Development", "Data Management", "Open Source"]
image: "https://avatars.githubusercontent.com/u/242357858?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# FLAMEHAVEN FileSearch Adds 34‑Format Support, Optional LLM Answers, Self‑Host Docker

FLAMEHAVEN FileSearch, an open‑source tool for local document indexing and AI‑powered search, now ships with comprehensive support for 34 file formats, optional LLM answer generation, and a self‑hosted Docker deployment.

## 🔍 Overview
- Indexes local documents and stores retrieval artifacts on infrastructure you control.
- Exposes search via a Python SDK or a FastAPI API.
- Supports 34 documented file formats: PDF, DOCX/DOC, XLSX, PPTX, RTF, HTML, CSV, LaTeX, WebVTT, images, and plain text.
- Retrieval uses BM25, semantic vectors, or a hybrid of both.
- Optional answer generation through Gemini, Ollama, OpenAI‑compatible, OpenAI, or Anthropic providers.
- Retrieval quality depends on parser coverage, provider choice, and corpus quality.
- Search confidence is reported; low_confidence indicates results that probably do not answer the query.

## 🧩 How it Works
- Documents are ingested and parsed locally into chunks.
- Chunks are stored in a local document store with optional Redis caching.
- Retrieval queries are ranked using BM25 or vector embeddings, optionally merged.
- If a provider is configured, the top passages are sent to the LLM for answer generation.
- Hidden text is omitted; answers cannot carry external data via links or images.

## ⚙️ Key Details
- Deployment options: Docker, Python SDK, or an API‑server.
- Docker commands: `docker build -t flamehaven-filesearch .` and `docker run -d -p 8000:8000 -e GEMINI_API_KEY="your_gemini_api_key" -e FLAMEHAVEN_ADMIN_KEY="a_long_random_value" -v "$(pwd)/data:/app/data" flamehaven-filesearch`.
- Server runs at http://localhost:8000; dashboard at http://localhost:8000/dashboard/.
- API keys can be scoped to a single store (e.g., `store:handbook`) or all stores; quotas and limits apply per key.
- Supports OAuth2/OIDC for authentication.
- Explicit API and admin boundaries are enforced.
- 28 security attacks are documented in the repository, with repeatable benchmarks.
- Operational caveats are kept visible in‑repo.
- Storage backends: JSON folder, PostgreSQL with pgvector, optional Redis cache.
- Adapters are available for LangChain, LlamaIndex, Haystack, and CrewAI.
- Frontmatter, aliases, tags, and wikilinks enable searching by note name.

## 🚀 Availability
- Docker image is ready for deployment.
- Python SDK entry points are provided.
- FastAPI endpoints allow integration with custom applications.
- The tool can run in cloud‑provider or local‑provider modes.

## 💡 Why it Matters
- Local indexing means no model downloads; the same text always produces the same vector.
- Security boundaries are explicit; third‑party provider modes are not zero‑trust or air‑gapped.
- The system is fully operable offline, with all artifacts stored on user‑controlled infrastructure.

#AI #OpenSource #LLM #Python #DocumentSearch

---

*Source: [flamehaven01/Flamehaven-Filesearch](https://github.com/flamehaven01/Flamehaven-Filesearch)*
