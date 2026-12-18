---
title: "1Password reports developer device compromise led to November data breach"
slug: "1password-reports-developer-device-compromise-led-to-november-data-breach"
description: "Attackers who stole customer data in a November breach first infected a 1Password developer's personal computer with malware through a fake job interview process."
date: 2026-12-18T22:09:11+05:30
tags: [1Password, DataBreach, CyberSecurity, IncidentResponse, Phishing]
categories: ["AI", "Cybersecurity", "Data Security", "Incident Response", "Identity and Access Management"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/18/1Password.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# 1Password reports developer device compromise led to November data breach

## 🔍 Overview

Attackers who stole customer data in a November breach first infected a 1Password developer's personal computer with malware through a fake job interview process.

## 🧩 How it worked

- A "recruiter" contacted a developer on LinkedIn in early November about a backend job at a large European fintech company
- The developer participated in a "live coding challenge" and downloaded a repository onto their personal computer on November 14
- That download included the threat actor's malicious code
- The threat actors leveraged an established SSH connection to pivot to the developer's 1Password Linux device, which had partial security tooling deployed
- They stole the developer's GitHub CLI OAuth token for 1Password's internal GitHub organization and used it to clone private repositories, steal CI/CD secrets, and GitHub App private keys
- The attackers pushed a new tag with misconfigured tag protection rules that bypassed approval, causing the pipeline to deploy the code to production
- The malicious code added a database export, changed an API path, removed steps such as tests from the release workflow, and wrote database rows as files into the customer file-attachments bucket
- The code took over an existing route that returned 24-hour download links signed with the service's own CDN key, allowing attackers to download files through the CDN without connecting directly to the database or storage

## ⚙️ Key details

### Stolen data:

| Item | Description |
|---|---|  
| Names and email addresses | Customer personal information |
| Account and user IDs | Internal identifiers |
| SRP protocol parameters | Secure Remote Password protocol details |
| Tokens | Invitation, provisioning, and account recovery tokens |
| Internal account metadata | System metadata |

### Response and mitigation:

- 1Password incident responders rolled back the service
- Suspended the compromised continuous delivery tool
- Disabled the compromised account, revoked the stolen token, and rotated every internal credential that may have been exposed

### Scope and impact:

- Attackers exfiltrated data only from the US environment (1Password.com)
- Canadian (1Password.ca), European (1Password.eu), and other environments were unaffected due to separate infrastructure
- No customer encrypted vaults were stolen
- The stolen information cannot give someone access to an account or vault data
- No evidence of account takeover using the data was found

## 💡 Why it matters

- 1Password's zero-knowledge architecture ensures that devices encrypt vault contents before they reach servers, and the company does not hold decryption keys
- Even if a threat actor had accessed an encrypted vault, they would not be able to decrypt it
- The stolen information could be used in phishing campaigns to target known users with emails impersonating 1Password
- Users should be suspicious of messages claiming they need to secure accounts, reset passwords, or verify information in response to the breach
- Users should access accounts directly through the 1Password app or website and never share passwords, Secret Keys, or verification codes

## 📝 Timeline

| Date | Event |
|---|---|  
| Early November | Recruiter contacts developer on LinkedIn |
| November 14 | Developer downloads repository with malicious code |
| November (late) | Company discloses data breach |
| Thursday | Company publishes root cause analysis |

## 🔐 Security architecture

The malicious code exploited a route that returned 24-hour download links signed with the service's own CDN key, allowing attackers to download files through the CDN without ever connecting directly to the database or storage. This bypassed the need for direct database or storage access, using the legitimate CDN infrastructure against the company.

![figure](https://www.bleepstatic.com/c/w/SecOps-Playbook-IR-Bundle-970.jpg)

![figure](https://www.bleepstatic.com/c/w/IR-Starter-Pack_970.jpg)

#1Password #DataBreach #CyberSecurity #IncidentResponse #Phishing

---

*Source: [1Password links November security breach to fake job interview](https://www.bleepingcomputer.com/news/security/1password-links-november-security-breach-to-fake-job-interview/)*
