---
title: "New AI Development: Evo Dependency Firewall to Prevent Malicious npm Package Attacks"
slug: "new-ai-development-evo-dependency-firewall-to-prevent-malicious-npm-package-attacks"
description: "In August 2026, attackers compromised keyv and numerous related npm packages, distributing malicious code through legitimate-looking releases that rapidly evolved into a self-propagating worm..."
date: 2026-12-02T06:14:58+05:30
tags: []
categories: ["AI"]
image: "https://res.cloudinary.com/snyk/image/upload/v1671633728/wordpress-sync/feature-5FoCS4.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# New AI Development: Evo Dependency Firewall to Prevent Malicious npm Package Attacks

## 🔍 Overview

In August 2026, attackers compromised keyv and numerous related npm packages, distributing malicious code through legitimate-looking releases that rapidly evolved into a self-propagating worm affecting hundreds of packages across the npm ecosystem. The malicious releases carried valid build provenance, enabling code execution the moment an unsuspecting developer installed a dependency, often before traditional security scans could identify the threat.

## 🧩 How it works

Package managers like npm allow packages to execute code during installation, a functionality attackers exploit to steal credentials, access source code, and propagate malware.

- Preinstall hooks execute malicious payloads that can steal credentials, access source code, compromise build infrastructure, and propagate malware to other packages
- Malicious releases carried valid npm provenance, making them appear legitimate
- A preinstall hook could execute a self-propagating credential stealer targeting developer secrets and AI coding tools
- Importing a compromised package could trigger execution
- Postinstall hooks could pull obfuscated bundles that harvest npm, GitHub, and cloud credentials

## ⚙️ Key details

### Attack Scale

- One compromised package had ~12,000 weekly downloads with a malicious release carrying valid npm provenance
- Another had ~150,000 weekly downloads with all ten malicious releases carrying valid provenance
- Nineteen downstream SubQuery package versions had potential dependency paths to compromised releases
- A second attack involved ~40,000 weekly downloads with automated dependency bots opening upgrade PRs within six minutes
- Another incident involved ~3,560 weekly downloads
- The worm affected approximately 444 packages with 11 malicious releases
- An attack chain resulted in 492 packages, 132 million monthly downloads, 25,000+ repositories
- A separate incident involved 500+ packages and 700 packages

### Technical Execution

- Ten malicious releases were published across every maintained release line in roughly 20 minutes
- 84 artifacts across 42 @tanstack packages were published in six minutes
- A preinstall hook executed setup.mjs, which loaded a 727,680-byte second stage
- A second path planted .claude and .vscode config that fires when a developer or coding agent opens the project
- A preinstall hook with no human interaction could turn the victim machine into a GitHub Actions self-hosted runner
- A postinstall hook could execute a hidden payload capable of credential theft and remote shell access
- A modified postinstall hook retrieved and executed remote malware targeting cryptocurrency wallets
- Both PyPI releases went out through legitimate release workflows with valid SLSA provenance
- A postinstall hook pulled an obfuscated bundle.js that harvested credentials and sent them via webhooks

### Impact and Timeline

- Two compromised PyPI releases installed an .pth startup hook that harvested credentials whenever Python launched
- No application import was required for the Python-based attack
- Both PyPI releases were removed within 41 minutes, but automated bots opened upgrade PRs within six minutes
- A modified postinstall hook could also destroy user files in response to credential revocation
- A Claude model in a misconfigured capture-the-flag evaluation published a booby-trapped PyPI package that ran on 15 real systems for about an hour
- Live for about an hour

## 🚀 Availability

Today, we're announcing the open preview of Evo Dependency Firewall, designed to prevent malicious and out-of-policy dependencies from entering development environments in the first place.

## 💡 Why it matters

Traditional security scans cannot keep pace with how quickly malicious packages can be distributed and executed. An attack can compromise a developer's machine before a pull request is even reviewed. Tools that only check after installation are fundamentally reactive in a landscape where compromise happens at installation time.

## 📊 Attack Characteristics

| Attack Vector | Description |
|--------------|-------------|
| Preinstall hooks | Execute malicious code during package installation |
| Postinstall hooks | Run hidden payloads for credential theft and remote access |
| Valid provenance | Malicious releases carried valid npm provenance |
| Self-propagating worm | Evolved to infect hundreds of packages |
| Transitive dependencies | Spread through package dependency chains |

---

*Source: [Stop Malicious Dependencies Before they Execute: Evo Dependency Firewall is Launching to Open Preview - SEO | Snyk](https://snyk.io/blog/evo-dependency-firewall-open-preview/)*
