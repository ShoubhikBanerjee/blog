---
title: "0security releases open-source AI agents for code and dependency auditing"
slug: "0security-releases-open-source-ai-agents-for-code-and-dependency-auditing"
description: "0security is an open-source software package that deploys persistent AI security agents designed to find and fix security risks across any tech stack. The tool works with any model provider and can..."
date: 2026-12-05T06:14:28+05:30
tags: [AISecurity, OpenSource, DevSecOps, CodeReview, DependencyAuditing]
categories: ["AI", "AI Security", "Developer Tools", "Open Source", "DevSecOps"]
image: "https://avatars.githubusercontent.com/u/274613126?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# 0security releases open-source AI agents for code and dependency auditing

0security is an open-source software package that deploys persistent AI security agents designed to find and fix security risks across any tech stack. The tool works with any model provider and can run anywhere, including Windows and Docker environments.

## 🧩 How it works

The system uses a static analysis engine called `foxguard` to scan folders and print reports before a model reads the code. Large repositories are reviewed in batches that can be resumed. Findings are managed in a single list where users can import SARIF or GitHub alerts, triage issues, accept risks with an expiry, and export results.

## ⚙️ Key details

- **Installation:** The installer adds the command as `0security` (alias `0`) and does not edit shell startup files.
- **Remediation:** Fixes are generated as pull requests with one branch per finding. The tool runs user tests first and never pushes to the base branch.
- **Dependency Auditing:** Generates an SBOM to check for advisories, malicious packages, newer versions, and license problems.
- **AI App Checks:** Inspects LLM apps, MCP servers, model files, AI coding tool configuration, and live model endpoints.
- **Integration:** Includes a GitHub Action plus templates for GitLab, Bitbucket, Jenkins, and Azure Pipelines.
- **Sentinels:** Runs standing jobs on a schedule or via webhook.
- **Network:** Can run with no outbound network except for the model connection.
- **Output:** Produces evidence in a single folder containing findings, SARIF, SBOM, and optional signed reports with CRA drafts.

## 🚀 Availability

- **Platforms:** Windows, Docker, and source installs are documented in the official docs.
- **Enterprise Features:** Server mode with OIDC, shared findings, SAML, SCIM, and audit logs are available under an enterprise license.
- **Console:** Run `0security` to access an optional web console.
- **Cost:** The initial scan stops at a $5 budget.

#AISecurity #OpenSource #DevSecOps #CodeReview #DependencyAuditing

---

*Source: [0sec-labs/0security](https://github.com/0sec-labs/0security)*
