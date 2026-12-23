---
title: "JFrog and Vercel address mass malicious AI skill campaign targeting Windows"
slug: "jfrog-and-vercel-address-mass-malicious-ai-skill-campaign-targeting-windows"
description: "Threat actors flooded the top of Vercel's skills.sh rankings with thousands of malicious AI agent skills designed to deliver Windows malware. These fake skills were designed to steal browser data,..."
date: 2026-12-23T12:07:02+05:30
tags: [SupplyChainSecurity, AIagents, Malware, Vercel, JFrog]
categories: ["AI", "Cybersecurity", "AI Agents", "Cloud Infrastructure", "Threat Intelligence"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/22/crates.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# JFrog and Vercel address mass malicious AI skill campaign targeting Windows

Threat actors flooded the top of Vercel's skills.sh rankings with thousands of malicious AI agent skills designed to deliver Windows malware. These fake skills were designed to steal browser data, cryptocurrency wallets, and Steam and Roblox sessions. Vercel removed the malicious skills that impersonated popular, legitimate ones on the Hot and Trending lists, and JFrog detected the massive campaign after its scanner flagged a malicious skill.

## 🔍 Overview

The campaign, tracked by JFrog researchers as 'LeaderboardCoup', involved 9,100 malicious AI agent skills distributed through the skills.sh directory. The distribution used two channels: 3,778 skills hosted across 33 surge.sh websites and 5,327 skills associated with 448 GitHub repositories with names ending in “-kit.” The download count for skills from surge.sh was 101 million, although researchers suspect this number was likely artificially inflated. All 3,778 skills from surge.sh lacked audit results, and many of the GitHub-hosted malicious skills received safe ratings.

## 🧩 How it works

The fake skills instructed users’ coding agents to execute a seemingly legitimate diagnostics script that concealed a malware loader. This loader downloaded an info-stealer disguised as a graphics utility named ‘dxgibudget.exe,’ which targeted browser passwords, session cookies, and cryptocurrency wallet data on Windows systems. The malware can also capture screenshots, clipboard contents, system information, and Steam and Roblox sessions. The information stealer uses the EtherHiding technique to retrieve its command-and-control (C2) address from an Ethereum smart contract, providing resistance to takedowns. This same smart contract was used in a previously documented infostealer campaign involving fake game cheats hosted on Hugging Face Spaces.

## ⚙️ Key details

Vercel acknowledged that its security auditing system failed to flag the malicious content and is working to improve its scanning. The company has removed and blocked surge.sh sources from its platform and is investigating additional GitHub-hosted skills. Vercel has also introduced a warning for skills that haven’t been scanned for security yet.

## 💡 Why it matters

Vercel and JFrog recommend that users review installation sources in their shell history against the list of affected sources and remove any matches. Users are advised to review SKILL.md files for instructions that lead to the execution of a script. Where impact is confirmed, users should isolate compromised machines, reset passwords, revoke sessions, and rotate API keys and authentication tokens. Cryptocurrency funds at risk should be moved to new wallets created on clean devices.

| Skill Distribution Channel | Count | Notes |
| :--- | :--- | :--- |
| surge.sh websites | 3,778 | Hosted across 33 websites; lacked audit results |
| GitHub repositories | 5,327 | Associated with 448 repos ending in “-kit”; many received safe ratings |

![figure](https://www.bleepstatic.com/images/news/u/1220909/2026/December/stealer.jpg)

#SupplyChainSecurity #AIagents #Malware #Vercel #JFrog

---

*Source: [Vercel removes 9,100 malicious AI skills stealing Windows credentials](https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/)*
