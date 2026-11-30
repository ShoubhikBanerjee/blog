---
title: "48-Lesson Chinese LLM Course for Algorithm Engineers Expands"
slug: "48-lesson-chinese-llm-course-for-algorithm-engineers-expands"
description: "A 48-lesson Chinese large language model (LLM) course for traditional algorithm engineers has expanded its scope to cover 48 lessons and 288 cards. The curriculum progresses from Transformer..."
date: 2026-11-30T18:09:48+05:30
tags: [LLMCourse, MachineLearning, AIEngineering, TechnicalEducation, LargeLanguageModels]
categories: ["AI", "Machine Learning", "Technical Education", "Natural Language Processing", "AI Agents"]
image: "https://avatars.githubusercontent.com/u/307082789?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# 48-Lesson Chinese LLM Course for Algorithm Engineers Expands

## 🔍 Overview
A 48-lesson Chinese large language model (LLM) course for traditional algorithm engineers has expanded its scope to cover 48 lessons and 288 cards. The curriculum progresses from Transformer fundamentals to Agent engineering, post-training paradigms, and frontier decision models like JEV and Drex. Currently, 2 of the 48 lessons have been translated; the rest remain in Chinese. The course is available for online reading at https://zhuangzhaoyeye.github.io/llm-course/ without requiring login and is mobile-friendly. For users in China experiencing slow access, a mirror site is available at https://learn.taleverse.cn/.

## 🧩 How it Works
The course replaces traditional linear explanations with a "causal chain" approach: each lesson presents a problem, then derives the solution. Each lesson consists of 6 steps connected by relationships of "causes," "requires," or "breaks under what conditions." 

Each card follows a cognitive chain: activation (thinking for 30 seconds), anchoring (paper, year, pain point), derivation, sublimation, and follow-up questions (5+ numerical questions per card). Cards include an AI tutor responsible for that specific card, with context limited to the card's full text rather than the entire course. The tutor does not repeat read content but pushes understanding one step forward. For facts requiring verification (e.g., paper attribution, version numbers), the tutor performs web searches; if no authoritative source is found, it explicitly states it cannot verify rather than inventing a number. Formulas are displayed using KaTeX.

The sidebar allows single-sentence input for simultaneous keyword (BM25) and semantic (bge-m3 vector via Cloudflare Workers AI) search, supporting Chinese-English interoperability and misspellings. This query is sent to the site's server to calculate vectors, not saved, and can be disabled with one click. 

The course provides two formats: a single-file self-contained HTML version (KaTeX inlined, no CDN, offline capable) and a web version where lesson 1 and lessons 2–35 allow step-by-step playback of calculation processes with narration.

## ⚙️ Key Details
- **New Modules:** Added "Post-Training Paradigms" (lessons 36–43: reward models, RLHF/PPO, DPO and variants, online/referenced-free optimization, reasoning reinforcement, selection criteria) and "Agent Engineering Paradigms" (lessons 44–48: Harness runtime, Rule, Skill, standard ecosystem MCP/A2A, four design philosophies).
- **Fact-Checking:** Lessons 1–35 underwent a full error-correction round with 89 factual/conceptual/arithmetic issues fixed and written back to the ledger. Updates include AIME24 problem volume, vAttention readings, outlier grid distance multipliers, and MMLU-Pro prompt sensitivity. Eleven published articles across three platforms were synchronized.
- **Tutor Limits:** Site-wide daily limit of 1,000 requests (all users); per-user daily limit of 200; per-user minute limit of 50. Resets daily at 8:00 AM Beijing time.
- **Tutor Model:** DeepSeek Flash with thinking mode enabled (derives before answering), streaming output (first word ~0.5s, 2–5s for average questions), and web search capability.
- **Search Performance:** 85 self-test queries (20 held-out set) showed top-3 hit rate improving from 50% (pure keyword) to 90% (hybrid).
- **Privacy:** Tracks only lesson/card open counts and dwell time; no questions, search terms, or cookies are recorded. Local browser storage is used for reading position.

## 🚀 Availability
- Online access is available at the primary URL and the domestic mirror.
- The single-file HTML version can be opened offline without internet connection.
- Network access to the tutor endpoint (tutor.taleverse.cn on Cloudflare Workers) may be restricted or slowed by some domestic ISPs in China; if no data is received within 30 seconds, the page displays a clear notification, and course content remains unaffected.

#LLMCourse #MachineLearning #AIEngineering #TechnicalEducation #LargeLanguageModels

---

*Source: [liubaijiangde-bot/AI-Robot-FastAPI-LangChain-RAG-CrewAI-Agent-](https://github.com/liubaijiangde-bot/AI-Robot-FastAPI-LangChain-RAG-CrewAI-Agent-)*
*Source: [zhuangzhaoyeye/llm_course](https://github.com/zhuangzhaoyeye/llm_course)*
