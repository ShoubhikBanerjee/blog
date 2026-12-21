---
title: "Rust-based scholarly mining system integrates Gemini and Qdrant for verified literature discovery"
slug: "rust-based-scholarly-mining-system-integrates-gemini-and-qdrant-for-verified-literature-discovery"
description: "A citation-complete, agent-assisted scholarly literature mining system built in Rust has been updated to include new capabilities for handling paywalled content and verifying persistent identifiers...."
date: 2026-12-21T12:07:42+05:30
tags: [Rust, ScholarlyMining, Gemini, Qdrant, AIagents, LiteratureReview]
categories: ["AI", "AI Agents", "Machine Learning", "Research Tools", "Natural Language Processing"]
image: "https://avatars.githubusercontent.com/u/34283364?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Rust-based scholarly mining system integrates Gemini and Qdrant for verified literature discovery

A citation-complete, agent-assisted scholarly literature mining system built in Rust has been updated to include new capabilities for handling paywalled content and verifying persistent identifiers. The system discovers academically valuable papers, verifies persistent identifiers, and downloads authorized PDFs, with an optional workflow to hand off subscription PDFs through lawful user or browser-assisted library methods.

## 🔍 Overview
The project treats every search result as untrusted until it is resolved through a scholarly metadata source and passes explicit checks for quality, relevance, retraction, citation-completeness, and full-text authorization. It is designed to index complete PDF pages as native text plus page images, rerank evidence, and store retrievable evidence in Qdrant.

## 🧩 How it works
The system uses a pure Rust runtime with PDFium-native text and page-image preparation. Budget-model subagents perform bounded, read-only candidate discovery, while a Rust coordinator independently resolves every persistent identifier before a record can enter the corpus. Search workers never receive Gemini or Qdrant credentials and never download papers.

Key architectural features include:
* Digital PDF pages use embedded native text plus a complete rendered page image; pages without usable text automatically use image-only input.
* Original PDFs, checksums, license assertions, raw metadata, and provenance are preserved.
* Deliberate paywalled discovery and retention are disabled by default, using a resumable publisher-link handoff optionally assisted by an authorized existing Chrome session.
* Each paper gets an isolated Compose project, private Qdrant service and volume, host workspace, SQLite database, and corpus-scoped vector IDs.
* SQLite-backed resumable stages make large corpus runs recoverable.

## ⚙️ Key details
The system utilizes specific models and data sources for its operations:

| Component | Function |
| :--- | :--- |
| `gemini-embedding-2` | Multimodal page and query embeddings |
| `gemini-decision-2` | Calibrated relevance screening and page reranking |
| Crossref, OpenAlex, arXiv | Discovery and identifier resolution |
| Semantic Scholar | Optional enrichment |
| ScienceDirect API | Opt-in abstract retrieval for DOI-matched missing abstracts |

Exports include CSL JSON, BibTeX, RIS, canonical JSONL, and corpus audits. ScienceDirect abstract enrichment is independently disabled by default; if enabled, it requires an API key from Elsevier and specific configuration in the paper's `.env` file.

## 🚀 Availability
The recommended path pulls the exact published image version declared in `.env.example`; it does not use `latest`. Users can alternatively use Rust stable 1.97.1 or newer with Cargo, Clippy, and rustfmt for a native CLI build. Rust is not required on the host when using the prebuilt image. A `QDRANT_API_KEY` is a locally generated secret for the bundled self-hosted service, not a vendor-issued token. Users must verify that the matching release exists under the canonical repository's GitHub Releases before pulling.

#Rust #ScholarlyMining #Gemini #Qdrant #AIagents #LiteratureReview

---

*Source: [Ruisi-Lu/academic-literature-mining-skill](https://github.com/Ruisi-Lu/academic-literature-mining-skill)*
