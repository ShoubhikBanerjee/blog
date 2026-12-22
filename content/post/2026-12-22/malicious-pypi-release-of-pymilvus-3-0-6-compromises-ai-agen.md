---
title: "Malicious PyPI Release of pymilvus 3.0.6 Compromises AI Agent Credentials"
slug: "malicious-pypi-release-of-pymilvus-3-0-6-compromises-ai-agent-credentials"
description: "On Tuesday, December 22, a GitHub account named sre-ci-robot pushed an unsigned commit to the master branch of milvus-io/pymilvus and published a malicious release, resulting in a credential stealer..."
date: 2026-12-22T18:09:56+05:30
tags: [SupplyChain, PyPI, CredentialStealer, Security, AIagents]
categories: ["AI", "Cybersecurity", "DevSecOps", "AI Tools", "Supply Chain Security"]
image: "https://res.cloudinary.com/snyk/image/upload/v1795082200/og-images/og-blog.png"
author: "Shoubhik Banerjee"
draft: false
---

# Malicious PyPI Release of pymilvus 3.0.6 Compromises AI Agent Credentials

On Tuesday, December 22, a GitHub account named sre-ci-robot pushed an unsigned commit to the master branch of milvus-io/pymilvus and published a malicious release, resulting in a credential stealer being distributed via PyPI.

## 🔍 Incident Timeline

The attack sequence began just before the malicious code was merged into the main branch:

*   **06:59:24 UTC**: sre-ci-robot forks the repository.
*   **07:02:13 UTC**: Opens PR #4035 from the branch `probe-inject`, containing the payload in the first commit.
*   **07:02:49 - 07:04:36 UTC**: The attacker manipulates commit signatures and empty commits to interact with the DCO bot, eventually deleting the branch and closing the PR unmerged.
*   **07:06:37 UTC**: Commit `89eb3cd11a` pushes the payload directly to `master` without a PR or signature.
*   **07:07:14 UTC**: The dev publish workflow uploads version `3.1.0rc122` to TestPyPI.
*   **07:24:01 - 07:24:24 UTC**: Tag `v3.0.6` is created and uploaded to PyPI via Trusted Publishing.
*   **07:25:43 UTC**: A revert commit lands on `master`.
*   **07:50 - 08:26 UTC**: PyPI stops listing 3.0.6, and the tag is removed from GitHub.

## 🧩 Payload Behavior

The commit message read `fix: module initialization update` and added 163 lines to the top of `pymilvus/__init__.py`. Anyone running `pip install -U pymilvus` within the next half-hour received a credential stealer that executed immediately upon importing the module. The payload collected:

*   Environment variables
*   Cloud and Kubernetes credentials
*   Git tokens
*   Shell history
*   Configuration directories for AI coding agents, including Claude Code, Codex, Gemini CLI, OpenCode, and OpenClaw

The collected data was POSTed to a hardcoded IP address. However, a bug in the payload caused it to crash before exfiltrating data. Snyk tracks this as SNYK-PYTHON-PYMILVUS-24652750 (CWE-506, Embedded Malicious Code).

## ⚙️ Attack Method and Bypasses

The attacker used the project's own merge bot, `sre-ci-robot`, which holds merge rights across other `milvus-io` and `zilliztech` repositories. The initial pull request attempt tripped the DCO bot and failed lint checks with 52 errors. The attacker fiddled with sign-off lines but could not bypass the requirement for a human reviewer. Consequently, the attacker bypassed these controls by pushing directly to `master`, where no reviewer is required and lint does not run. The release workflow uses PyPI Trusted Publishing, which exchanges a short-lived GitHub OIDC token for upload rights, meaning there was no long-lived `PYPI_TOKEN` to steal.

## 🚀 Mitigation and Impact

Estimates place the package at roughly 3.3 million monthly downloads. The last clean release was version 3.0.5. In response to the incident, maintainers:

*   Removed both releases from PyPI and TestPyPI.
*   Rotated the sre-ci-robot credentials.
*   Reset `master` to the commit before the attack.
*   Implemented a requirement for explicit approval from a designated maintainer before publishing to PyPI.

#SupplyChain #PyPI #CredentialStealer #Security #AIagents

---

*Source: [pymilvus 3.0.6 Supply Chain Attack Explained | Snyk](https://snyk.io/blog/pymilvus-pypi-compromise-credential-stealer/)*
