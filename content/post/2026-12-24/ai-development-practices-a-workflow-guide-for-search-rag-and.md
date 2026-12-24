---
title: "AI Development Practices: A Workflow Guide for Search, RAG, and Evaluation Tools"
slug: "ai-development-practices-a-workflow-guide-for-search-rag-and-evaluation-tools"
description: "The provided evidence outlines established workflows for legal paralegals and machine learning engineers utilizing a suite of AI and data tools, including Haystack AI, Llamaindex, Ragas, Deepeval,..."
date: 2026-12-24T22:10:46+05:30
tags: [AItools, RAG, VectorDatabases, LLMevaluation, DevOps, Python]
categories: ["AI", "Artificial Intelligence", "Data Engineering", "Search", "Software Development"]
image: "https://avatars.githubusercontent.com/u/371970163?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# AI Development Practices: A Workflow Guide for Search, RAG, and Evaluation Tools

The provided evidence outlines established workflows for legal paralegals and machine learning engineers utilizing a suite of AI and data tools, including Haystack AI, Llamaindex, Ragas, Deepeval, Trulens, and Weaviate. These practices focus on document retrieval, retrieval-augmented generation (RAG) pipeline development, and LLM evaluation within specific operational environments.

## 📂 Haystack AI: Desktop Document Search
Haystack AI is a desktop search tool that indexes local documents and email to answer plain-language queries. A litigation paralegal at a small firm uses the tool to track contracts, client emails, and scanned filings across shared drives and a crowded Outlook mailbox. 

*   **Query Workflow**: Most mornings begin with a plain-language query, such as "lease amendment from the Holloway matter signed last spring," which ranks the contract, covering email, and scanned exhibits in a single list.
*   **Scope Management**: The user creates a saved search scope for the matter, pointing the tool at the client folder on the shared drive and matching Outlook folders to set date ranges. This ensures later queries remain within that scope and do not drift into other clients' files.
*   **Refinement and Export**: Users narrow results in the results pane using filter chips for file type or sender and utilize a preview panel to check context. Relying documents are pinned to a working set, then exported as a folder with a short results list attached, preserving file paths and match snippets for attorney verification. Pinned items survive across sessions.

## 🧩 Llamaindex: RAG Pipeline Development
Llamaindex is used by backend engineers to build retrieval pipelines that answer questions with citations from messy internal PDFs and wikis. The workflow emphasizes iteration on retrieval quality.

*   **Initial Indexing**: Engineers begin with `SimpleDirectoryReader` on a small sample of the corpus (ten or twenty files) to build a `VectorStoreIndex` before adding complex components.
*   **Tuning**: The query engine abstractions allow testing a sub-question query engine versus a plain vector one without rewriting the pipeline. Engineers swap retrievers, try `SentenceWindowNodeParser` against plain chunking, and compare answers side by side.
*   **Persistence and Configuration**: Pipelines are wrapped in a small service with the index persisted to disk or a vector store. The `ResponseSynthesizer` is configured explicitly to maintain stable citation formats, and chunk size, overlap, and top-k values are documented for future reference.
*   **Metadata**: Metadata filtering is adopted on day one by tagging documents with source and date during ingestion to avoid the pain of retrofitting filters later.

## 📊 Ragas: Evaluation Framework
Ragas is an evaluation framework for LLM applications that scores retrieval and generation quality against test datasets. ML engineers use it to determine whether a day's work involves debugging or shipping.

*   **Dataset Construction**: Engineers build a JSONL of question, ground truth, and retrieved contexts from real support tickets, loading it with `SingleTurnSample`. Datasets are kept under fifty rows to ensure reliability.
*   **Scoring Process**: The `evaluate()` function is used to run regressions. Engineers pull per-metric breakdowns, checking faithfulness and answer relevancy first, and only then read context precision if issues arise.
*   **Regression Management**: The dataset is checked into git and never edited during a scoring run to ensure meaningful comparisons. Engineers attach per-sample rows to pull requests so reviewers can see specific regressed answers, focusing on individual bad examples rather than averages.

## ⚙️ Deepeval: Testing and Grading
Deepeval is an open-source Python library used to score responses with tests and grading rubrics. ML engineers use it to run regression suites before each release.

*   **Test Execution**: The `evaluate()` call takes a list of test cases and applies metrics like `GEval` with a custom rubric, printing a pass/fail report. `LLMTestCase` entries include input, actual output, and expected output.
*   **Development Loop**: During prompt iteration, engineers use `assert_test` inside pytest to show failures inline with stack traces. Once logic settles, cases are promoted to the full `evaluate()` batch, keeping the fast pytest loop separate from the slow batch loop.
*   **Metric Definition**: `GEval` metrics are defined using `evaluation_steps` drafted in plain language to avoid unscoreable metrics. Results are exported to a dataframe, and the trimmed table of failing cases, including the reasoning behind `GEval` scores, is attached to pull requests.

## 🔍 Trulens: LLM Observability
Trulens is an LLM observability and evaluation library for Python applications, supporting tracing, feedback function scoring, and dashboard monitoring. It is used on Windows 11 workstations to review LLM traces.

*   **Instrumentation**: Engineers wrap app entry points in `TruSession` and `TruChain`, and use `TruRecorder` with feedback functions from the `trulens_eval` library.
*   **Workflow**: Engineers check the local dashboard to open records that scored low on relevance, grading, or groundedness before touching prompts or retrievers. The record view is used to compare single chain inputs and outputs with earlier runs.
*   **Feedback Strategy**: A single groundedness score over a full week of traces is prioritized for consistency over a dozen uncorrelated metrics. Custom scorers are written late, and trace depth is trimmed for readability. Exported app records and feedback distributions are attached to review notes.

## 🗄️ Weaviate: Vector Database
Weaviate is an open-source vector database for semantic and hybrid search, supporting self-hosted deployment on Windows. Backend engineers in legal-tech use it to index contract clauses and case summaries.

*   **Setup and Schema**: A fresh Docker container is used on the Windows machine, with schema files pushed through the REST API. Collections are defined by hand rather than using auto-schema to save debugging time. A small seed dataset validates the schema before bulk import.
*   **Search and Management**: The Weaviate console is used for collection stats and test queries, relying on `nearVector` and hybrid searches. When queries return odd neighbors, the batch delete endpoint clears a collection for re-import. Saved hybrid queries are exported for client teams.
*   **Best Practices**: The vectorizer module config is set explicitly in the schema on day one to prevent silent re-vectorization after module switches. A locked-in schema with named vector spaces makes later changes cheaper.

#AItools #RAG #VectorDatabases #LLMevaluation #DevOps #Python

---

*Source: [jyotisidorov/haystack-ai](https://github.com/jyotisidorov/haystack-ai)*
*Source: [Andrea-ellis1991/llamaindex](https://github.com/Andrea-ellis1991/llamaindex)*
*Source: [Johngoel2000/ragas](https://github.com/Johngoel2000/ragas)*
*Source: [owllogiclong07/deepeval](https://github.com/owllogiclong07/deepeval)*
*Source: [kofingo6701/trulens](https://github.com/kofingo6701/trulens)*
*Source: [Hemantdong9179/weaviate](https://github.com/Hemantdong9179/weaviate)*
