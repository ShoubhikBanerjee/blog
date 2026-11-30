---
title: "Co-do: Browser-based AI file manager with local execution"
slug: "co-do-browser-based-ai-file-manager-with-local-execution"
description: "Co-do is a new AI file manager that runs entirely within the browser, allowing agents to read, search, edit, and transform local files while keeping data private and under user control. The tool is..."
date: 2026-11-30T12:08:52+05:30
tags: [AIagents, WebAssembly, LocalFiles, BrowserTools, Privacy]
categories: ["AI", "AI Agents", "Web Development", "Data Privacy", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/45510?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Co-do: Browser-based AI file manager with local execution

Co-do is a new AI file manager that runs entirely within the browser, allowing agents to read, search, edit, and transform local files while keeping data private and under user control. The tool is hosted on Cloudflare Workers and functions as an installable Progressive Web App with offline support.

## 🔍 Overview
The application connects directly to a user’s local folder and a selected AI provider. It supports a "bring your own model" approach, compatible with:
- Anthropic
- OpenAI
- Google
- OpenRouter
- Local endpoints (Ollama, LM Studio)
- Cloudflare AI Gateway
- Self-hosted proxies or any OpenAI-compatible endpoint

Users can configure multiple providers and switch between them seamlessly, including using custom API base URLs and model IDs. AI responses stream in real-time as they are generated.

## 🧩 How it Works
Co-do operates via the File System Access API, allowing native browser integration with the local file system. Key operational features include:

- **Granular Permissions:** Users control which operations the AI can perform, setting permissions to "always allow," "ask," or "never allow."
- **Inline Diff Approval:** Actions such as `write_file`, `create_file`, and `edit_file` display a unified before/after diff within an "Ask Before Execute" dialog. This includes line numbers, addition/subtraction stats, and new-file badges. The diffs are rendered using DOM/`textContent` only (no `innerHTML`) and adhere to WCAG-AA color standards in both light and dark modes.
- **Local Folder Search:** An opt-in, 100% client-side semantic and keyword index of the opened folder is stored in IndexedDB. This is accessible via a Ctrl/⌘+K quick panel or as the permission-gated `search_folder_semantic` agent tool. The indexing uses deterministic hashed term frequency and trigram embeddings behind a pluggable provider, requiring zero uploads and no model downloads.

## ⚙️ Key Details
The platform utilizes several technical components to ensure security and functionality:

| Feature | Description |
| :--- | :--- |
| **WebAssembly Tools** | 41 sandboxed tools (text, data, crypto, code, compression, SQLite, media) running in isolated Web Workers. These can be chained using a Unix-style `pipe` tool. |
| **Custom WASI Tools** | Users can upload their own WASI tools as ZIP files. |
| **Media Processing** | A WebCodecs fast path handles common `ffmpeg` jobs (trim, remux, transcode, scale) for MP4, MOV, WebM, and MKV using hardware acceleration via `mediabunny`. Complex tasks fall back to the FFmpeg WASM core automatically. |
| **Security Model** | Files and API keys remain in the browser. The Content Security Policy (CSP) is locked to the active provider, and provider SDKs are code-split. A dynamic per-request CSP acts as a visual firewall, ensuring only the chosen AI provider is reachable. |
| **Conversations** | Supports multiple concurrent conversations with persistent history stored in IndexedDB. |

## 🚀 Availability
Co-do is currently live at co-do.xyz. To get started, users open the application in Chrome or Edge, add an API key or local endpoint, and select a folder to grant access. As an installable PWA, it supports offline capabilities.

#AIagents #WebAssembly #LocalFiles #BrowserTools #Privacy

---

*Source: [PaulKinlan/Co-do](https://github.com/PaulKinlan/Co-do)*
