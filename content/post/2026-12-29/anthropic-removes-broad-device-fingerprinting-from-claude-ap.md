---
title: "Anthropic Removes Broad Device Fingerprinting from Claude Apps"
slug: "anthropic-removes-broad-device-fingerprinting-from-claude-apps"
description: "Anthropic has confirmed the removal of a device-fingerprinting mechanism from Claude Desktop and is deleting the data collected during its active test period. The decision follows the discovery of an..."
date: 2026-12-29T22:07:55+05:30
tags: [Anthropic, ClaudeAI, Privacy, Security, DataCollection]
categories: ["AI", "AI Ethics", "Cybersecurity", "Software Updates", "Data Privacy"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/29/anthropic.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Anthropic Removes Broad Device Fingerprinting from Claude Apps

Anthropic has confirmed the removal of a device-fingerprinting mechanism from Claude Desktop and is deleting the data collected during its active test period. The decision follows the discovery of an inactive scanning component, identified as "Umber Finch," by a Chinese software developer.

## 🔍 Overview
The component was part of a fraud-prevention experiment intended to curb account abuse, specifically the mass registration of fake accounts and their reselling to banned users or users in unsupported regions. According to Anthropic, the module operated between December 15 and 27. The company noted that while the intention was to gather limited data to prevent abuse, the implementation was broader than necessary.

## 🧩 How It Works
The scanner, named Umber Finch (umber-finch.bin), was present in encrypted form in Claude Desktop for Windows and macOS. It collected various host device details:
* Device identifiers, including machine IDs, hardware serial numbers, and TPM public keys
* Hardware specifications, including CPU, RAM, GPU, and disk models
* Operating system version, disk encryption status, and antivirus status
* Network configuration, including VPN and proxy usage
* Time zone, language, and country
* Remote access and organizational device management status
* Presence of tools used to disguise device identities

Anthropic clarified that the code did not read users' conversations, documents, or typed input, and it did not allow for control of their computers.

## ⚙️ Key Details
* **Affected Plans:** Less than 10% of users on Free, Pro, Max, and Ultra plans were affected.
* **Excluded Groups:** Team, Enterprise, API, Claude for Government, third-party installations, and Claude Code terminal users were excluded from the test.
* **Mobile Impact:** The same functionality existed in Claude's iOS and Android apps.
* **Removal Status:** The data collection mechanism has been disabled for all users, and data is being deleted except where legally required to retain it.

## 🚀 How to Remove Inactive Code
Older versions of the app still contain the scanning code in an inactive state. Users can eliminate it by updating to the latest version of Claude Code.
* **macOS and Windows:** Update to version 20.3155.2 (occurs automatically).
* **Linux:** Users who installed via apt should run `sudo apt update && sudo apt upgrade`.
* **Mobile:** The inactive code will be removed in upcoming updates.

## 💡 Why It Matters
Anthropic’s Addy Osmani apologized for the extensive data collection, acknowledging that the lack of public communication and the broad data gathering undermined user trust. The incident highlights the risks of implementing security measures that exceed their stated scope without proper user transparency.

#Anthropic #ClaudeAI #Privacy #Security #DataCollection

---

*Source: [Hidden Claude Code data collector used on less than 10% of users](https://www.bleepingcomputer.com/news/security/anthropic-says-hidden-claude-code-data-collector-impacts-10-percent-of-users/)*
