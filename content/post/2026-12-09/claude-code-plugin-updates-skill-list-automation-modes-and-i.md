---
title: "Claude Code plugin updates skill list, automation modes, and image generation integrations"
slug: "claude-code-plugin-updates-skill-list-automation-modes-and-image-generation-integrations"
description: "The main Claude Code plugin has updated its complete skill list and configuration options, introducing new automation workflows for code review and specific image generation capabilities via Google..."
date: 2026-12-09T22:09:01+05:30
tags: [ClaudeCode, OpenAICodex, Gemini, ImageGeneration, Automation]
categories: ["AI", "AI Agents", "Developer Tools", "Image Generation", "Automation"]
image: "https://avatars.githubusercontent.com/u/676637?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Claude Code plugin updates skill list, automation modes, and image generation integrations

The main Claude Code plugin has updated its complete skill list and configuration options, introducing new automation workflows for code review and specific image generation capabilities via Google Gemini and OpenAI models.

## 🔍 Overview
The plugin now supports a comprehensive set of skills including `brainstorming`, `codex-skill`, `deep-research`, `github-fix-issue`, `github-review-pr`, `gpt-image-skill`, `grill-me`, `handoff`, `nanobanana-skill`, `skill-creator`, `translate`, and `youtube-transcribe-skill`. Skills act as reusable capability modules that teach Claude to complete specific tasks. Users can invoke these skills manually via `/skill-name [arguments]` or have them trigger automatically based on context. Individual skills can also be installed on-demand using `npx skills`.

## 🧩 How it works
Configuration is managed through `settings.json` in the repository root, which serves as an author template. By default, this points to the `copilot-gateway` proxy at `http://localhost:4141`. Users can switch to other gateways like LiteLLM Proxy Server by modifying the `ANTHROPIC_BASE_URL` (e.g., to `http://localhost:4000`). The default operating mode is `acceptEdits`, which automatically accepts file edits but retains confirmation for commands.

For non-interactive automation, the plugin delegates coding, code review, and plan review to OpenAI Codex. This process uses a structured JSON output for findings and supports incremental session recovery via `resume --last`. The system offers multiple execution modes: read-only, workspace write, and full access. Notably, review results are presented without automatic code changes; if a Codex call fails, the system reports the error honestly rather than attempting to answer on its own. It defaults to models configured in `~/.codex/config.toml`.

## 📸 Image Generation Capabilities
The plugin integrates two distinct image generation workflows:

1. **Nano Banana Skill (Default)**: Routes unspecified image requests to Google Gemini API. It supports various aspect ratios (including 1:4, 4:1, 1:8, 8:1) and resolutions from 512 to 8K. Features include image editing, multi-reference synthesis, and multi-round editing via `--previous-id`. The latest update, Nano Banana 3, introduces transparent backgrounds, direct upscaling to 2K/4K/8K, editable layered SVGs, binary mask local editing, layer decomposition, video-to-image generation, and image search grounding. It supports multiple model variants, defaulting to `gemini-nano-banana-3` but remaining compatible with `gemini-nano-banana-2.1`, `gemini-3.1-flash-image`, `gemini-3-pro-image`, and `gemini-2.5-flash-image`.

2. **GPT Image Skill**: Triggered only when the user explicitly specifies OpenAI/GPT. It uses models like `gpt-image-2`, `gpt-image-1.5`, `gpt-image-1`, and `gpt-image-1-mini`. This skill allows editing with up to 3 reference images, supports transparent backgrounds, and offers multiple output formats (png, jpeg, webp).

## 📝 YouTube Transcription
The `youtube-transcribe-skill` extracts subtitles or transcription text from YouTube video links. It employs a dual extraction method: a CLI for speed and browser automation as a fallback. The skill automatically selects the subtitle language (supporting `zh-Hans`, `zh-Hant`, and `en`) and saves the transcription text to a local file.

| Skill | Primary Function |
| :--- | :--- |
| `codex-skill` | Delegates coding and review to OpenAI Codex in non-interactive mode |
| `nanobanana-skill` | Default image generation/editing via Google Gemini API |
| `gpt-image-skill` | Image generation/editing via OpenAI GPT models (explicit user request only) |
| `youtube-transcribe-skill` | Extracts and saves YouTube subtitles/transcripts |

#ClaudeCode #OpenAICodex #Gemini #ImageGeneration #Automation

---

*Source: [feiskyer/claude-code-settings](https://github.com/feiskyer/claude-code-settings)*
