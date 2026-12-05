---
title: "DeepRAG implements production-grade Agentic RAG with CRAG and hybrid retrieval"
slug: "deeprag-implements-production-grade-agentic-rag-with-crag-and-hybrid-retrieval"
description: "DeepRAG is a production-style Agentic RAG system that implements Corrective Retrieval-Augmented Generation (CRAG) as a LangGraph 1.x state machine. The system operates through a defined flow:..."
date: 2026-12-05T12:07:06+05:30
tags: [DeepRAG, AgenticRAG, CRAG, LangGraph, HybridRetrieval]
categories: ["AI", "AI Agents", "Retrieval-Augmented Generation", "Natural Language Processing", "Software Engineering"]
image: "https://avatars.githubusercontent.com/u/178989639?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# DeepRAG implements production-grade Agentic RAG with CRAG and hybrid retrieval

DeepRAG is a production-style Agentic RAG system that implements Corrective Retrieval-Augmented Generation (CRAG) as a LangGraph 1.x state machine. The system operates through a defined flow: retrieve, grade evidence, generate, and verify, with mechanisms for query-rewrite re-retrieval on evidence gaps and feedback-driven regeneration on answer defects.

## 🧩 How it works

- **State Machine Logic**: Built on LangGraph 1.x StateGraph, the system uses declarative routing to create a self-correcting state machine with the path: entry → pre_rewrite → retrieve → grade → generate → verify.
- **Corrective Mechanisms**: When evidence gaps occur, the system performs corrective query rewriting that carries failure reasons, tried evidence, and history. For answer defects, it triggers regeneration carrying verifier feedback.
- **Refusal Calibration**: A rerank score threshold (calibrated at 0.30 based on a bimodal distribution) short-circuits low-score evidence, blocking hallucination paths associated with "low-score evidence hard answers."

## ⚙️ Key details

- **Hybrid Retrieval Architecture**: Combines BGE-M3 dense vectors with Qdrant native BM25 sparse vectors, fused via weighted Reciprocal Rank Fusion (RRF). This is followed by Cross-Encoder reranking using BGE-Reranker-v2-M3.
- **Evaluation Rigor**: Uses an honest evaluation harness featuring a golden ablation baseline, an independent cross-family LLM judge, and an unanswerable negative set to measure honest-refusal rates.
- **Security and Isolation**: Enforces mandatory JWT authentication (failing fast if JWT_SECRET is missing) and implements multi-user KB isolation via owner_id. Unresolved kb_ids resolve server-side to "public + own private" to prevent cross-user retrieval.

| Component | Function |
| :--- | :--- |
| BGE-M3 + Qdrant BM25 | Hybrid sparse/dense retrieval fused with weighted RRF |
| BGE-Reranker-v2-M3 | Cross-Encoder reranking with endpoint degradation self-healing |
| PyMuPDF | Parent-child chunking (small-to-big) preserving page/paragraph blocks |
| FastAPI + SSE | Streaming agent node progress and token output |

## 🚀 Availability

- **Deployment**: Supports local development with `STORAGE_BACKEND=local` and `SEED_DEMO=true`, which automatically ingests 48 demo documents on first start.
- **Ingestion**: Features in-process async ingestion pipelines using OSS presigned direct uploads.
- **Modes**: Offers three operational modes: quick (ReAct tools), kb (CRAG retrieval loop), and agent (Planner multi-hop orchestration).

#DeepRAG #AgenticRAG #CRAG #LangGraph #HybridRetrieval

---

*Source: [wzxsdf/DeepRAG](https://github.com/wzxsdf/DeepRAG)*
