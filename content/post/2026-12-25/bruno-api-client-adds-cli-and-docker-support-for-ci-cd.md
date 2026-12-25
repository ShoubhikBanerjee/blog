---
title: "Bruno API Client Adds CLI and Docker Support for CI/CD"
slug: "bruno-api-client-adds-cli-and-docker-support-for-ci-cd"
description: "Bruno, an offline-only and largely open-source API client aimed at challenging tools like Postman, has expanded its ecosystem with a command-line interface and official Docker images that enable..."
date: 2026-12-25T18:09:01+05:30
tags: [Bruno, APIClient, OpenSource, CICD, DevTools, Git]
categories: ["AI", "Developer Tools", "Open Source", "API Testing", "CI/CD"]
image: "https://avatars.githubusercontent.com/u/114530840?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Bruno API Client Adds CLI and Docker Support for CI/CD

Bruno, an offline-only and largely open-source API client aimed at challenging tools like Postman, has expanded its ecosystem with a command-line interface and official Docker images that enable running API collections in automated testing and CI/CD pipelines.

## 🧩 How It Works

- Collections are stored directly in a folder on your filesystem.
- API request information is saved using OpenCollection YAML.
- You can use Git or any version control system of your choice to collaborate over API collections.

## ⚙️ Key Details

- Bruno is offline-only, and there are no plans to add cloud-sync, ever.
- The majority of features are free and open source.
- The project aims to strike a balance between open-source principles and sustainability, with paid versions available for additional features.

## 🚀 Availability

| Method | Details |
|---|---|
| Binary download | Mac, Windows, and Linux from the Bruno website |
| Homebrew | Package manager install |
| Chocolatey | Package manager install |
| Scoop | Package manager install |
| Snap | Package manager install |
| Flatpak | Package manager install |
| Apt | Package manager install |

## 🖥️ CLI and Docker

The Bruno CLI lets you run API collections from the command line, which is ideal for automated testing and CI/CD pipelines. Install it via npm:

```bash
npm install -g @usebruno/cli
```

Run a full collection, a single request, or a folder against a specific environment:

```bash
bru run
bru run request.yml
bru run folder --env Local
```

Official Docker images for the CLI let you run API collections in CI/CD pipelines and locally without installing Node.js or npm on the host. Images are published to both Docker Hub and the GitHub Container Registry on every CLI release, with alpine and debian variants for linux/amd64 and linux/arm64:

```bash
docker pull usebruno/cli:latest
docker pull ghcr.io/usebruno/cli:latest
```

#Bruno #APIClient #OpenSource #CICD #DevTools #Git

---

*Source: [usebruno/bruno](https://github.com/usebruno/bruno)*
