---
title: "Markdownify v2.0 MCP Server Converts Files and Repos to Markdown"
slug: "markdownify-v2-0-mcp-server-converts-files-and-repos-to-markdown"
description: "Markdownify is a stateless Model Context Protocol (MCP) server and standalone local CLI that converts local files, web URLs, and public Git repositories to Markdown. Version 2.0 introduces a..."
date: 2026-12-05T22:07:35+05:30
tags: [MCP, Markdownify, AITools, DeveloperTools, Nodejs]
categories: ["AI", "AI Agents", "Developer Tools", "Data Processing", "Open Source"]
image: "https://avatars.githubusercontent.com/u/10032979?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Markdownify v2.0 MCP Server Converts Files and Repos to Markdown

Markdownify is a stateless Model Context Protocol (MCP) server and standalone local CLI that converts local files, web URLs, and public Git repositories to Markdown. Version 2.0 introduces a simplified 4-tool `compact` toolset by default, along with strict security validations for local file access in HTTP modes.

## 🧩 Supported Inputs and Conversions
The tool supports a wide range of data sources, converting them into Markdown or extracting metadata and transcripts:
* **Documents:** PDF, DOCX, XLSX, PPTX.
* **Images:** EXIF and metadata extraction without relying on external vision LLMs.
* **Audio:** Speech transcription via `markitdown[all]`, which requires network-based speech recognition.
* **Web Content:** General webpages and hosted documents.
* **YouTube:** Video transcripts.
* **Search Engines:** Bing search results.
* **Git Repositories:** Public repositories converted via Repomix, supporting `http(s)` URLs or GitHub `owner/repo` shorthand with SSRF-validated proxy-pinned connections, optional branch/tag/commit specifications, and Tree-sitter `--compress`.
* **Existing Markdown:** Retrieves `.md` or `.markdown` files (case-insensitive) as verbatim UTF-8 with resolved `realpath`.

## ⚙️ Key Architectural Details
The v2.0 release focuses on strict schema adherence and security constraints:
* **Toolsets:** Defaults to the 4-tool `compact` surface (`convert-web-url`, `convert-local-file`, `convert-git-repo`, `get-markdown-file`). Users can opt into the 11-tool `classic` surface using `--toolset=classic` or `MCP_TOOLSET=classic` to restore v1 tool names.
* **Schemas:** Features complete explicit `ToolAnnotations`, top-level `Tool.title`, server `instructions`, `Implementation` metadata, and static `cacheHints`. It uses a Gemini-safe flat JSON Schema `inputSchema` with strict per-tool runtime argument validation.
* **Outputs:** Provides typed `outputSchema` and `structuredContent` alongside backwards-compatible `content` text blocks, which remain untruncated and are omitted when `isError: true`.
* **Security:** Fails closed on local file tools in HTTP mode unless `MD_ALLOWED_PATHS` or `--allow-unrestricted-paths` is set. It requires absolute or `~/` file paths and strictly rejects unknown or cross-tool argument keys.
* **CLI Behavior:** Prints verbatim untruncated Markdown to stdout (exit 0), or a single JSON line when `--json` is passed. Errors output a single concise line to stderr with empty stdout and exit 1.

## 🚀 System Requirements and Installation
The project targets specific language and tooling environments:
* **Node.js:** Requires Node.js 22 or later (also used by Repomix).
* **Python:** Requires `uv` on PATH with Python 3.11–3.14. `uv` can install Python automatically if needed, but Python 3.15 is not supported.
* **Installation Process:** Preinstall scripts run `uv sync --locked --extra all --no-dev` to provision the `.venv` with MarkItDown's full feature set at the exact versions defined in `uv.lock`. If lifecycle scripts are disabled, `node preinstall.js` must be run manually.
* **CLI Dependency:** The local CLI requires Bun in addition to Node.js 22+ and `uv`.

#MCP #Markdownify #AITools #DeveloperTools #Node.js

---

*Source: [zcaceres/markdownify-mcp](https://github.com/zcaceres/markdownify-mcp)*
