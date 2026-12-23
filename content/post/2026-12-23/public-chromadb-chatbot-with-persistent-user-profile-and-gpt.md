---
title: "Public ChromaDB Chatbot with Persistent User Profile and GPT‑4 Integration"
slug: "public-chromadb-chatbot-with-persistent-user-profile-and-gpt4-integration"
description: "A new public version of a ChromaDB‑based chatbot has been released, integrating OpenAI's GPT‑4 with a persistent knowledge base and user profile tracking."
date: 2026-12-23T06:12:31+05:30
tags: [OpenAI, ChromaDB, Chatbot, AI, GPT4]
categories: ["AI", "Machine Learning", "AI Agents", "Chatbots", "Data Management"]
image: "https://avatars.githubusercontent.com/u/10718065?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Public ChromaDB Chatbot with Persistent User Profile and GPT‑4 Integration

A new public version of a ChromaDB‑based chatbot has been released, integrating OpenAI's GPT‑4 with a persistent knowledge base and user profile tracking.

## 🔍 Overview

- Public version of a ChromaDB chatbot that keeps track of user profile and historical topics.
- Uses OpenAI's GPT‑4 model.
- Integrates with a persistent knowledge base using the ChromaDB library.
- Ready to run out of the box.

## 🧩 How it works

- Continuous loop (`while True:`) enabling continuous interaction.
- Instantiates the ChromaDB client for persistent storage.
- Loads OpenAI API key from `key_openai.txt`.
- Prepares a conversation list.
- Captures user input, adds it to the conversation list, and logs it in a separate file.
- Searches the knowledge base for relevant content based on the conversation and updates the default system message.
- Generates a response from the chatbot based on the conversation so far, including the updated system message and the user’s input.
- Updates the user profile using the chatbot’s response as the updated profile.
- Updates the knowledge base with the most recent conversation, adding a new entry or updating an existing one; splits an entry if it becomes too long.
- Logs all interactions with the OpenAI API and updates to the knowledge base for debugging and optimization.

## ⚙️ Key details

- Requires installation of `chromadb` and `openai` via `requirements.txt`.
- User profile initialized by editing `user_profile.txt`.
- OpenAI API key stored in `key_openai.txt`.
- Main chat client is run with `python chat.py`.
- Knowledge base peek with `python chromadb_peek.py`.
- Logs provide a record of the chatbot’s operations.
- ChromaDB library allows scalable storage and retrieval of the chatbot’s knowledge base.

## 🚀 Availability

- Publicly available as a read‑only archive.
- Pull requests are accepted for mild changes or bug fixes; substantial refactors are rejected.
- Fork your own copy to make modifications.

## 💡 Why it matters

- Enables persistent user profiles across sessions.
- Provides a scalable knowledge base for growing conversations.
- Straightforward implementation encourages community contributions.

#OpenAI #ChromaDB #Chatbot #AI #GPT4

---

*Source: [daveshap/ChromaDB_Chatbot_Public](https://github.com/daveshap/ChromaDB_Chatbot_Public)*
