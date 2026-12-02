---
title: "EVA-Multilingual Benchmark Released for Voice Agents in 9 Languages"
slug: "eva-multilingual-benchmark-released-for-voice-agents-in-9-languages"
description: "Most existing voice agent benchmarks, including the original release of EVA-Bench, evaluate agents primarily in English. Because enterprise voice agents frequently serve callers in many languages,..."
date: 2026-12-02T22:12:35+05:30
tags: [EVABench, VoiceAgents, MultilingualAI, NLP, Benchmarking]
categories: ["AI", "AI Agents", "Natural Language Processing", "Machine Learning Evaluation"]
image: "https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/pcji9hpt2j-SvIv8MLOPS.png"
author: "Shoubhik Banerjee"
draft: false
---

# EVA-Multilingual Benchmark Released for Voice Agents in 9 Languages

Most existing voice agent benchmarks, including the original release of EVA-Bench, evaluate agents primarily in English. Because enterprise voice agents frequently serve callers in many languages, English-only evaluation fails to capture specific challenges that arise in other linguistic contexts. To address this gap, a multilingual extension of EVA-Bench called EVA-Multilingual was released, covering all 213 enterprise scenarios in 9 languages.

## 🌍 The Problem with English-Only Evaluation
Voice agent performance varies significantly across languages due to unique linguistic structures. An English-only evaluation never presents an agent with situations that require handling language-specific boundaries, such as:
- Confusing a letter with a digit that shares its pronunciation.
- Using verb forms that do not match the agent’s configured gender.
- Altering an English product name that a caller spells out in a non-English language.

## 📝 Language-Specific Challenges
The multilingual release targets three categories of challenges that are not present in English-only evaluation:

### Entity Recognition
Letters, digits, dates, and phone numbers are pronounced differently in each language, and some pronunciations overlap. For example, in Japanese, the letter Q and the digit 9 can both be read as *kyū*. Additionally, callers may spell names using the letter names of their own language, but the name may be stored in romanized form. The agent must convert what it hears into the exact characters a tool expects.

### Grammatical Agreement and Formality
Many languages mark the speaker's gender in verb forms. If an agent's verb forms contradict its configured persona or switch between masculine and feminine forms mid-call, it sounds unnatural and can undermine caller trust. In languages where verbs agree with the person being addressed, such errors can misgender the caller. Furthermore, these languages often expect specific levels of formality, such as the *tu/vous* distinction in French or *keigo* in Japanese, which English does not express.

### Cross-Language Boundaries
Callers frequently use English product names and loanwords within non-English speech. In Hindi, mixing English and Hindi (code-switching) is standard. Enterprise backends often store data in English or romanized form, meaning the agent must carry identifiers between the spoken language and the backend without altering them, while also translating tool output before reading it to the caller.

## 🔧 Benchmark Structure and Metrics
EVA-Multilingual spans three enterprise domains:
- Airline Customer Service Management (CSM)
- Medical Human Resources (HR)
- IT Service Management (ITSM)

Each conversation is scored on two sets of metrics: 
- **EVA-A (Accuracy):** Combines task completion, faithfulness, and speech fidelity.
- **EVA-X (Conversational Experience):** Covers conversation progression, conciseness, and turn taking.

## 🛠️ Methodology and Localization
To evaluate these challenges, the benchmark was extended in two ways: by localizing the scenario data and by adding language-aware judge guidance to the metrics. The original task and business policy remain the same across all scenarios to ensure results remain comparable to English. However, the caller-facing content—such as names, phone numbers, and greetings—is localized for each language setting. These values are applied consistently to the user simulator’s instructions, the tool database, and expected outcomes.

Specific language-aware guidance for LLM judges ensures that:
- Speech fidelity accepts valid local pronunciations of letters, numbers, and times.
- Faithfulness distinguishes established loanwords from content in the wrong language and checks for gender agreement.
- Conciseness allows for standard politeness and honorifics while penalizing unnecessary repetition.
- Conversation progression handles values that sound identical in specific languages, penalizing agents that fail to ask for necessary clarification.

## 🇬🇧 Languages Included
The release covers scenarios in the following 9 languages:
- English
- European French
- European Spanish
- Italian
- German
- Dutch
- Japanese
- Korean
- Hindi

Results for six voice agent systems were included in the release to demonstrate the errors the benchmark surfaces.

#EVA-Bench #VoiceAgents #MultilingualAI #NLP #Benchmarking

---

*Source: [EVA-Bench Goes Multilingual: What English Scores Don't Tell You](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual)*
