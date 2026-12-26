---
title: "Wuhan Institute of Technology AI Assistant Adds RAG, Agent Tools, and Local Models"
slug: "wuhan-institute-of-technology-ai-assistant-adds-rag-agent-tools-and-local-models"
description: "武理小精灵 (Wuhan Institute of Technology AI Assistant) has updated its feature set, integrating a comprehensive Retrieval-Augmented Generation (RAG) pipeline, automated intent routing, and a structured..."
date: 2026-12-26T06:07:12+05:30
tags: [RAG, AIAssistant, WuhanInstituteOfTechnology, LLMOps, VectorSearch]
categories: ["AI", "AI Agents", "Retrieval-Augmented Generation", "Natural Language Processing", "Software Development"]
image: "https://avatars.githubusercontent.com/u/226073782?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Wuhan Institute of Technology AI Assistant Adds RAG, Agent Tools, and Local Models

武理小精灵 (Wuhan Institute of Technology AI Assistant) has updated its feature set, integrating a comprehensive Retrieval-Augmented Generation (RAG) pipeline, automated intent routing, and a structured decision-making model into a campus-specific AI interface.

## 🛠️ Core Capabilities
The assistant is designed for the Wuhan Institute of Technology campus. Key functional updates include:

*   **Automatic Intent Routing**: The backend automatically classifies incoming messages into `chat`, `rag`, or `agent` modes. By default, LLM intent classification is disabled to minimize latency; the system prioritizes high-confidence rules and falls back to standard chat if RAG rules are not met.
*   **Structured Decision Model**: Integration of the JEV `NeoHorse-Jev-4B` model allows for automated routing decisions. It operates in `shadow`, `canary`, and `enforce` modes and exposes a `POST /api/decision` endpoint for general structured decisions, supporting `state` and `questions` with probability and single-choice outputs.
*   **RAG Knowledge Base**: Supports document upload, batch entry, two-level classification, re-indexing, and source citation. An incremental re-indexing mechanism uses content hashes to reuse existing vectors for unchanged text, calculating only new or modified chunks.
*   **Campus Wiki**: A public-facing reading view (`/wiki`) for knowledge base documents. By default, documents are not published; administrators must manually approve each entry. Fictional demo content is prohibited from being published according to governance rules.

## ⚙️ Technical Architecture
The system employs a hybrid data and model architecture to balance performance and privacy:

| Component | Technology / Detail |
| :--- | :--- |
| **Vector Database** | Qdrant (exclusive vector backend) |
| **Relational Database** | MySQL (default) for users, sessions, tasks, and metadata; SQLite fallback available via `DATABASE_BACKEND=sqlite` |
| **Embedding & Reranker** | Local ONNX BGE models (offline loading, optional int8 quantization) |
| **Authentication** | httpOnly JWT Cookies for registration, login, and password management |
| **Deployment** | Docker multi-stage builds, Docker Compose, GitHub Actions |

*   **Zero-Model RAG Loop**: Aside from the final generation step, the RAG pipeline makes zero model API calls, relying on local ONNX models for embedding and re-ranking.
*   **Semantic Caching**: After a precise cache miss, queries with a cosine similarity of ≥0.95 to existing queries reuse the retrieval candidate pool, reducing vector database round trips by default (configurable via `RAG_SEMANTIC_CACHE_ENABLED`).

## 🔍 Evaluation and Quality Control
Official evaluations on a 32-question full-coverage dataset demonstrate high retrieval accuracy using a weighted fusion and MMR strategy:
*   **Recall**: 97.4%
*   **MRR**: 0.977
*   **nDCG@5**: 0.970
*   **Hit Rate**: 100%

Ablation studies on fusion strategies revealed that Reciprocal Rank Fusion (RRF) with k=10 performed statistically similarly to weighted fusion, while RRF with k=60 caused significant degradation (Recall 74.5%) due to over-compression of rank differences. MMR required a fix to prevent relevant parent segments from being excluded by diversity sorting; post-fix, MMR and MMR-disabled modes both achieved 97.4% Recall.

## 🎙️ Interaction and Frontend Features
*   **Streaming Responses**: Utilizes Fetch and ReadableStream with Server-Sent Events (SSE). Production testing indicates a first packet (retrieval event) latency of approximately 130ms.
*   **Multimodal Input**: Supports images, PDFs, DOCX, PPTX, TXT, and Markdown. Scanned images and photos support visual OCR.
*   **Voice Interaction**: Real-time transcription via Web Speech API (if supported) and text-to-speech via StepFun TTS, allowing for line-by-line reading and automatic readouts.
*   **Session Management**: Users can create, switch, rename, delete, retry, fork, and favorite conversations, all persisted on the backend.
*   **Sharing**: Logged-in users can generate read-only share snapshots accessible at `/share/:code` without authentication.

## 🔒 Privacy and Data Governance
*   **Data Retention**: Background tasks periodically purge expired data. RunEvent replay logs are retained for 30 days by default, while sharing snapshots and sessions are indefinite unless site compliance requirements dictate otherwise.
*   **Scope Limitation**: The current repository does not include tools for querying academic records, class schedules, or exam arrangements. The account system uses project-specific registration and login.
*   **Content Labeling**: The `ragdata/` folder contains 14 documents explicitly labeled as `source: 模拟数据（演示用）` (simulated data for demo purposes), which are fictional and not from official university channels.

#RAG #AIAssistant #WuhanInstituteOfTechnology #LLMOps #VectorSearch

---

*Source: [L123121/Vue3_WUT_RAG](https://github.com/L123121/Vue3_WUT_RAG)*
