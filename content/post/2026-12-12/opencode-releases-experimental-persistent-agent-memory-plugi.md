---
title: "OpenCode Releases Experimental Persistent Agent Memory Plugin Inspired by Letta"
slug: "opencode-releases-experimental-persistent-agent-memory-plugin-inspired-by-letta"
description: "OpenCode has introduced an experimental plugin that provides its agents with persistent, self-editable memory blocks. Inspired by Letta's shared memory blocks pattern, the plugin utilizes markdown..."
date: 2026-12-12T06:09:33+05:30
tags: [OpenCode, AIagents, Letta, LLM]
categories: ["AI", "AI Agents", "Software Development", "Machine Learning"]
image: "https://avatars.githubusercontent.com/u/19896267?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# OpenCode Releases Experimental Persistent Agent Memory Plugin Inspired by Letta

OpenCode has introduced an experimental plugin that provides its agents with persistent, self-editable memory blocks. Inspired by Letta's shared memory blocks pattern, the plugin utilizes markdown files on disk as a shared state that any OpenCode session can read and write, functioning as structured, harnessed extensions of OpenCode's existing AGENTS.md and instruction files.

## 🧩 How it works

The plugin gives the agent structured memory management capabilities:

* **Structure and Scoping:** It introduces scoped blocks with metadata and size limits, alongside prompting that encourages the agent to actively maintain its own memory.
* **Seeded Blocks:** On the first run, three blocks are seeded by default to act as starting points. Users can create custom blocks suited to their workflows, such as `debugging-notes`, `api-preferences`, and `learned-patterns`.
* **Memory Management Tools:** The plugin provides the agent with 5 tools for managing memory. Additionally, users can interact with the memory by editing the markdown files directly or by asking the agent to update its memory.
* **Context Snapshots:** Memory content is snapshotted when a session first accesses it. Edits made via tools are immediately available through `memory_get` and visible in tool results, while the injected snapshot remains byte-stable to support prompt caching. OpenCode's context compaction refreshes this snapshot from disk. These snapshots survive system restarts and are cleaned up automatically.

## ⚙️ Key details

The plugin includes several features for managing storage, privacy, and configuration:

* **Optional Journaling:** When the journal is enabled, the agent gets 3 additional tools. Journal entries are append-only markdown files with YAML frontmatter, stored in `~/.config/opencode/journal/`. Each entry records the corresponding project, model, provider, agent, and session.
* **Private Semantic Search:** Semantic search uses local embeddings powered by `all-MiniLM-L6-v2`, ensuring that no data leaves your machine.
* **Plugin Retrieval:** OpenCode fetches unpinned plugins from npm on each startup, while pinned versions are cached and require a manual version bump to update.
* **Global Configuration:** Global memory blocks can be disabled by setting `memory.disable_global` to true in `~/.config/opencode/agent-memory.json` (requires a restart to take effect). When disabled, only the project block is seeded, tools and instructions use project scope only, and global blocks are ignored without being deleted or modified. The optional journal remains shared and is controlled separately by `journal.enabled`.

#OpenCode #AIagents #Letta #LLM

---

*Source: [joshuadavidthomas/opencode-agent-memory](https://github.com/joshuadavidthomas/opencode-agent-memory)*
