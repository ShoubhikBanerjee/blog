---
title: "LinkedIn SSI Booster Integrates NLP and Local AI Models for Curated Posts"
slug: "linkedin-ssi-booster-integrates-nlp-and-local-ai-models-for-curated-posts"
description: "LinkedIn SSI Booster is a tool that generates post drafts from persona knowledge and RSS articles, allowing users to review and schedule content via Buffer. The system combines spaCy-based NLP, a..."
date: 2026-12-21T22:07:33+05:30
tags: [LinkedInSSIBooster, LocalAI, spacy, Ollama, NLPAutomation]
categories: ["AI", "Natural Language Processing", "Content Generation", "Local AI", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/29690531?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# LinkedIn SSI Booster Integrates NLP and Local AI Models for Curated Posts

LinkedIn SSI Booster is a tool that generates post drafts from persona knowledge and RSS articles, allowing users to review and schedule content via Buffer. The system combines spaCy-based NLP, a persona graph, BM25 retrieval, a truth gate, confidence scoring, and local memory to generate, curate, rank, and route posts with more control than a basic AI writer workflow.

## 🧩 How it works
The tool prepares publications using the avatar's knowledge and RSS articles. It utilizes a multi-layered approach to ensure content accuracy and quality:
*   **Retrieval:** Evidence is searched using BM25, Model2Vec, and NetworkX.
*   **Verification:** A "Truth Gate" uses spaCy and the "Derivative of Truth" (DoT) system to discard claims without support.
*   **Generation:** Ollama generates text and lyrics, while FLUX.1 generates images.
*   **Audio:** Piper provides text-to-speech capabilities.

## ⚙️ Key details
*   **Language Support:** spaCy automatically selects from configured models: `en_core_web_md` (English), `ja_core_news_md` (Japanese, using SudachiPy), and `es_core_news_md` (Spanish).
*   **Japanese Processing:** Supports sentence segmentation, extraction of proper nouns and noun phrases, and BM25 search using inflected forms. Reading aids include pykakasi for Hepburn-style Romanization.
*   **Spanish Lyrics:** The system checks language balance, preserves tildes, and adds rōmaji readings in brackets to Japanese verses. The `REI_SPANISH_LYRIC_PROBABILITY` setting indicates the approximate proportion of sung verses in Spanish.
*   **Music & Art:** Rei creates song prompts for Suno and patterns for Strudel. Enabling the FLUX Capacitor allows the creation of calligraphy and shape visual aids via `/art [topic]`, `draw`, or `render` commands.

## 💡 Why it matters
The system offers granular control over the content pipeline, from extraction to final output. Users can save extracted knowledge to `data/avatar/extracted_knowledge.json` by running `python main.py --curate --learn`, which extracts and deduplicates facts and source URLs without posting. For music, `python main.py --rei-generate --rei-preview` allows users to review lyrics without saving the song or sending it to Suno. The architecture supports double writing to PostgreSQL and integrates diverse local AI models to maintain a localized, controllable workflow.

#LinkedInSSIBooster #LocalAI #spacy #Ollama #NLPAutomation

---

*Source: [samjd-zz/linkedin_ssi_booster](https://github.com/samjd-zz/linkedin_ssi_booster)*
