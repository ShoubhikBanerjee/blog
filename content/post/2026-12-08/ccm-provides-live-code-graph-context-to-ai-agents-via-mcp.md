---
title: "CCM Provides Live Code Graph Context to AI Agents via MCP"
slug: "ccm-provides-live-code-graph-context-to-ai-agents-via-mcp"
description: "CCM (Context Code Manager) parses software projects to maintain a live call and import graph, serving this context to AI coding agents like Claude Code, Codex, and Cursor through the Model Context..."
date: 2026-12-08T18:10:43+05:30
tags: [AICoding, MCP, Context, CodeGraphs, CCM]
categories: ["AI", "AI Agents", "Developer Tools", "Software Engineering", "LLM Context"]
image: "https://avatars.githubusercontent.com/u/45736551?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# CCM Provides Live Code Graph Context to AI Agents via MCP

CCM (Context Code Manager) parses software projects to maintain a live call and import graph, serving this context to AI coding agents like Claude Code, Codex, and Cursor through the Model Context Protocol (MCP).

## 🔍 Overview

CCM is a Rust-powered, single-binary CLI and MCP server designed to keep code graphs current while developers edit. It parses projects using tree-sitter across 13 languages, maintaining a call and import graph plus an optional semantic index on disk. The system supports two-pass indexing to link function definitions to call sites and uses incremental refreshing to re-index only added, modified, renamed, or deleted files after the initial run.

## 🧩 How it works

The system builds a new index generation for each update, activating it atomically so that a failed or interrupted re-index never replaces the last good graph. Query responses begin by stating the index state, such as `fresh`, `stale · …` while a registered change is pending, or `auto-refresh off · indexed Xs ago`.

* **Python:** Calls and name usages (arguments, attribute access, type hints) are read from the syntax tree and resolved through file imports, `self`/`cls`/`super()`, and class names. Unknown receiver types report a call to at most five same-named definitions as *possible*.
* **Rust:** Resolution follows `use` paths, including `crate`, `self`, `super`, and workspace crates named in `Cargo.toml`. It covers inline and file modules, `impl` blocks, traits, and calls inside macro arguments. Unknown method receivers are reported as *possible* calls to at most five methods.
* **Other Languages:** For the remaining 11 languages, call edges are matched by name and labelled as inferred. A call binds to a definition in the same file first; otherwise, it binds to the only definition elsewhere. Multiple same-file definitions produce ambiguous edges, while names defined in several other files produce no edge.

## ⚙️ Key details

| Feature | Details |
| :--- | :--- |
| Freshness | A file watcher applies changes to the in-memory index. On Django 5.1, a saved change appears in graph results after a median of about 0.6 seconds (release build, embedder off). |
| Reliability | Each index is built as a new generation and activated atomically. A failed run leaves the previous graph serving. |
| Transparency | With auto-refresh off, responses explicitly state `auto-refresh off · indexed Xs ago`. |
| Efficiency | In an LLM-free benchmark of 24 fixed questions on Flask and Django, 0.4.0 tools answered with 74% fewer response bytes and a third fewer calls than 0.3 tools. |

A pre-registered L1 freshness benchmark involving one-function edits in Flask 3.0.3 and Django 5.1 showed that every graph answer from 0.25 seconds after a save matched the edit. In the sub-250 millisecond window before the watcher applies the event, 6 of 126 probes returned the pre-edit answer still labeled `fresh`, and 4 more returned a partial or empty answer.

## 💡 Why it matters

The tool aims to reduce the "context gap" for agents. A 2026-10-02 Claude Code pilot on three small/medium tasks showed that the agent never called CCM, and merely exposing it increased input tokens. In response, active development is moving tool selection into a new one-call `context` entry point. This change has not yet been shown to reduce end-to-end agent tokens, and the pilot's negative result remains published. CCM makes no claim of being fresher or more accurate than other MCP servers that build code graphs until comparisons are measured.

#AICoding #MCP #Context #CodeGraphs #CCM

---

*Source: [senoldogann/LLM-Context-Manager](https://github.com/senoldogann/LLM-Context-Manager)*
