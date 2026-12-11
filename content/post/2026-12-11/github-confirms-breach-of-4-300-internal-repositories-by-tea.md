---
title: "GitHub confirms breach of 4,300 internal repositories by TeamPCP"
slug: "github-confirms-breach-of-4-300-internal-repositories-by-teampcp"
description: "GitHub reported that threat actors breached approximately 4,300 internal repositories in a security incident that occurred in May 2026. The breach originated from a malicious version of the Nx..."
date: 2026-12-11T22:18:39+05:30
tags: [GitHub, TeamPCP, SupplyChainAttack, Cybersecurity, NPM]
categories: ["AI", "Cybersecurity", "Software Development", "Supply Chain Security", "Incident Response"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/11/GitHub.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# GitHub confirms breach of 4,300 internal repositories by TeamPCP

GitHub reported that threat actors breached approximately 4,300 internal repositories in a security incident that occurred in May 2026. The breach originated from a malicious version of the Nx Console third-party Visual Studio Code extension, which was compromised during the TanStack npm supply-chain attack.

## 🔍 Attack Vector and Initial Access
In late May, GitHub disclosed that threat actors used a GitHub CLI OAuth token stolen from an employee's laptop. The token was accessed via the compromised Nx Console extension. The company disclosed the security breach on May 20, four days after the hackers gained access to the employee's laptop, noting it was investigating claims of unauthorized access to its internal repositories.

## ⚙️ Investigation Findings
On Thursday, GitHub CISO Alexis Wales announced that a follow-up investigation found the attackers copied "approximately 4,300 internal repositories." The investigation also determined that the attackers ran unauthorized GitHub Actions workflows in 11 internal repositories to extract the secrets available to those workflows. The activity was assessed as limited to the exfiltration of GitHub-internal repositories and querying the internal GitHub API and Slack workspace for secrets. GitHub confirmed that no data hosted within customer enterprises, organizations, or repositories was impacted, and there was no evidence that the attacker accessed customer data. Earlier, on May 20, the company had confirmed that roughly 3,800 GitHub-internal repositories were breached and revoked potentially exposed credentials and a private key used to sign GitHub Enterprise Server (GHES) updates.

## 🕵️ Attribution and TeamPCP Claims
While GitHub has not yet attributed the May breach, the TeamPCP cybercrime group claimed access to GitHub source code and "~4,000 repos of private code" on the Breached forum one day before GitHub disclosed the breach. TeamPCP requested at least $50,000 for the stolen data. TeamPCP is a hacking group known for supply-chain attacks targeting open-source software and developer platforms. The group has previously been linked to attacks against PyPI, NPM, GitHub, and Docker, as well as the "Mini Shai-Hulud" supply chain campaign. According to the Australian Federal Police (AFP), the FBI, and Western Australia Police, TeamPCP's malicious code potentially led to breaches at over 1,000 organizations worldwide. In August, Australian authorities arrested and charged two suspects accused of being part of the TeamPCP hacking group.

## 📊 Impact and Context
GitHub's cloud-based platform is used by more than 180 million developers who contribute to over 420 million code repositories. The platform serves more than 4 million organizations, including 90% of the Fortune 100. The estimated remediation costs from TeamPCP-linked attacks are in the hundreds of millions of dollars.

![figure](https://www.bleepstatic.com/images/news/u/1109292/2026/TeamPCP-GitHub-breach-claims-Breached-entry.jpg)

#GitHub #TeamPCP #SupplyChainAttack #Cybersecurity #NPM

---

*Source: [GitHub says hackers breached 4,300 internal repos in May incident](https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/)*
