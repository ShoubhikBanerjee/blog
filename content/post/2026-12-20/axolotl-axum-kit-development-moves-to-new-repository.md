---
title: "Axolotl Axum Kit development moves to new repository"
slug: "axolotl-axum-kit-development-moves-to-new-repository"
description: "The Axolotl Axum Kit project has been retired from its original repository and moved to axolotl-ac/axolotl-axum-kit. The previous repository will receive no further updates, with existing source code..."
date: 2026-12-20T12:08:27+05:30
tags: [Rust, Axum, WebDevelopment, Backend]
categories: ["AI", "Software Development", "Programming", "Web Services"]
image: "https://avatars.githubusercontent.com/u/61821471?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Axolotl Axum Kit development moves to new repository

The Axolotl Axum Kit project has been retired from its original repository and moved to axolotl-ac/axolotl-axum-kit. The previous repository will receive no further updates, with existing source code and documentation now hosted at the new location.

## 🔍 Overview
Axolotl Axum Kit is a Rust source template designed for building maintainable Axum services. It includes a comprehensive technology stack, including:

*   **Core:** Rust 1.98.1, Tokio, and Axum
*   **Database:** SeaORM and PostgreSQL
*   **Authorization:** Cedar authorization
*   **Messaging:** MJML email support
*   **Observability:** Structured tracing

## 🧩 How it works
The architecture features API and worker processes that scale independently, utilizing PostgreSQL to manage shared state. Production environments use a Cloudflare Tunnel and a private APISIX gateway. For single-host Linux environments, a data profile is available that integrates Docker Compose for PostgreSQL, Meilisearch, and pgBackRest backups.

## ⚙️ Key details

| Component | Function |
| :--- | :--- |
| OpenAPI | Served at /openapi.json |
| Storage | Direct client transfers to S3 via presigned URLs |
| Search | Separate Meilisearch projections for files and posts |
| API Keys | Scoped, expiring keys with per-minute and monthly budgets |

## 🚀 Availability
Deployment is facilitated through a k3s profile supporting two API replicas, Valkey edge counters, and live rolling-update verification. Releases are published as Docker images to the GitHub Container Registry (GHCR). Users can initialize the environment using `just init` and manage services via the provided `just` command interface.

#Rust #Axum #WebDevelopment #Backend

---

*Source: [levish0/AxumKit](https://github.com/levish0/AxumKit)*
