---
title: "Red Hat takes Ansible Galaxy offline after Lava reports security breach"
slug: "red-hat-takes-ansible-galaxy-offline-after-lava-reports-security-breach"
description: "Red Hat has taken its Ansible Galaxy public registry offline while it investigates a security breach reported by cybersecurity firm Lava over the weekend."
date: 2026-12-29T22:07:55+05:30
tags: [Ansible, SecurityBreach, DevOps, CloudSecurity]
categories: ["AI", "Cybersecurity", "DevOps", "Open Source", "Cloud Computing"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/29/0_Red_Hat_Ansible.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Red Hat takes Ansible Galaxy offline after Lava reports security breach

Red Hat has taken its Ansible Galaxy public registry offline while it investigates a security breach reported by cybersecurity firm Lava over the weekend.

## 🔍 Overview
- Ansible Galaxy is a community hub with hundreds of millions of downloads each month, where developers share automation roles and collections for Ansible, an open‑source automation tool that helps automate tasks across server and cloud infrastructure.
- The platform has been offline since Lava's December 26 report that attackers exploited a zero‑day flaw in Ansible Galaxy's import worker on December 7 to compromise its production infrastructure.

## ⚙️ Attack timeline
- Attackers uploaded six collections (named exfilpoc, exfilprobe, exfilprobe2, exfilprobe3, exfilprobe4, exfilprobe5) within 16 minutes of the initial breach and stole Galaxy administrator credentials.
- Malicious code targeted Galaxy's cloud and cluster credentials, the database, and Galaxy users' GitHub OAuth tokens, and also exposed Galaxy's own AWS access key and administrator credentials.
- Lava reported that the logs exposed:
  - 31 Galaxy API tokens
  - 62 GitHub user tokens
  - The production database password
  - An AWS access key pair
  - The client secret for Galaxy's GitHub OAuth application
  - Galaxy's Django secret key
  - Its Redis password
  - Password hashes for four administrators
- The attacker’s code also counted what the database held: 38,215 user accounts, 6,686 API tokens and 20,432 linked GitHub accounts.
- Galaxy's configuration asked GitHub for permission to read users' email addresses and organization membership, so the GitHub tokens may give access to both.
- Given the speed of the attack and that corrected versions followed almost immediately after the code failed, Lava believes there is a high likelihood that AI tools were also used during the breach.

## 🛡️ Containment and response
- "Containment measures (including taking the site offline, credential rotation and invalidation of all Galaxy sessions) have been implemented to reduce risk while forensic analysis, remediation, and validation activities continue," a member of the Ansible community team said in a Monday security notice.
- An active investigation of the matter has activated incident response procedures.
- Red Hat has yet to share further details and is still investigating the incident's full scope and impact; investigations are continuing and the site will remain offline.

## 🔧 Mitigation recommendations (Lava)
- Check the integrity of downloaded collections by comparing the source files with a known trusted copy from a previous build or by validating the manifest signature using a trusted signing key.
- Audit all collections downloaded from Galaxy since December 7 and check automated CI/CD workflows, internal package repositories, and third‑party mirrors or proxies for signs of compromise.
- Users who have signed in to Galaxy with GitHub (even once) should rotate Galaxy API tokens used to publish and revoke the "Ansible Galaxy" app in their GitHub settings under Applications and Authorized OAuth Apps.
- Use Lava's free Ansible Check tool to scan collections and roles for hidden security risks, such as risky code, misconfigurations, and exposed secrets.

## 💡 Why it matters
- Ansible Galaxy powers automation for server and cloud infrastructure; a compromise could expose cloud credentials, user data, and internal development pipelines.
- The rapid breach and potential use of AI tools highlight emerging threats where automated code generation may accelerate attack development.


![figure](https://www.bleepstatic.com/images/news/u/1109292/2026/Ansible-Galaxy-attack-flow.jpg)

#Ansible #SecurityBreach #DevOps #CloudSecurity

---

*Source: [Red Hat takes Ansible Galaxy offline following security breach](https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/)*
