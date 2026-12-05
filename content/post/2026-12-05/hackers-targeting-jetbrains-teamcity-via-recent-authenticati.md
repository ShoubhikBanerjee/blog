---
title: "Hackers Targeting JetBrains TeamCity via Recent Authentication Bypass"
slug: "hackers-targeting-jetbrains-teamcity-via-recent-authentication-bypass"
description: "Hackers are actively exploiting a critical vulnerability in JetBrains TeamCity On-Premises to hijack build agents, activity observed just one day after the vulnerability's public disclosure."
date: 2026-12-05T06:14:28+05:30
tags: [T, e, a, m, C, i, t, y]
categories: ["AI", "Cybersecurity", "Software Vulnerabilities", "DevOps", "Build Automation"]
image: "https://www.bleepstatic.com/content/hl-images/2026/09/24/TeamCity.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Hackers Targeting JetBrains TeamCity via Recent Authentication Bypass

Hackers are actively exploiting a critical vulnerability in JetBrains TeamCity On-Premises to hijack build agents, activity observed just one day after the vulnerability's public disclosure.

### 🔍 Overview
- **Target:** JetBrains TeamCity On-Premises
- **Vulnerability:** CVE-2026-136858
- **Nature:** Authentication Bypass that allows an attacker to impersonate a trusted worker and receive assigned jobs.

### 💥 Impact and Mechanism
- **Impact:** The takeover exposes credentials passed to jobs and allows attackers to report false build results or return modified output files that can execute attacker-supplied code in later builds.
- **Mechanism:** Exploitation requires guessing a build agent ID, which is not difficult because these IDs typically start at [1] and are relatively easy to predict.

### 📋 Affected Versions
| TeamCity Version | Status |
|---|---|
| 2026.1.7, 2026.2.3, 2026.3 | Fix available |
| All versions before these | Vulnerable |

### 🛠️ Remediation
- **Security Patch:** JetBrains strongly recommends updating to versions 2026.1.7, 2026.2.3, and 2026.3.
- **Patching Options:** A security patch plugin for 2021.2 and later allows installation without restarting the server. On 2026.2.2 and later, the patch can be installed unattended if automatic security patch installation is enabled.
- **Cloud Platform:** TeamCity Cloud has already received the fix and requires no action.

### 🚨 Signs of Exploitation
Administrators should check for the following suspicious activity:

*   **Log Entry:** Look for the line in `teamcity-server.log`: `'of the existing agent, but different authorization token <token>.'`
*   **Token Status:** The presence of a non-empty token.

If exploitation is suspected, check the agent’s connection history, source IP, and builds around the timestamp. JetBrains advises preserving logs and build results, patching the server, and rotating credentials passed to potentially affected builds.

### 🛡️ Additional Mitigation
- **Access Control:** Restrict `/app/agents` and its subpaths to the expected source IPs of legitimate build agents.

Note: In September 2026, CISA warned that ransomware operators were targeting a different JetBrains TeamCity On-Premises vulnerability, CVE-2026-63077, for OS command execution.

![figure](https://www.bleepstatic.com/c/w/Secure-Dev-Toolkit_970.jpg)

![figure](https://www.bleepingcomputer.com/www.bleepstatic.com/c/t/ztw27-sb.jpg)

#T #e #a #m #C #i #t #y

---

*Source: [Critical JetBrains TeamCity flaw exploited to hijack build agents](https://www.bleepingcomputer.com/news/security/critical-jetbrains-teamcity-flaw-exploited-to-hijack-build-agents/)*
