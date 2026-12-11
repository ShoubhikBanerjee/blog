---
title: "GitHub Completes Review of May 2026 Internal Repository Data Exfiltration Incident"
slug: "github-completes-review-of-may-2026-internal-repository-data-exfiltration-incident"
description: "GitHub has completed an extensive review of a May 2026 data exfiltration incident involving a malicious Visual Studio Code extension. The investigation details the root cause, impact, and actions..."
date: 2026-12-11T12:10:48+05:30
tags: [GitHub, Cybersecurity, SupplyChainAttack, VSCode, DataExfiltration]
categories: ["AI", "Cybersecurity", "Software Development", "Enterprise Software"]
image: "https://blog.github.com/media/blog/update-on-the-may-2026-github-security-incident/header.png"
author: "Shoubhik Banerjee"
draft: false
---

# GitHub Completes Review of May 2026 Internal Repository Data Exfiltration Incident

GitHub has completed an extensive review of a May 2026 data exfiltration incident involving a malicious Visual Studio Code extension. The investigation details the root cause, impact, and actions taken to secure systems, confirming that no customer-hosted repositories or environments were accessed by the attacker.

## 🔍 Incident root cause and execution

* **Initial Compromise:** On May 18, 2026, a malicious version (v18.95.0) of the open-source Visual Studio Code extension Nx Console (`nrwl.angular-console`) was published to the Visual Studio Marketplace as part of a broader supply-chain attack against the Nx ecosystem.
* **Credential Theft:** A GitHub employee's installed Nx Console extension updated automatically to the malicious version. At approximately 15:21 UTC, the extension harvested the employee's GitHub CLI OAuth token and transmitted it to attacker-controlled infrastructure.
* **Exfiltration Activity:** Within minutes, the attacker used the stolen token and associated credentials to copy approximately 4,300 GitHub-internal repositories (revised from an initial estimate of 3,800). The attacker also executed unauthorized GitHub Actions workflows in 11 internal repositories to extract available secrets, querying GitHub's internal API and Slack workspace.
* **Containment:** GitHub contained the activity as of May 23, 2026.

## ⚙️ Impact on internal and customer data

* **Customer Environments:** The investigation found no evidence that the attacker accessed customer enterprises, organizations, repositories, or the data stored within them.
* **Internal Repositories:** A third-party firm reviewed the copied repository content and identified a limited amount of customer-provided operational and administrative information, which included personal details such as names and business contact details.
* **Customer Notification:** Following the review, the GitHub Security team directly notified affected enterprise customers on December 10, 2026. Organizations whose designated security contacts were not notified had no customer-provided information identified in the reviewed data.

## 🛠️ Actions taken and administrator guidance

* **Credential Rotation:** In May 2026, GitHub revoked and rotated all potentially exposed credentials, including the GitHub Enterprise Server (GHES) update-package signing key.
* **GHES Administrators:** GHES administrators should follow the guidance originally published on May 26, 2026, to rotate GPG public keys in their instances.
* **Nx Console Users:** Developers and organizations using Nx Console should verify that version 18.95.0 was never installed. If version 18.95.0 was installed, users should follow the Nx advisory and rotate any credentials available on that machine.
* **General Customers:** Most customers do not need to take any action unless specifically notified by GitHub.

![figure](https://blog.github.com/images/categories/security.png)

#GitHub #Cybersecurity #SupplyChainAttack #VSCode #DataExfiltration

---

*Source: [Update on the May 2026 GitHub security incident](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)*
