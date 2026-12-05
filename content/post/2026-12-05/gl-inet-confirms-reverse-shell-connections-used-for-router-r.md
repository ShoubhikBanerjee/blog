---
title: "GL.iNet confirms reverse-shell connections used for router remediation"
slug: "gl-inet-confirms-reverse-shell-connections-used-for-router-remediation"
description: "GL.iNet has confirmed that it initiated reverse-shell connections to customer routers as part of its response to a November security breach, using an IP address that security researchers had..."
date: 2026-12-05T22:07:35+05:30
tags: [GLiNet, GoodCloud, SecurityBreach, ReverseShell, IoTSecurity]
categories: ["AI", "Network Security", "IoT", "Incident Response", "Vulnerability Disclosure"]
image: "https://www.bleepstatic.com/content/hl-images/2026/11/22/routers-kvms.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# GL.iNet confirms reverse-shell connections used for router remediation

GL.iNet has confirmed that it initiated reverse-shell connections to customer routers as part of its response to a November security breach, using an IP address that security researchers had previously flagged as suspicious. The company acknowledged that its remediation activity was mistaken for malicious behavior by customers and researchers.

## 🛡️ The Confusion Over Reverse Shells

Following the initial disclosure of a vulnerability in GL.iNet's GoodCloud remote management platform, customers and security researchers discovered malware infections on compromised routers and reverse shells connecting to the IP address 170.39.226[.]219 with root privileges. At the time, these connections were believed to be associated with the original attackers. However, in a December 4 incident update, GL.iNet clarified that connections to this IP address between November 20 and November 21 were part of its own investigation and remediation efforts.

The company stated: “We have confirmed that the activity matching these details was conducted as part of our investigation and remediation of this incident.” GL.iNet noted that some users reviewing their device logs may see outbound investigation connections, including reverse-shell connections, and apologized for the confusion and concern caused by not communicating this information earlier.

## ⚙️ Key Technical Details

- **Timeline**: The confirmed remediation connections occurred between November 20 at 19:13 UTC and November 21 at 12:57 UTC.
- **Ports**: The company confirmed that TCP port 5088 was used for device repair.
- **Vulnerability Fix**: GL.iNet fixed the cloud-side vulnerability on November 20 at 05:44 UTC and began additional remediation efforts targeting affected routers later that day.
- **Root Cause**: Attackers exploited a permission configuration error in GoodCloud's messaging service to send unauthorized commands to connected devices.

## 📊 Researcher Findings

RemoteToHome Consulting reported suspicious activity on 152 of 183 routers they examined, including 24 with root-level reverse shells, 47 with an older persistent backdoor, and 81 showing evidence of remote command execution. In an updated analysis, the researchers claimed GL.iNet exploited the same AstroWarp/SD-WAN command injection vulnerability the threat actors used to establish root-level reverse shells. They noted these connections were unencrypted, potentially allowing interception, and demonstrated in laboratory testing that an attacker who could redirect the connections could obtain root-level access. RemoteToHome also reported that some routers continued attempting to establish these connections for days after GL.iNet's stated remediation period ended, though no evidence was found that third parties actually intercepted or hijacked them.

## 💡 Why It Matters

GL.iNet has not explained how it initiated the connections, what commands it executed, how many customer devices it accessed, or whether device owners authorized the activity. Additionally, the company revealed that some KVM devices had GoodCloud services enabled by default, even before being linked to a cloud account. GL.iNet has engaged an independent security firm to review its firmware, cloud services, and source code, and is arranging a separate forensic investigation through legal counsel. The company has released security firmware updates for affected routers and KVM devices, recommending that customers update their firmware and change potentially exposed credentials. Those who suspect their devices were compromised should reinstall the firmware without retaining existing settings.

#GL.iNet #GoodCloud #SecurityBreach #ReverseShell #IoTSecurity

---

*Source: [GL.iNet admits using reverse shells on routers during breach response](https://www.bleepingcomputer.com/news/security/glinet-admits-using-reverse-shells-on-routers-during-breach-response/)*
