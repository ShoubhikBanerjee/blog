---
title: "APIMBang releases standalone Go-based LLM authenticity detection tool"
slug: "apimbang-releases-standalone-go-based-llm-authenticity-detection-tool"
description: "APIMBang, a platform for AI model relay rankings and authenticity checks, has released a standalone, self-hostable tool for verifying LLM model authenticity. The project is written in Go and serves..."
date: 2026-12-16T12:08:26+05:30
tags: [LLM, APIMBang, Go, Security, Middleware]
categories: ["AI", "API Infrastructure", "Model Validation", "Developer Tools", "AI Security"]
image: "https://avatars.githubusercontent.com/u/136057869?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# APIMBang releases standalone Go-based LLM authenticity detection tool

APIMBang, a platform for AI model relay rankings and authenticity checks, has released a standalone, self-hostable tool for verifying LLM model authenticity. The project is written in Go and serves as an independent detection kernel that can be embedded into other projects or accessed via HTTP API.

## 🧩 How it works
The tool uses a Go detection kernel with an embedded web page. It supports multiple API protocols without requiring a database, account system, or commercial services. Users can access the interface locally at `http://127.0.0.1:8080/detection`, where they input an API address, API Key, and model ID to initiate detection. 

The system includes:
- Automatic protocol selection based on model prefixes (e.g., Claude auto-selects Messages, GPT/o series selects Responses, Gemini selects native protocol).
- A built-in model directory generated from APIMBang, sub2api public price catalogs, and a fingerprint reference library.
- A "Pelican Test" for image generation capabilities, supporting static SVG and embedded PNG/JPEG/GIF/WebP formats.
- Protocol checks and fingerprint comparison.
- JSON export of reports, which do not include API addresses or keys.

## ⚙️ Key details
The tool supports the following model families and variants:

| Model Series | Supported Variants |
| :--- | :--- |
| Claude | `claude-fable-5-2`, `claude-opus-5-5` |
| GPT | `gpt-6.3-astra`, `gpt-6.2-astra`, `gpt-6.2-sol` |
| Gemini | `gemini-4-carbon` |

Technical requirements and constraints include:
- Requires Go 1.25+; Node.js is not needed.
- External listening requires a `LLM_CHECK_TOKEN` of at least 24 characters.
- Default limits: 80 upstream requests, 9-minute overall timeout, 60-second single request timeout.
- Pelican Test limits: 180-second drawing timeout, 16384 token output limit, 1 MiB returned image text limit.
- Reports for the last 20 checks are stored in page memory and cleared upon refresh.
- The tool is compatible with `sub2api`, `newapi`, or other gateways via HTTP API.
- Proxy configurations like Clash/Mihomo may require specific handling for Fake-IP addresses (`198.18.x.x` or `198.19.x.x`).

## 💡 Why it matters
The original `sub2api` does not include this model authenticity detection functionality; this project isolates the detection core previously used by APIMBang and the author's second-development version of `sub2api`. The built-in model catalog is a static snapshot for input suggestions and does not imply that a specific API provides the model or has a fingerprint baseline. Private product environment behavioral baselines are not included, ensuring that only public reference assets with MIT licenses are used.

#LLM #APIMBang #Go #Security #Middleware

---

*Source: [yoo-code/apibang-llm-check](https://github.com/yoo-code/apibang-llm-check)*
