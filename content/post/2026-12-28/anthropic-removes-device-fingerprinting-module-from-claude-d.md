---
title: "Anthropic Removes Device‑Fingerprinting Module from Claude Desktop"
slug: "anthropic-removes-devicefingerprinting-module-from-claude-desktop"
description: "Anthropic has disabled a device‑fingerprinting mechanism in Claude Desktop after a researcher uncovered an extensive data‑collection module called Umber Finch."
date: 2026-12-28T22:12:55+05:30
tags: [Anthropic, ClaudeDesktop, DataPrivacy, AICompliance, DeviceFingerprinting]
categories: ["AI", "Artificial Intelligence", "Computer Security", "Privacy", "Software Development"]
image: "https://www.bleepstatic.com/content/hl-images/2026/10/12/anthropic.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Anthropic Removes Device‑Fingerprinting Module from Claude Desktop

Anthropic has disabled a device‑fingerprinting mechanism in Claude Desktop after a researcher uncovered an extensive data‑collection module called Umber Finch.

## 🔍 Discovery
- A Chinese software developer reverse‑engineered Claude Desktop version 20.3155.1, the most recent Windows version at the time.
- The researcher uncovered an undocumented component called **Umber Finch**.
- The component scanned systems for more than 120 data points.
- Wild Variable found that the scanning component (resources/umber‑finch.bin) performed 153 native system queries and generated a report containing 136 data fields.

## 🧩 How it Works
- The Umber Finch component activated after user authentication.
- According to Wild Variable, it could be remotely controlled by Anthropic’s servers to specify which types of data to collect from the system.
- The collected information extended well beyond conventional application telemetry, encompassing persistent machine identifiers, security software, and user session activity.
- The researcher also found keyboard and mouse activity counters, but saw no evidence of actual keystroke or mouse input recording.
- The client submitted 20 information fields in an 8,291‑byte encrypted report, as captured on December 25.

## ⚙️ Key Details
- Addy Osmani, a member of Anthropic’s technical staff working on Claude Code, confirmed that the data‑collection module was present, but said it was enabled only for some accounts, as part of a test designed to identify Claude access resellers.
- The mechanism did not read users’ chats.
- The test has been terminated.
- Anthropic’s engineer promised to share more information on how the data collection module works if the company decided to make it part of its broader abuse‑prevention strategy.
- The scanner may not activate in third‑party deployment mode or when data retention or data compliance policies prevent this sort of data collection activity.
- According to a technical report published under the LiteLoaderCC repository on GitHub, Anthropic’s device_check_token API endpoint returns a grant containing the key that unlocks a device‑check program already bundled with Claude Desktop.
- The program collects system information, which the app sends to Anthropic as an encrypted payload, alongside other data reported directly.

## 📦 Availability
- Earlier today, the LiteLoaderCC project confirmed that version 20.3155.2 of the official Claude Desktop application no longer included the Umber Finch module.
- "It has now been confirmed that the device check module has been removed from both the Windows and macOS versions of Claude desktop client 20.3155.2," the project maintainer said, adding that it was not found in the Linux version.
- BleepingComputer has contacted Anthropic for more information on the deployment of the module and the number of accounts it was activated for, but we have not received a response from Anthropic by publication time.

## 💡 Why it Matters
- The discovery highlights privacy concerns around AI desktop clients.
- It shows Anthropic’s approach to abuse prevention via device fingerprinting, which has now been removed from the latest release.
- The incident demonstrates how internal testing can surface unexpected data collection practices.

## 📊 Quick Reference Table
| Component | Purpose |
|---|---|
| Umber Finch | Undocumented data‑collection module |
| device_check_token API | Returns grant that unlocks device‑check program |
| resources/umber‑finch.bin | Scanning component performing system queries |


#Anthropic #ClaudeDesktop #DataPrivacy #AICompliance #DeviceFingerprinting

---

*Source: [Anthropic removes Claude app system scanner after privacy backlash](https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/)*
