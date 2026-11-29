---
title: "SlideDeck AI Launches for Automated PowerPoint Creation"
slug: "slidedeck-ai-launches-for-automated-powerpoint-creation"
description: "SlideDeck AI is a new AI assistant designed to automate the creation of professional slide decks, streamlining a process that traditionally involves countless hours of manual work."
date: 2026-11-29T12:08:28+05:30
tags: [AI, Presentation, PowerPoint, LargeLanguageModels, Automation]
categories: ["AI", "Artificial Intelligence", "Productivity", "Software", "Business Tools"]
image: "https://avatars.githubusercontent.com/u/3896258?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# SlideDeck AI Launches for Automated PowerPoint Creation

SlideDeck AI is a new AI assistant designed to automate the creation of professional slide decks, streamlining a process that traditionally involves countless hours of manual work.

## 🧩 How it works

The workflow begins when a user describes a topic. A Large Language Model (LLM) generates the initial slide content as structured JSON data based on a pre-defined schema. Keywords from the JSON output are then used to search and download relevant images, which are added to the presentation with a certain probability. The `python-pptx` library is subsequently used to generate the actual slides based on the structured JSON data.

Users can choose from a set of pre-defined presentation templates and refine the content iteratively by providing additional instructions. A history of instructions is maintained for seamless iteration, and every generated presentation includes a download button for instant saving.

## ⚙️ Key details

- SlideDeck AI supports creation from **PDF files**, transforming documents into slide decks.
- It supports a wide array of LLMs from several providers, including Azure/OpenAI, Google, SambaNova, Together AI, and OpenRouter.
- Model names are specified in the `[code]model-name` format, such as `[gg]gemini-2.5-flash-lite` for Google Gemini 2.5 Flash Lite.
- Most supported service providers offer free usage tiers, reducing initial cost concerns.
- For best-quality results, SlideDeck AI recommends **Gemini Flash** and **GPT-4o (Azure OpenAI)**.

## 💡 Why it matters

By leveraging cutting-edge Artificial Intelligence and Large Language Models, SlideDeck AI removes the burden of manually organizing thoughts and creating slides, enabling users to focus on content rather than formatting.

#AI #Presentation #PowerPoint #LargeLanguageModels #Automation

---

*Source: [barun-saha/slide-deck-ai](https://github.com/barun-saha/slide-deck-ai)*
