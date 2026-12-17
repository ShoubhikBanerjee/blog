---
title: "NVIDIA Launches Signed, Evaluated AI Skills and Plugins via OCI Packages"
slug: "nvidia-launches-signed-evaluated-ai-skills-and-plugins-via-oci-packages"
description: "NVIDIA has begun publishing signed, evaluated plugins and AI skills as versioned OCI artifacts through its NGC Catalog, enabling developers and enterprises to verify integrity and performance before..."
date: 2026-12-17T12:07:32+05:30
tags: [NVIDIA, AIplugins, OCI, SkillEvaluator]
categories: ["AI", "Artificial Intelligence", "Machine Learning", "Software Engineering"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/08/AI-Agent-Skills-660x370.png"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Launches Signed, Evaluated AI Skills and Plugins via OCI Packages

NVIDIA has begun publishing signed, evaluated plugins and AI skills as versioned OCI artifacts through its NGC Catalog, enabling developers and enterprises to verify integrity and performance before installation.

## 🔍 Overview
- NVIDIA publishes signed, evaluated plugins such as NVIDIA DOCA and NVIDIA FLARE from the NVIDIA Plugin Catalog on GitHub.
- Each verified plugin includes a bundle signature, a plugin card, and a signed benchmark report.
- Selected AI skills are released as signed OCI packages in the NGC Catalog.
- The cuOpt Numerical Optimization API skill can be retrieved from NGC, its signatures verified, and installed in a coding agent.

## 🧩 How it works
- NVIDIA packages each skill as a versioned OCI artifact, giving teams a specific, traceable release to review and approve.
- The open‑sourced SkillEvaluator tests skills for quality, security, and performance and powers the validation pipeline for NVIDIA verified skills.
- Plugins and skills are cryptographically signed; verification checks publisher identity and content integrity against a trusted NVIDIA signing key or certificate.
- Automated checks validate plugin structure, metadata, and scan bundled components for security risks before signing.
- Multiple coding agents run realistic tasks in isolated sandboxes, with and without the plugin, scoring security, correctness, discoverability, effectiveness, and efficiency.

## ⚙️ Key details
| Plugin | Bundle includes | Signature artifacts |
|---|---|---|
| NVIDIA DOCA (nvidia-doca) | Related skills | Bundle signature, plugin card, signed benchmark report |
| NVIDIA FLARE (nvidia-nvflare) | Related skills | Bundle signature, plugin card, signed benchmark report |

## 🚀 Availability
- Skills and plugins are published as signed OCI packages in the NGC Catalog.
- The NGC Catalog Registry supports the OCI Referrers API for discovering associated artifacts.
- Enterprises in regulated and air‑gapped environments can distribute approved skills and plugins through internal registries without accessing GitHub, using OCI‑based distribution.
- NVIDIA has open‑sourced the Agent Package Specification so other registries, marketplaces, and agent harnesses can adopt the same secure distribution model.

## 💡 Why it matters
- Versioned OCI artifacts provide a traceable release that can be reviewed and approved.
- Cryptographic signatures let developers verify publisher identity and content integrity against a trusted NVIDIA signing key.
- SkillEvaluator supplies automated quality, security, and performance evaluation before signing.
- The open standards and specifications promote secure, interoperable distribution of AI agentic artifacts across ecosystems.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/08/AI-Agent-Skills-1024x576.png)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/09/nvflare-featured-660x370.jpg)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2024/06/group-working-with-laptop-660x370.jpg)

#NVIDIA #AIplugins #OCI #SkillEvaluator

---

*Source: [Making Agentic Artifact Distribution More Secure with Verifiable, OCI-Packaged Skills | NVIDIA Technical Blog](https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/)*
