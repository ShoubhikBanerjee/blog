---
title: "Emperador ransomware group deploys Microsoft-signed SystemKiller tool"
slug: "emperador-ransomware-group-deploys-microsoft-signed-systemkiller-tool"
description: "A ransomware group identified as Emperador is using a custom, Microsoft-signed tool called SystemKiller to disable security products from at least 30 vendors before encrypting files. The group has..."
date: 2026-12-09T18:13:32+05:30
tags: [ransomware, Emperador, SystemKiller, Symantec, BYOVD, cybersecurity]
categories: ["AI", "Cybersecurity", "Ransomware", "Malware Analysis", "Threat Intelligence"]
image: "https://www.bleepstatic.com/content/hl-images/2026/11/03/Hacker-ransomware.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Emperador ransomware group deploys Microsoft-signed SystemKiller tool

A ransomware group identified as Emperador is using a custom, Microsoft-signed tool called SystemKiller to disable security products from at least 30 vendors before encrypting files. The group has been active since at least August and has listed 63 victims on its data leak site. According to the threat actors' manifesto, Emperador is an apolitical Ransomware-as-a-Service (RaaS) group comprising different nationalities that provides ransomware to affiliates.

## 🔍 Overview
- **Group Name:** Emperador
- **Status:** Active since at least August
- **Model:** Ransomware-as-a-Service (RaaS)
- **Recent Activity:** Breached a financial services company, then pivoted to a high-tech manufacturer in the same corporate group; claimed an attack against Nestlé
- **Scale:** 63 victims listed on the data leak site
- **Attribution:** Threat actors justify excluding certain CIS countries because many developers and affiliates are from the region

## 🧩 How SystemKiller Works
SystemKiller is a Bring Your Own Vulnerable Driver (BYOVD) tool used in at least three Emperador attacks. Symantec states it has not previously observed the tool in its telemetry or seen it documented in public reporting. The tool is a modified, extended version of the open-source tool DefenderKiller that uses a legitimate Microsoft-signed kernel driver (KSLDriver.sys) to gain kernel-mode access.

- **Function:** Abuses kernel access to disable hardcoded processes that match security tools and prevents them from restarting.
- **Mechanism:** Repeats the process termination every five seconds.
- **Targeting:** Contains a list of 1,210 hashed process names, of which 138 were identified by researchers.
- **Vendors Targeted:** Includes security tools from at least 30 vendors, including Microsoft, CrowdStrike, SentinelOne, Sophos, ESET, Kaspersky, McAfee, Trend Micro, and Bitdefender.

## ⚙️ Key Details of the Encryptor
- **Algorithm:** ChaCha20 encryption with a hardcoded 32-byte key and a per-file, randomly generated nonce.
- **Platforms:** Offers builds for both Windows and Linux.
- **Exclusions:** Excludes 12 countries in the CIS region.
- **Modes:** Supports both “full” and “partial” encryption.
- **Disables:** Backups, Windows shadow copies, Safe Mode, Task Manager, and the Registry Editor.
- **Services Terminated:** Database, backup, and Exchange services.
- **Network:** Encrypts network shares.
- **Performance:** Operators allege an average speed of 103.47s/100,000 files.
- **Ransom Demand:** Payment in Bitcoin or Monero, with threats to leak stolen files.

## 💡 Why It Matters
- Researchers in the Symantec Threat Hunter Team note that some scripts observed in Emperador incidents show patterns consistent with AI-assisted development, such as rapid iterative script revisions, though conclusive evidence of AI use was not found.
- Symantec has published a list of indicators of compromise (IoCs) extracted from the observed attacks.

![figure](https://www.bleepstatic.com/images/news/u/1220909/2026/December/Emperador.jpg)

#ransomware #Emperador #SystemKiller #Symantec #BYOVD #cybersecurity

---

*Source: [Emperador ransomware uses new SystemKiller tool to disable security](https://www.bleepingcomputer.com/news/security/emperador-ransomware-uses-new-systemkiller-tool-to-disable-security/)*
