---
title: "Langfuse launches Model Context Protocol server for AI agent debugging"
slug: "langfuse-launches-model-context-protocol-server-for-ai-agent-debugging"
description: "Langfuse released a Model Context Protocol (MCP) server that lets AI agents query Langfuse trace data for enhanced debugging and observability."
date: 2026-12-26T18:06:42+05:30
tags: [Langfuse, MCP, AIdebugging, Observability, DeveloperTools]
categories: ["AI", "Machine Learning", "AI Agents", "Observability", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/16213?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Langfuse launches Model Context Protocol server for AI agent debugging

Langfuse released a Model Context Protocol (MCP) server that lets AI agents query Langfuse trace data for enhanced debugging and observability.

## 🔍 Overview
- A Model Context Protocol (MCP) server for Langfuse.
- Provides a local MCP server and a first‑party Langfuse skill for Claude Code and Codex.
- Enables AI agents to retrieve debug traces, sessions, and exceptions from Claude Code, Codex, Cursor, or any MCP client.
- Official hosted MCP gives zero‑install access to the broader Langfuse API (score writes, comments, models, media).

## 🧩 How it works
- Install with `uvx langfuse-mcp` and configure Langfuse API keys from Langfuse Cloud → Settings → API Keys.
- Requires `uv` (for `uvx`) and Python 3.10 or newer; CI verifies Python 3.10‑3.14.
- For self‑hosted instances, set `LANGFUSE_HOST` to the instance URL.
- Pin a CI‑verified interpreter with `--python 3.14` before `langfuse-mcp` if needed.
- Restart the CLI, then verify the server with `/mcp` (Claude Code) or `codex mcp list` (Codex).
- The shipped Langfuse skill gives agents concrete playbooks for trace debugging, exception triage, latency analysis, prompt management, and dataset work.

## ⚙️ Key details
- First‑class traces, sessions, and exceptions are available locally.
- Route‑decision tools and compact/file‑dump output are included.
- Exception tools detect errors only when the observation level equals `"ERROR"` (a non‑empty `status_message` alone does not count).
- `find_exceptions` returns `{group, count, observation_id, trace_id}` for the top 50 groups.
- Each group includes a representative observation/trace ID; `find_exceptions_in_file` yields full error records.
- Error counts describe error‑level observations, not individual exception events; `get_error_count.exception_count` matches `find_exceptions.metadata.observation_count` (including groups beyond the top 50).
- Exception details are taken from recorded metadata (`exception.type`, `exception.message`, `exception.stacktrace`) either at the top level or under `metadata.attributes`; missing values are `null`.
- Results represent ongoing data, not a point‑in‑time snapshot.

| Attribute | Description |
|---|---|
| group | Identifier for a set of similar error observations |
| count | Number of error‑level observations in the group |
| observation_id | Representative observation ID for the group |
| trace_id | Trace ID associated with the representative observation |

## 🚀 Availability
- Quick‑Start command: `uvx langfuse-mcp` plus Langfuse API keys.
- Supports Claude Code, Codex, Cursor, and Docker environments.
- Hosted MCP offers zero‑install access to the full API; local MCP provides a self‑hosted option.

## 💡 Why it matters
- Gives AI agents a reliable source of observability data for debugging complex workflows.
- Enables systematic exception triage and latency analysis directly from Langfuse traces.
- Provides reusable playbooks that reduce manual effort when agents need to interact with trace data.

#Langfuse #MCP #AIdebugging #Observability #DeveloperTools

---

*Source: [avivsinai/langfuse-mcp](https://github.com/avivsinai/langfuse-mcp)*
