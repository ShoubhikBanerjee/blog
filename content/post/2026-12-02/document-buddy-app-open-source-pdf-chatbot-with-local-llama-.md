---
title: "Document Buddy App: Open‑Source PDF Chatbot with Local LLaMA 3.2"
slug: "document-buddy-app-opensource-pdf-chatbot-with-local-llama-3-2"
description: "The Document Buddy App is a Streamlit‑based tool that lets users upload PDFs, generate embeddings, and chat with the content using a locally hosted LLaMA 3.2 model."
date: 2026-12-02T06:14:58+05:30
tags: [DocumentAI, OpenSource, LangChain]
categories: ["AI", "Artificial Intelligence", "Open Source Software", "Natural Language Processing"]
image: "https://avatars.githubusercontent.com/u/30049737?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Document Buddy App: Open‑Source PDF Chatbot with Local LLaMA 3.2

The Document Buddy App is a Streamlit‑based tool that lets users upload PDFs, generate embeddings, and chat with the content using a locally hosted LLaMA 3.2 model.

## 🔍 Overview
Document Buddy App is a powerful Streamlit‑based application designed to simplify document management. It is built using an open source stack (Llama 3.2 Model, BGE Embeddings, and Qdrant running locally within a Docker Container) and leverages a combination of cutting‑edge technologies to deliver a seamless and efficient user experience.

## 🛠️ How it works
The app processes PDFs, creates semantic embeddings, stores them, and uses a local language model to answer queries.

| Component | Role |
|-----------|------|
| LangChain | Orchestrates flow between embeddings creation, vector storage, and chatbot interactions |
| Unstructured | Extracts and preprocesses text from uploaded PDF documents |
| BGE Embeddings (HuggingFace) | Generates high‑quality embeddings for semantic search and retrieval |
| Qdrant | Stores and manages embeddings locally via Docker for fast and scalable retrieval |
| LLaMA 3.2 via Ollama | Provides the local language model that powers the chatbot with context‑aware responses |
| Streamlit | Builds the interactive web UI for uploading documents, creating embeddings, and chatting |

## ✨ Features
- 📂 Upload Documents: Easily upload and preview your PDF documents within the app.
- 🧠 Create Embeddings: Generate embeddings for your documents to enable efficient search and retrieval.
- 🤖 Chatbot Interface: Interact with your documents using a smart chatbot that leverages the created embeddings.
- 🌟 User‑Friendly Interface: Sleek and intuitive UI with emojis and responsive design for enhanced user experience.
- 📧 Contact: Get in touch with the developer or contribute to the project on GitHub.

## 🚀 Getting Started
- `git clone https://github.com/AIAnytime/Document-Buddy-App.git`
- `cd Document-Buddy-App`
- `python -m venv venv`
- `venv\Scripts\activate`
- `python3 -m venv venv`
- `source venv/bin/activate`
- `conda create --name document_buddy python=3.9`
- `conda activate document_buddy`
- `pip install -r requirements.txt`
- `streamlit run new.py` – launches the app in your default web browser (or navigate to http://localhost:8501 if it does not open automatically).

## 🤝 Contributing
- Contributions are welcome! Report bugs, suggest features, or submit pull requests.
- Fork the Repository: Click the “Fork” button at the top‑right corner of the repository page.
- `git checkout -b feature/YourFeatureName`


#DocumentAI #OpenSource #LangChain

---

*Source: [AIAnytime/Document-Buddy-App](https://github.com/AIAnytime/Document-Buddy-App)*
