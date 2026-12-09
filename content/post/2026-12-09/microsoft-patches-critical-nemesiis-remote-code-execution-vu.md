---
title: "Microsoft Patches Critical NemesIIS Remote Code Execution Vulnerability in IIS and ASP.NET"
slug: "microsoft-patches-critical-nemesiis-remote-code-execution-vulnerability-in-iis-and-asp-net"
description: "Microsoft has addressed a critical remote code execution vulnerability, dubbed NemesIIS (CVE-2026-142748), affecting its Internet Information Services (IIS) web server and the ASP.NET Framework...."
date: 2026-12-09T18:13:32+05:30
tags: [Cybersecurity, Microsoft, OpenAI, NemesIIS]
categories: ["AI", "Cybersecurity", "Software Vulnerabilities", "Enterprise IT"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/09/Microsoft_IIS_ASP.NET.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Microsoft Patches Critical NemesIIS Remote Code Execution Vulnerability in IIS and ASP.NET

Microsoft has addressed a critical remote code execution vulnerability, dubbed NemesIIS (CVE-2026-142748), affecting its Internet Information Services (IIS) web server and the ASP.NET Framework. Discovered by Adam Kues of Searchlight Cyber with assistance from OpenAI’s Daybreak models, the flaw allows unauthenticated attackers to breach corporate applications with a single HTTP request.

## 🔍 Overview

The vulnerability is described as a pre-authentication, remote code execution flaw. It exists in the default configuration of the affected software and does not require prior access to the server. The researcher characterizes the bug as entirely logic-based, noting that it does not rely on memory corruption.

## 🧩 How it works

NemesIIS originates in ASP.NET Web Forms, a platform used by developers to build dynamic web pages through reusable visual controls. An attacker can exploit the vulnerability with a single unauthenticated HTTP request. Because the flaw is located within the core ASP.NET compilation mechanism, it affects a wide range of applications built on the framework.

## ⚙️ Key details

The flaw affects all current Windows Server versions, including instances dating back to Windows Server 2012. Testing has demonstrated that code execution occurs with the privileges of the account running the specific application.

| Application | Privilege Level |
| :--- | :--- |
| Microsoft Exchange (OWA) | SYSTEM |
| WSUS | Network Service |
| Remote Desktop Web Access | IIS application pool identity |
| Citrix StoreFront portal | IIS application pool identity |
| Default IIS website (ASP.NET) | IIS application pool identity |
| Symantec Enterprise Vault | Vulnerable out of the box |

## 🚀 Availability

Microsoft released critical security updates on December 8, six days after the flaw was reported. 

*   **Updates:** Available for .NET Framework 3.5 and 4.6.2–4.8.1 on Windows 10, 11, and Windows Server 2016–2025.
*   **Requirement:** A system reboot is required to apply the fix.
*   **Exceptions:** ASP.NET Core and .NET 5 and later are not affected.
*   **Alternative Mitigations:** Microsoft is offering Azure WAF rules and upgrade guidance for those unable to patch immediately. Edge rules have also been deployed by Cloudflare and Akamai.

## 💡 Why it matters

The scale of potential exposure is significant, with Shodan queries identifying more than 3.5 million internet-facing IIS servers globally. This includes approximately 724,490 servers in the US and nearly 600,000 in China. While a limited proof-of-concept (PoC) exploit has been released by VulnCheck, it requires a predictable existing page and specific directory depth, which may not be possible for all vulnerable applications. However, Microsoft has warned that third-party frameworks using the same compilation mechanism are also exposed to the flaw.

#Cybersecurity #Microsoft #OpenAI #NemesIIS

---

*Source: [NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks](https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/)*
