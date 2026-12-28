---
title: "Defenders Can Distinguish Legitimate RMM Tools from Attackers Using a Four-Layer Model"
slug: "defenders-can-distinguish-legitimate-rmm-tools-from-attackers-using-a-four-layer-model"
description: "Across campaigns ranging from financially motivated cybercrime to espionage, attackers have observed deploying remote monitoring and management (RMM) clients to obtain the same control as a remote..."
date: 2026-12-28T22:12:55+05:30
tags: [Cybersecurity, RMM, ThreatIntelligence, MalwareAnalysis]
categories: ["AI", "Cybersecurity", "Threat Intelligence", "Malware", "Incident Response"]
image: "https://unit42.paloaltonetworks.com/wp-content/uploads/2026/12/05_Malware_Category_1920x900-3.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Defenders Can Distinguish Legitimate RMM Tools from Attackers Using a Four-Layer Model

Across campaigns ranging from financially motivated cybercrime to espionage, attackers have observed deploying remote monitoring and management (RMM) clients to obtain the same control as a remote access Trojan (RAT). This development highlights a consistent analytical method that allows defenders to distinguish between legitimate IT administration and malicious RMM abuse.

## 🔍 Overview
The core issue is that RMM tools are legitimate for authorized use. Signed by reputable vendors, their traffic is typically allowed by organizations, and they behave identically whether operated by an IT team or an attacker, making detection difficult in practice. Two recent intrusion sets captured in 2026 telemetry exemplify how different attackers exploit RMM tools:
* **CL-CRI-1313:** An active, financially motivated campaign involving automated operations.
* **CL-UNK-1332:** A precision hands-on-keyboard intrusion against a government entity in Southeast Asia.

## 🧩 How it works
To identify malicious misuse of legitimate RMM software, the analysis utilized a four-layer hunting model:
* **Context:** Is this tool expected on this host, for this user, in this organization?
* **Delivery:** Where did the tool come from and how was it installed?
* **Hiding:** How is the tool disguised or kept out of sight?
* **Impact:** What happened after the tool connected to the host?

Because individual RMM artifacts are rarely malicious in isolation, the evaluation of intrusions focused on operational circumstances across these layers. RMM tools allow administrators to monitor and operate computers remotely by connecting a client to a relay server.

## ⚙️ Key details
The two intrusion sets demonstrate distinct attack strategies:
* **CL-CRI-1313 (Financially Motivated):**
    * Since January 2026, attackers have operated a fake-download scheme infecting hundreds of victims globally.
    * Attackers distribute trojanized downloads of popular software that silently install a rogue RMM client.
    * The rogue client deploys a previously unknown mining-focused RAT named **Digger**, which manages cryptominers and steals credentials.
    * Over 100 look-alike domains impersonate about 40 popular utilities.
    * A recurring pattern involved a rogue ScreenConnect client masquerading as Microsoft Visual C++ runtime tools dropping ZIP archives into temporary directories.
* **CL-UNK-1332 (Government Targeting):**
    * Attackers compromised a government web server in Southeast Asia.
    * An RMM client was installed as a fallback channel into the network.

## 💡 Why it matters
Attackers need a method to run commands and move files, a way to return after a reboot or password change, and a communication channel that avoids unwanted attention. While these needs are often met by a malicious RAT, developing or purchasing a RAT is costly and creates artifacts that defenders can detect. By misusing legitimate RMM software, attackers bypass these development hurdles while gaining persistent remote control.

![figure](https://unit42.paloaltonetworks.com/wp-content/uploads/2026/12/07_Malware_Category_1920x900-5-786x368.jpg)

#Cybersecurity #RMM #ThreatIntelligence #MalwareAnalysis

---

*Source: [Abuse With RMMs: The Needle in a Haystack](https://unit42.paloaltonetworks.com/rmm-abuse-threat-hunting/)*
