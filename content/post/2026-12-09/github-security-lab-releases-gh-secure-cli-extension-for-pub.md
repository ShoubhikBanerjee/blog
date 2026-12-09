---
title: "GitHub Security Lab releases gh secure CLI extension for public repositories"
slug: "github-security-lab-releases-gh-secure-cli-extension-for-public-repositories"
description: "The GitHub Security Lab has released gh secure, a free command line extension designed to configure core security settings for public repositories in a single pass. The tool enables administrators to..."
date: 2026-12-09T06:16:07+05:30
tags: [GitHub, Security, CLI, OpenSource, DevSecOps]
categories: ["AI", "Security", "Open Source", "Developer Tools"]
image: "https://blog.github.com/media/blog/secure-your-repository-in-two-minutes-gh-secure/header.png"
author: "Shoubhik Banerjee"
draft: false
---

# GitHub Security Lab releases gh secure CLI extension for public repositories

The GitHub Security Lab has released gh secure, a free command line extension designed to configure core security settings for public repositories in a single pass. The tool enables administrators to audit and enable security features without modifying source code.

## 🧩 How it works
To implement security settings, users can install the extension and run it using the following commands:

* Install: `gh extension install GitHubSecurityLab/gh-secure`
* Run: `gh secure --yes`

Users may preview all proposed changes without applying them by using the `--dry-run` option. If a repository already has active rulesets, the tool will provide a warning before attempting to enable legacy branch protection.

## ⚙️ Key details

The tool configures the following five security features:

| Feature | Function |
| :--- | :--- |
| Branch protection | Requires pull requests and reviews before merging to the main branch |
| Private vulnerability reporting | Creates a confidential channel for reporting vulnerabilities |
| Secret scanning | Checks repository history and blocks pushes containing supported secret types |
| Dependabot | Flags known vulnerabilities in dependencies and provides security updates |
| Code scanning | Scans code using CodeQL for security issues |

## 💡 Why it matters

Public repositories are at higher risk for secret exposure. By automating these settings, maintainers can ensure that critical protections—such as push protection and dependency monitoring—are active. The tool also covers unsafe GitHub Actions workflow patterns, which are a security concern due to the credentials attached to workflows.

![figure](https://blog.github.com/media/blog/secure-your-repository-in-two-minutes-gh-secure/image-gh-secure-features.png)

#GitHub #Security #CLI #OpenSource #DevSecOps

---

*Source: [Secure your repository in two minutes with gh secure](https://blog.github.com/security/secure-your-repository-in-two-minutes-gh-secure/)*
