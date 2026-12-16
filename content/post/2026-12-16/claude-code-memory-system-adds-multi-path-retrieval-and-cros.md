---
title: "Claude Code memory system adds multi-path retrieval and cross-agent support"
slug: "claude-code-memory-system-adds-multi-path-retrieval-and-cross-agent-support"
description: "A new development for Claude Code introduces a unified memory system that allows facts to be stored locally on a laptop and recalled by autonomous agents on servers. The system supports cross-session..."
date: 2026-12-16T22:11:09+05:30
tags: [Claude, AIagents, LongMemEval, Postgres, AItools]
categories: ["AI", "AI Agents", "Machine Learning", "Developer Tools", "Data Management"]
image: "https://avatars.githubusercontent.com/u/267124943?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Claude Code memory system adds multi-path retrieval and cross-agent support

## 🔍 Overview
A new development for Claude Code introduces a unified memory system that allows facts to be stored locally on a laptop and recalled by autonomous agents on servers. The system supports cross-session briefings and maintains immutable history for events, while facts are upserted by key, allowing new information to supersede old entries.

## 🧩 How it works
All memory data is stored in a single Postgres database, utilizing pgvector with HNSW for semantic vector search alongside structured tables for queries, entities, and full-text search. This setup enables both semantic similarity searches and specific key-based lookups from the same system.

The retrieval process runs up to three paths in parallel, fusing results using weighted Reciprocal Rank Fusion:
- **Vector search:** Uses cosine similarity via pgvector (HNSW), with iterative index scans on pgvector 0.8+ to maintain recall on tenant-scoped queries.
- **Full-text search:** Utilizes Postgres tsvector with `websearch_to_tsquery` and `ts_rank_cd`, featuring an opt-in accent-folding configuration for mixed-language corpora.
- **Entity graph:** An opt-in feature that expands queries one hop over the co-occurrence graph to pull in associatively-related memories.

An optional cross-encoder reranker re-scores the fused pool by reading the query and document together. It works with any TEI, Infinity, vLLM, Jina, or Cohere-style `/rerank` endpoint and degrades gracefully to fused order on outage. Final ranking blends the fused RRF signal with vector similarity or rerank scores, weighting confidence decay, access frequency, temporal proximity, and importance.

## ⚙️ Key details
- **Cross-agent briefings:** Returns updates from all other agents in response to "What happened since I was last here?".
- **Cross-agent corroboration:** Records independently stored facts as observations rather than dropping them as duplicates.
- **Credential scrubbing:** Automatically redacts API keys, JWTs, passwords, and cloud/service tokens before storage.
- **Entity extraction:** Uses regex and an alias cache at write time.
- **LLM consolidation:** A periodic background process merges duplicates, resolves contradictions, and discovers connections.

## 📊 Performance
The system achieved 98.4% retrieval accuracy on LongMemEval. When evaluated using GPT-4o for answering from retrieved context, the system scored 76.0% QA accuracy, outperforming a full-context GPT-4o baseline of 72.4% that relied on the entire history in the prompt without retrieval.

#Claude #AIagents #LongMemEval #Postgres #AItools

---

*Source: [ZenSystemAI/Zengram](https://github.com/ZenSystemAI/Zengram)*
