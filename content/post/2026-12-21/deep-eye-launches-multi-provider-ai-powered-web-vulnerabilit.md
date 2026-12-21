---
title: "Deep Eye launches multi-provider AI-powered web vulnerability scanner"
slug: "deep-eye-launches-multi-provider-ai-powered-web-vulnerability-scanner"
description: "Deep Eye has been introduced as a vulnerability scanning tool that orchestrates multiple AI providers to generate intelligent payloads, identify vulnerabilities, and produce compliance-mapped..."
date: 2026-12-21T18:07:46+05:30
tags: [vulnerabilityscanning, AIsecurity, websecurity, penetrationtesting, LLMorchestration]
categories: ["AI", "Cybersecurity Tools", "Artificial Intelligence", "Security Automation"]
image: "https://avatars.githubusercontent.com/u/61570975?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Deep Eye launches multi-provider AI-powered web vulnerability scanner

Deep Eye has been introduced as a vulnerability scanning tool that orchestrates multiple AI providers to generate intelligent payloads, identify vulnerabilities, and produce compliance-mapped security reports.

## 🔍 Overview
The tool coordinates various large language model providers for payload generation and performs over 50 distinct vulnerability checks. It includes workflows for deduplication, retesting, and triage to support professional security reporting.

## 🧩 How it works
- **Multi-Provider Orchestration**: Deep Eye integrates 11 different AI providers, including OpenAI, Claude, Grok, Gemini, OLLAMA, Groq, and Mistral, utilizing a `generate()` abstraction for failover.
- **Context-Aware Payloads**: Payload generation takes into account WAF fingerprints, tech stacks, and CVE awareness to increase relevance.
- **CVE Intelligence**: A RAG-indexed database pulls from NVD, MITRE, and Exploit-DB patterns to inform vulnerability detection.
- **Browser Automation**: The tool uses Playwright, with an optional Browser Use AI, to interact with web interfaces.
- **AI Triage & Evidence**: It filters false positives, summarizes evidence for each finding, and supports false positive replay.
- **Bug Bounty Reporting**: Automatically generates HackerOne-style Markdown reports for individual vulnerabilities.
- **AI Attack Planner**: Offers optional, budgeted ordering of checks following reconnaissance.

## ⚙️ Key details
| Feature | Capability |
| --- | --- |
| SQLi / XSS / SSRF | Scans for SQL Injection, Cross-Site Scripting, Server-Side Request Forgery, and more |
| OpenAPI Ingest | Seeds the crawl from OpenAPI or Swagger specifications |
| Intercepting Proxy | Integrates with mitmproxy and mitmweb |
| CAPTCHA Detection | Detects and supports solving for reCAPTCHA, hCaptcha, Cloudflare Turnstile, and Arkose |
| Auth Helpers | Handles login macro replay and stores multi-role sessions |
| Nuclei-Style Templates | Supports YAML matchers and extractors located in the `templates/` directory |
| Compliance Mapping | Maps findings to PCI-DSS v4, SOC2 CC, and ISO 27001:2022 |
| Export Formats | Outputs in HTML, PDF, JSON, SARIF, JUnit, CSV, and XLSX |
| Scan Diff & Retest | Compares against baselines and uses `--retest-new` to isolate new findings |
| NL Scope | Uses `--scope-nl` to define natural-language inclusion and exclusion rules |
| Finding Dedupe | Collapses similar findings via fingerprinting to clean up reports |
| Notifications | Sends alerts via Email, Slack, or Discord |

## 🚀 Availability
Deep Eye requires Python 3.8+ and at least one API key for an AI provider, or access to a local OLLAMA instance. Playwright is noted as an optional dependency for testing browser-based interactions or solving challenges. Users executing the tool for the first time without a configuration file will be guided through an interactive setup wizard.

#vulnerabilityscanning #AIsecurity #websecurity #penetrationtesting #LLMorchestration

---

*Source: [zakirkun/deep-eye](https://github.com/zakirkun/deep-eye)*
