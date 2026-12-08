---
title: "Hackers Compromise HashiCorp Bots to Steal Release Credentials"
slug: "hackers-compromise-hashicorp-bots-to-steal-release-credentials"
description: "Researchers at application security company Aikido reported that hackers compromised two HashiCorp bot accounts to execute credential-stealing workflows across 12 repositories. The attack likely..."
date: 2026-12-08T12:11:16+05:30
tags: [HashiCorp, Aikido, SupplyChain, Cybersecurity, Terraform]
categories: ["AI", "Cybersecurity", "Incident Response", "Software Supply Chain", "Cloud Infrastructure"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/07/key.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Hackers Compromise HashiCorp Bots to Steal Release Credentials

Researchers at application security company Aikido reported that hackers compromised two HashiCorp bot accounts to execute credential-stealing workflows across 12 repositories. The attack likely resulted in the theft of release-signing credentials, posing a risk to the integrity of future software releases from the infrastructure company.

## 🔍 Overview

The incident involved the exploitation of automation accounts in HashiCorp’s GitHub repositories. HashiCorp, which IBM acquired in February 2025 for $6.4 billion, provides critical cloud infrastructure and cybersecurity tools. The company serves over 4,800 customers, including 85% of the Fortune 500 firms such as Bloomberg, Comcast, Deutsche Bank, GitHub, JPMorgan Chase, Starbucks, and Vodafone.

## 🧩 How it works

According to Aikido, the attack unfolded on 5 December when two HashiCorp bot accounts, `hc-github-team-secure-vault-core` and `hashibot-web`, pushed branches to 12 HashiCorp repositories. These branches contained GitHub Actions workflows and Go tests designed to steal CI/CD secrets and cloud identity tokens. The attacker created temporary branches with malicious workflows and opened pull requests to trigger credential-stealing code in repository test jobs. Shortly afterward, most branches were deleted and pull requests closed.

The payloads were engineered to collect secrets and cloud authentication tokens, sending them to external servers and webhooks. To bypass GitHub's secret-masking mechanism, the attackers used public job logs as an exfiltration channel, encoding stolen secrets in Base64 or hexadecimal.

## ⚙️ Key details

Aikido stated that the attacker successfully exfiltrated credentials from at least six repositories. The stolen items include:

- Production and staging release keys
- Signing service credentials
- An Artifactory token
- A Terraform Registry synchronization token
- Multiple GitHub tokens
- A Vercel API token

The Vercel API token could be used to modify download links and installation instructions on HashiCorp's developer website. While Aikido noted no malicious code was pushed to users through default branches, release branches, published software releases, or the production developer website, the theft of release-signing credentials means future releases with a valid digital signature should not be automatically trusted.

| Repository Affected | Description |
| :--- | :--- |
| HashiCorp Vault | Secrets management solution |
| Packer | Machine image creation tool |
| Terraform AWS provider | Part of the Terraform cloud management platform |
| Terraform Google provider | Part of the Terraform cloud management platform |
| Terraform Azure provider | Part of the Terraform cloud management platform |
| HashiCorp developer portal | Portal for developers |

## 💡 Why it matters

Because these credentials could be used to build, sign, and distribute malicious software releases through HashiCorp’s official distribution channels, Aikido recommends that users pin existing software versions, suspend automatic upgrades, retain Terraform lock files, and avoid installing new releases until HashiCorp confirms it has rotated the exposed credentials and remediated the incident. As of writing, neither HashiCorp nor IBM has released a public statement on the incident, and BleepingComputer has not received a response to its request for comment.

#HashiCorp #Aikido #SupplyChain #Cybersecurity #Terraform

---

*Source: [HashiCorp GitHub breach exposes keys used to publish software](https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/)*
