---
title: "New self-hosted web UI for Qdrant Vector Search Engine"
slug: "new-self-hosted-web-ui-for-qdrant-vector-search-engine"
description: "A new self-hosted web UI for the Qdrant Vector Search Engine has been introduced. While this interface is designed to be served by Qdrant itself, it can also be used as a standalone application. Its..."
date: 2026-12-09T22:09:01+05:30
tags: [Qdrant, VectorSearch, WebUI, SelfHosted, OpenSource]
categories: ["AI", "Vector Databases", "Developer Tools", "Open Source", "Web Development"]
image: "https://avatars.githubusercontent.com/u/73504361?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New self-hosted web UI for Qdrant Vector Search Engine

A new self-hosted web UI for the Qdrant Vector Search Engine has been introduced. While this interface is designed to be served by Qdrant itself, it can also be used as a standalone application. Its primary goal is to provide a simple method for viewing and managing collections, functioning similarly to Kibana for Elasticsearch but without the need for additional services.

## 🧩 How it works

The application supports different operational modes, including development, testing, and production.

- **Development mode:** Expects Qdrant to be running on `http://localhost:6333`.
- **Test runner:** Launches in interactive watch mode.
- **Production build:** Builds the app for production to the `build` folder, correctly bundling React and optimizing for performance. The build is minified with filenames including hashes.

## 💡 Why it matters

The tool provides a straightforward way to manage vector collections directly through a web interface. It reduces dependency on external services for visualization and management tasks, as it does not require any additional services beyond Qdrant itself.

#Qdrant #VectorSearch #WebUI #SelfHosted #OpenSource

---

*Source: [qdrant/qdrant-web-ui](https://github.com/qdrant/qdrant-web-ui)*
