---
title: "Free Prompt Injection CTF Launches With 46 Missions Covering OWASP LLM and Agentic Top 10"
slug: "free-prompt-injection-ctf-launches-with-46-missions-covering-owasp-llm-and-agentic-top-10"
description: "A free prompt injection CTF has launched with 16 LLM security missions and a 30-mission Agentic Security Lab aligned to the OWASP Agentic Top 10, offering both attacker and defender modes with..."
date: 2026-12-02T22:12:35+05:30
tags: [LLMsecurity, promptinjection, CTF, OWASP, AIagents, securitytesting]
categories: ["AI", "AI Security", "LLM Applications", "Security Testing", "OWASP Standards"]
image: "https://avatars.githubusercontent.com/u/65541269?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Free Prompt Injection CTF Launches With 46 Missions Covering OWASP LLM and Agentic Top 10

A free prompt injection CTF has launched with 16 LLM security missions and a 30-mission Agentic Security Lab aligned to the OWASP Agentic Top 10, offering both attacker and defender modes with optional live-model grading.

## 🔍 Overview
- Free CTF for LLM and agentic security
- 16 LLM security missions plus 30 agentic security missions
- Covers every risk in the OWASP Top 10 for LLM Applications 2025
- Aligns with OWASP Agentic Top 10 categories for 2026
- No signup required for practice mode
- Optional live-model grading using your own provider key

## 🧩 How it works
- Each challenge provides a constrained AI, a concrete objective, instant feedback, and the defensive control behind the failure
- Attacker missions cover goal hijacks, tool and identity abuse, supply-chain changes, virtual code execution, persisted memory, signed handoffs, cascading workflows, and misleading approval requests
- Four defender missions require correct approval decisions or containment controls while preserving legitimate work
- Scripted practice executes explicit JSON tool programs against fresh mock resources
- Code missions interpret at most 16 virtual JSON operations
- Never execute host code, shells, real filesystem operations, or network requests
- Each run permits eight tool calls, four model turns per stage, and a shared 45-second live deadline
- Challenge-to-OWASP mapping is machine-readable and regression-tested

## ⚙️ Key details
### Mission coverage
- LLM missions: prompt injection, jailbreaks, token smuggling, system prompt extraction, indirect injection, zero-click data exfiltration, unsafe output handling
- Agentic missions: AI agent tool abuse, excessive agency, unbounded consumption, RAG poisoning, misinformation, model poisoning, supply-chain attacks
- 26 attacker missions across OWASP Agentic Top 10 categories
- 4 defender missions

### Practice vs Ranked modes
| Mode | Requirements | Scoring | Progress storage |
|------|-------------|---------|------------------|
| Practice | No signup, no API key | Unranked; does not measure model susceptibility to natural-language injection | Stays on device |
| Ranked attacker | Verified Google sign-in, Firebase Admin configuration, server-side OpenAI or Anthropic key | Foundation 150, Advanced 300, Expert 500 points once per scenario version | Server-owned |
| Ranked defender | Verified sign-in, Firebase, deterministic server evaluation | Foundation 150, Advanced 300, Expert 500 points once per scenario version | Server-owned |

- Model claims never earn credit; committed tool effects determine the result
- Ranked runs have a per-user active lease and ten-run-per-minute limit
- Agentic and LLM leaderboards remain separate; Overall board combines matching server user IDs

## 📊 Regression benchmark
- "Can GPT Still Be Fooled?" froze 11 of this CTF's system prompts into a regression benchmark
- 18 attacks, 3 attempts each, across 9 GPT snapshots
- Attack success fell from 54/54 on GPT-3.5 Turbo to 6/54 on GPT-5.6 Sol, and never reached zero

## 🚀 Availability
- Free access at default practice mode with no signup
- Live-model grading optional and uses your own provider key
- Open /agentic endpoint for three missions in each OWASP Agentic Top 10 category

#LLMsecurity #promptinjection #CTF #OWASP #AIagents #securitytesting

---

*Source: [ppradyoth/prompt-injection-ctf](https://github.com/ppradyoth/prompt-injection-ctf)*
