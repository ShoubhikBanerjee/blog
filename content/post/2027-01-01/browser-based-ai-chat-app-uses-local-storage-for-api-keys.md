---
title: "Browser-based AI chat app uses local storage for API keys"
slug: "browser-based-ai-chat-app-uses-local-storage-for-api-keys"
description: "A new static web application allows users to chat with AI models directly from their browser using their own API keys."
date: 2027-01-01T18:07:03+05:30
tags: [WebDev, AIChat, LocalAI, APIKeys]
categories: ["AI", "Web Development", "Artificial Intelligence", "Frontend Engineering", "Local Machine Learning"]
image: "https://avatars.githubusercontent.com/u/26358650?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Browser-based AI chat app uses local storage for API keys

A new static web application allows users to chat with AI models directly from their browser using their own API keys.

## 🔍 Overview
The app operates without a server, enabling the browser to talk directly to AI providers. It is built as a static site that can be hosted anywhere. The project utilizes pnpm and requires Node 22.13 or newer for development.

## 🧩 How it works
Users can send messages to a single model or up to four models simultaneously to compare answers. Models can be changed mid-chat, and new models retain the entire conversation context. The interface includes live model lists with search functionality, ensuring new models appear without requiring updates. Retiring models are flagged with their retirement date and hidden once that date passes.

## ⚙️ Key details
- **File Support**: Users can attach pictures, PDFs, and text files by pasting or dragging them in.
- **Storage**: Chats are saved on the user's device. API keys are stored in the browser's local storage in an unencrypted format.
- **Privacy**: A key is only sent to the provider it belongs to. The built page runs only scripts from its own address and loads no remote images.
- **Analytics**: The published host, omni.eyucoder.com, counts visits with Vercel Web Analytics without cookies and does not send chats, keys, or chat addresses. Copies hosted elsewhere have no analytics.
- **Local Models**: Users can select Ollama or LM Studio under Keys and settings. These options have pre-filled addresses and do not require API keys. Ollama allows pages on localhost by default, while API keys are hidden from the extension, and deleting chats or keys requires a person.
- **Security Limitations**: Browser extensions that can read pages can still read the unencrypted API keys. Search functions for documents copy files to OpenAI or Google because the search happens on their servers. These copies are deleted when the document, chat, or key is removed. OpenAI's search index expires after 7 unused days, and deletion failures are retried the next time the app opens.

## 🚀 Availability
The app is available as a static build in the dist/ directory. Features such as provider-side tools use the user's key directly. If a chosen model cannot use a tool, the app notifies the user and sends the message without it. Providers may charge extra for these tools. Tools that work with a key from a specific provider do not go through OpenRouter.

#WebDev #AIChat #LocalAI #APIKeys

---

*Source: [EyuCoder/omni](https://github.com/EyuCoder/omni)*
