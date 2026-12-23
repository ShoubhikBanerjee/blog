---
title: "YourMemory introduces agentic AI memory using Ebbinghaus forgetting curve decay"
slug: "yourmemory-introduces-agentic-ai-memory-using-ebbinghaus-forgetting-curve-decay"
description: "YourMemory is a persistent, self-improving memory system for AI agents built on the science of how humans remember. Unlike traditional database approaches, it operates like a brain where memories age..."
date: 2026-12-23T22:07:08+05:30
tags: [AIagents, YourMemory, AgenticAI, MemoryManagement, LLMTools]
categories: ["AI", "AI Agents", "Machine Learning", "Data Management", "Development Tools"]
image: "https://avatars.githubusercontent.com/u/51364546?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# YourMemory introduces agentic AI memory using Ebbinghaus forgetting curve decay

## 🧩 How it works
YourMemory is a persistent, self-improving memory system for AI agents built on the science of how humans remember. Unlike traditional database approaches, it operates like a brain where memories age on an Ebbinghaus forgetting curve. When enough related facts accumulate, they are compressed into a clean summary while the originals are archived. Memories link by shared people, places, and concepts, which helps recall surface relevant information even if it was not explicitly requested. Additionally, when the context window compacts, the system hands the working context back, preventing the need to re-read files to determine current status.

## ⚙️ Key details
- **Security and Logging**: Every read, write, and delete operation is logged in a hash-chained ledger.
- **Shared Memory**: Supports role-based shared memory, allowing a team's agents to draw on the same institutional knowledge while keeping private memories separate.
- **Data Rights**: Offers one-command export for right to access and purge for right-to-forget, alongside SOC 2-aligned controls.
- **Storage**: Uses DuckDB by default for zero setup, with support for Postgres and pgvector for teams.
- **Compatibility**: Works with Claude, Cursor, Cline, Windsurf, or any MCP client.
- **Privacy**: Runs entirely on the user's machine without requiring an API key, ensuring no data leaves the system.

## 📊 Performance
On the LoCoMo benchmark, which is described as the hardest standard benchmark for long-term memory with questions buried in ~53 sessions, YourMemory achieved the following results:

| Metric | Result |
| :--- | :--- |
| Recall@5 (any gold session in top-5) | 89.4% |
| Recall-all@5 (all gold sessions in top-5) | 84.8% |
| nDCG@5 (ranking quality) | 87.4% |
| Recall@5 LoCoMo-10 | 59 |

YourMemory recorded 59 on Recall@5 LoCoMo-10, which is a 16-percentage-point improvement over Mem0. In this specific comparison, YourMemory also outperformed Zep Cloud (28) and Supermemory (31). The benchmark code is available in the repo, and results are independently reproducible across three external datasets.

## 🚀 Availability
Installation requires only one command. The system is designed to function without external dependencies that compromise local data integrity.

#AIagents #YourMemory #AgenticAI #MemoryManagement #LLMTools

---

*Source: [sachitrafa/YourMemory](https://github.com/sachitrafa/YourMemory)*
