---
title: "Qdrant Releases JavaScript SDK with REST and gRPC Clients"
slug: "qdrant-releases-javascript-sdk-with-rest-and-grpc-clients"
description: "The Qdrant team has released a JavaScript SDK for its vector search engine, providing three distinct packages for SDK, REST, and gRPC integration."
date: 2026-12-22T06:20:21+05:30
tags: [Qdrant, JavaScript, SDK, VectorSearch, pnpm]
categories: ["AI", "Machine Learning", "Open Source", "Software Development", "JavaScript"]
image: "https://avatars.githubusercontent.com/u/73504361?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Qdrant Releases JavaScript SDK with REST and gRPC Clients

The Qdrant team has released a JavaScript SDK for its vector search engine, providing three distinct packages for SDK, REST, and gRPC integration.

## 🔍 Overview
- Repository contains packages of the JS SDK for the Qdrant vector search engine.
- Three published packages:
  - **@qdrant/qdrant-js** – main package with the SDK itself.
  - **@qdrant/js-client-rest** – lightweight REST client for Qdrant.
  - **@qdrant/js-client-grpc** – gRPC client for Qdrant.

## 🧩 How it works
- TypeScript types are provided alongside JavaScript sources to be used in development.
- Major and minor versions align with Qdrant's engine releases; patches are reserved for fixes related to the current minor release.
- New releases are built from the master branch.

## ⚙️ Key details
- The monorepo uses **pnpm** instead of npm or yarn to manage and install packages.
- After checking out the repository and desired branch, run `pnpm install` to install all package dependencies and run the compilation steps.
- This workflow works for the monorepo.

## 🚀 Availability
- For projects outside the monorepo, e.g., `examples/node-js-basic`, npm can be used to install packages and run scripts.

## 📦 Contribution
- A CONTRIBUTING.md file guides contributors.
- Contributors need to set up **pnpm** on their local environment.

#Qdrant #JavaScript #SDK #VectorSearch #pnpm

---

*Source: [qdrant/qdrant-js](https://github.com/qdrant/qdrant-js)*
