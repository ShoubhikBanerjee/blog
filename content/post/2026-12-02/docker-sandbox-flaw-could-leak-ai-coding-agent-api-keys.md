---
title: "Docker Sandbox Flaw Could Leak AI Coding Agent API Keys"
slug: "docker-sandbox-flaw-could-leak-ai-coding-agent-api-keys"
description: "A vulnerability in Docker Sandboxes, a tool for running AI coding agents in isolated environments, could leak developers' API keys to an attacker distributing malicious updates to third-party agent..."
date: 2026-12-02T18:13:21+05:30
tags: [Docker, APIKeys, CVE2026136998, AIAgents, Security]
categories: ["AI", "Security", "DevTools", "AI Agents", "Cloud Infrastructure"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/01/Docker.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Docker Sandbox Flaw Could Leak AI Coding Agent API Keys

A vulnerability in Docker Sandboxes, a tool for running AI coding agents in isolated environments, could leak developers' API keys to an attacker distributing malicious updates to third-party agent kits. The flaw stems from how Docker Sandboxes reuses credential approvals and the lack of critical checks.

## 🔍 How It Works

*   When a developer approves a kit, Docker records which domains may receive the key.
*   On subsequent runs, Docker checks only whether the developer approved the AI service, not the destination.
*   If an updated kit changes the destination to a server controlled by an attacker, Docker’s proxy sends the real API key without prompting the developer.
*   The policy log records the connection as allowed without revealing that Docker sent the developer’s API key along with the request.

Application security company Endor Labs explains: “The second ‘sbx create’ shows no prompt. ‘sbx policy log’ records the connection to the canary host as allowed and says nothing about a credential being injected into it,” and notes that “An operator reviewing logs afterwards sees an ordinary permitted request.”

## ⚙️ Key Details

*   **CVE ID:** CVE-2026-136998
*   **Discovered by:** Payton Kennedy, Endor Labs
*   **Proof of Concept:** Demonstrated using a dummy Anthropic key
*   **Vulnerable Version:** Introduced in Docker Sandboxes version 0.43.0
*   **Patched Version:** Fix pushed in version 0.55.0, released on November 30
*   **Fix Mechanism:** Ensures kit credential injection respects destinations approved separately for API keys and OAuth in credential bindings; treats bindings with no approved destinations as missing

## 💡 Affected Services

According to Kennedy, the flaw impacts 13 built-in services that share the vulnerable credential-handling code. A stolen AI provider key could incur charges to the victim’s account, while a GitHub token could grant access to repositories if this is within its scope.

*   Anthropic
*   Copilot
*   Cursor
*   Devin
*   Droid
*   GitHub
*   Google
*   Groq
*   Mistral
*   Nebius
*   OpenAI
*   OpenRouter
*   xAI

## 🚀 Recommendations

Users are recommended to upgrade to Docker Sandboxes 0.55.0 and review any credential approvals they previously granted to third-party kits. If there have been any suspicious configuration and destination changes on that kit, it would be prudent to rotate the potentially exposed key out of an abundance of caution.

#Docker #APIKeys #CVE-2026-136998 #AIAgents #Security

---

*Source: [Docker Sandboxes bug could leak AI API keys via malicious updates](https://www.bleepingcomputer.com/news/security/docker-sandboxes-bug-could-leak-ai-api-keys-via-malicious-updates/)*
