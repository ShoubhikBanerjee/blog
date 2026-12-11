---
title: "Exposed Server Reveals 238 FortiGate Firewalls Compromised in Ransomware Campaign"
slug: "exposed-server-reveals-238-fortigate-firewalls-compromised-in-ransomware-campaign"
description: "Cybersecurity company SOCRadar discovered a ransomware staging server that had been mistakenly exposed by an unauthenticated Python HTTP server, revealing a threat actor's compromise of 238 Fortinet..."
date: 2026-12-11T06:13:09+05:30
tags: [FortiGate, Ransomware, Contracon, SOCRadar, Cybersecurity, FirewallSecurity]
categories: ["AI", "Cybersecurity", "Ransomware", "Network Security", "Threat Intelligence"]
image: "https://www.bleepstatic.com/content/hl-images/2024/12/10/hacker-box.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Exposed Server Reveals 238 FortiGate Firewalls Compromised in Ransomware Campaign

Cybersecurity company SOCRadar discovered a ransomware staging server that had been mistakenly exposed by an unauthenticated Python HTTP server, revealing a threat actor's compromise of 238 Fortinet FortiGate firewalls across 27 countries. The exposed files, collected between October 3 and October 7, 2026, included stolen firewall configurations, administrative session cookies, corporate credentials, stolen data, and previously undocumented ransomware encryptors branded as "Contracon."

## 🔍 Overview

SOCP radar's report details a multi-stage campaign in which the threat actor exploited FortiGate firewalls to steal credentials, infiltrate corporate networks, and prepare ransomware attacks. The exposed server contained both the tools for the initial compromise and the payload preparation for downstream attacks. Researchers believe Contracon is the private ransomware brand of an affiliate who uses modified versions of The Gentlemen's ransomware encryptors and data theft tools associated with the Krybit ransomware operation.

## ⚙️ Key Details

- 238 stolen administrator sessions for FortiGate devices and 60 exported firewall configurations were found on the server.
- More than half of the configurations (34 of 59) were exported using planted backdoor accounts with service-impersonating names such as "forticloud-sync."
- VPN, local-user, and directory passwords were recovered from those configurations using a FortiOS decryption script stored on the same server.
- 18 of the recovered configurations contained malicious FortiOS Automation Stitches used to automatically restore a rogue administrator account and its password every day.
- On one device, a variant restored two rogue administrator accounts and re-enabled external access to management services an hour after an administrator modified the firewall's configuration.
- The backdoor account names match those observed in public reporting on mass exploitation of FortiOS authentication-bypass vulnerabilities.

| Vulnerability | Patched / Disclosed | Role in Campaign |
|---|---|---|
| CVE-2024-55591 | January 2025 | Exploited as a zero-day to create rogue admin accounts, modify firewall configurations, and breach networks through SSL VPN connections |
| CVE-2025-24472 | February 2025 | Second authentication-bypass vulnerability; Fortinet later disclosed it |

Similar backdoor admin accounts, including "forticloud-sync," were previously reported in a March 2025 Forescout report about attacks by a threat actor tracked as Mora_001, who deployed SuperBlack ransomware.

## 🧩 How It Works

The attack chain proceeds as follows:

1. **Initial exploitation** – The operator logged into each FortiGate's management interface using administrator accounts (in many cases, planted backdoor accounts) and exported the full configuration.
2. **Credential recovery** – The FortiOS decryption script on the server extracted VPN, local-user, and directory passwords from the exported configurations.
3. **Network infiltration** – Using the recovered credentials, the threat actor established VPN connections to breach corporate networks, targeting Windows domains, virtualization platforms, and backup infrastructure.
4. **Lateral tooling** – The server contained tools to steal additional credentials, access VMware vCenter servers, exploit Veeam backup infrastructure, and disable endpoint security software.
5. **Ransomware preparation** – SOCRadar recovered what appeared to be preparation for a ransomware attack targeting 14 VMware ESXi hosts belonging to a textile manufacturer. The Contracon encryptors, available for both Windows and VMware ESXi systems, append the ".t3zkep" extension to encrypted files and create ransom notes named "README-CONTRACON.txt."

The threat actor also prepared Krybit's data theft malware for use in an attack targeting Malaysia's Main Place Mall, which was subsequently listed on the ransomware operation's data leak site.

## 💡 Why It Matters

SOCRadar recommends that FortiGate administrators audit their devices for unauthorized administrator accounts, suspicious configuration exports, and malicious automation rules, particularly those named "Automatically Syncing" or "Forticloud-Sync." Organizations that discover evidence of a compromise are advised to rebuild affected devices, rotate administrator, VPN, and LDAP credentials, reissue VPN certificates, and restrict access to management interfaces. SOCRadar says it notified Fortinet of its findings before publishing the report.

![Contracon ransom note](https://www.bleepstatic.com/images/news/security/f/fortinet/Contracon/Contracon-ransom-note.png)

![figure](https://www.bleepstatic.com/images/news/security/f/fortinet/Contracon/Contracon-ransom-note.png)

#FortiGate #Ransomware #Contracon #SOCRadar #Cybersecurity #FirewallSecurity

---

*Source: [Exposed ransomware server reveals 238 compromised FortiGate firewalls](https://www.bleepingcomputer.com/news/security/exposed-ransomware-server-reveals-238-compromised-fortigate-firewalls/)*
