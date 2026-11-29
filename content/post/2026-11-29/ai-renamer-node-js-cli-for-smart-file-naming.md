---
title: "AI Renamer: Node.js CLI for smart file naming"
slug: "ai-renamer-node-js-cli-for-smart-file-naming"
description: "AI Renamer is a new Node.js command-line interface that renames files based on their internal content. The tool processes various media and document types by asking an AI model to generate..."
date: 2026-11-29T22:08:58+05:30
tags: [NodeJS, CLI, FileManagement, Ollama, Automation]
categories: ["AI", "Developer Tools", "AI Automation", "Command Line Interface"]
image: "https://avatars.githubusercontent.com/u/651938?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# AI Renamer: Node.js CLI for smart file naming

AI Renamer is a new Node.js command-line interface that renames files based on their internal content. The tool processes various media and document types by asking an AI model to generate appropriate names.

## 🔍 Overview
The software supports a wide range of file types, including:
- Images
- Videos
- Audio files
- PDFs
- Office documents
- Ebooks
- Emails
- Code and text files

Hidden files and folders, such as `.git`, are automatically skipped during the renaming process.

## 🧩 How it works
The tool extracts specific metadata and content from files to provide context to the AI model:

| File Type | Data Sent to AI |
| :--- | :--- |
| Images | A smaller version of the picture, preview inside file, or grid of frames; date, camera, and lens (location is never sent) |
| Videos | What is said in the first minute, tags (title, artist), and length |
| Audio | Tags like title and artist, and the length of the file |
| PDFs/Ebooks | Title and text, or a picture of the first page for scans |
| Emails | Subject, people, date, and text |
| Code/Text | The start of the text |

## ⚙️ Key details
**Model Providers**
The tool works with several AI backends:
- **Local Models**: Ollama and LM Studio.
- **Cloud/API**: OpenAI, OpenRouter, Google AI Studio, or any OpenAI-compatible server (e.g., LiteLLM, Groq).

**Requirements**
- Version 2 requires Node.js 22.13 or newer (`node -v` to check).
- Renaming videos and audio files requires `ffmpeg`. The provided Docker image includes `ffmpeg`.
- An API key is required for OpenAI, OpenRouter, or Google AI Studio.

**Safety and Control**
- `--dry-run`: Shows new names without renaming anything.
- `--confirm`: Prompts for user approval (y/n/a/q) before each rename.
- Dry runs save suggested names to `~/.ai-renamer/plans`.
- `--apply`: Renames files to previously suggested names without querying the AI again.
- All runs log old and new names to a CSV file in `~/.ai-renamer/logs`.

**Model Selection**
- Users can pick a vision model (such as `gemma3`, `qwen2.5vl`, or `llava`) to rename images and videos.
- By default, the tool picks a available vision model if `--model` is not specified.

## 🐳 Docker Usage
For Docker users:
- Mount the target folder at `/files`.
- Store settings and logs in a volume to ensure `--undo` and saved settings persist across runs.
- **Ollama**: It is the default provider. On Linux, add `--add-host=host.docker.internal:host-gateway` to reach the host's Ollama instance.
- **LM Studio**: Add `--provider=lm-studio --base-url=http://host.docker.internal:1234`. Ensure the LM Studio server is running in its Developer tab.

#NodeJS #CLI #FileManagement #Ollama #Automation

---

*Source: [ozgrozer/ai-renamer](https://github.com/ozgrozer/ai-renamer)*
