---
title: "New Dataset for Evaluating Coding Agent Memory Tools"
slug: "new-dataset-for-evaluating-coding-agent-memory-tools"
description: "The Hugging Face team has introduced recall-eval, a new dataset designed to evaluate memory tools for coding agents. This dataset addresses the limitations of existing tools like LongMemEval, which..."
date: 2026-12-09T22:09:01+05:30
tags: [CodingAgents, MemoryTools, AIAgents, HuggingFace, Dataset]
categories: ["AI", "Machine Learning", "AI Agents", "Natural Language Processing", "Data Science"]
image: "https://huggingface.co/blog/assets/recall-eval/thumbnail.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# New Dataset for Evaluating Coding Agent Memory Tools

The Hugging Face team has introduced recall-eval, a new dataset designed to evaluate memory tools for coding agents. This dataset addresses the limitations of existing tools like LongMemEval, which are not well-suited for coding agents due to their focus on chat histories.

## 🔍 Overview
- Recall-eval is a dataset for measuring how well memory tools find answers in real coding-agent transcripts.
- It includes standard session traces in Parquet, message-level ground truth, a zero-dependency scorer, and a baseline memory tool.
- The dataset holds 676 questions across six sets in English, Chinese, and Portuguese.

## 🧩 How it works
- The dataset includes traces for funes-memory, thomasmustier-pi-sessions, swe-chat (Chinese and Portuguese), and sharegpt (English and Chinese).
- Each question asks about one thing from past work, categorized as a decision, investigation, or verdict.
- Evaluating a memory tool on a set involves ingesting exact transcripts, asking each question once, mapping returned hits to messages, and scoring the file with score.py.
- The scorer reports hit@1, hit@5, MRR, and median reply size.

## ⚙️ Key details
- The dataset includes 676 questions across six sets.
- The traces for funes-memory, sharegpt, and swe-chat are shipped directly in the repository as Parquet files.
- The scorer uses only Python's standard library.
- The baseline memory tool uses BM25 and reranks the top 30 messages using the BAAI/bge-reranker-v2-m3 cross-encoder.

## 🚀 Availability
- The recall-eval dataset is available on the Hugging Face Hub.
- The dataset includes standard session traces in Parquet, message-level ground truth, a zero-dependency scorer, and a baseline memory tool.

## 💡 Why it matters
- Recall-eval provides a standardized way to evaluate memory tools for coding agents.
- It addresses the limitations of existing tools like LongMemEval, which are not well-suited for coding agents.
- The dataset includes traces in multiple languages, making it more comprehensive and versatile.

![figure](https://huggingface.co/blog/assets/agent-evals-on-the-hub/thumbnail.png)

![figure](https://huggingface.co/blog/assets/agentic-evals/thumbnail.png)

#CodingAgents #MemoryTools #AIAgents #HuggingFace #Dataset

---

*Source: [Can Your Agent's Memory Find the Answer? Introducing recall-eval](https://huggingface.co/blog/recall-eval)*
