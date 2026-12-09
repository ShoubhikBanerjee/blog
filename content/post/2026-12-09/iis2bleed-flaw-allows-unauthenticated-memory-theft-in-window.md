---
title: "IIS2Bleed Flaw Allows Unauthenticated Memory Theft in Windows Servers"
slug: "iis2bleed-flaw-allows-unauthenticated-memory-theft-in-windows-servers"
description: "A new vulnerability dubbed IIS2Bleed (CVE-2026-145705) in Microsoft Windows allows unauthenticated remote attackers to read server memory and steal sensitive data, potentially leading to remote code..."
date: 2026-12-09T22:09:01+05:30
tags: [IIS2Bleed, Cybersecurity, Microsoft, Vulnerability, PatchTuesday]
categories: ["AI", "Cybersecurity", "Software Engineering", "IT Operations", "Network Security"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/09/IIS.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# IIS2Bleed Flaw Allows Unauthenticated Memory Theft in Windows Servers

A new vulnerability dubbed IIS2Bleed (CVE-2026-145705) in Microsoft Windows allows unauthenticated remote attackers to read server memory and steal sensitive data, potentially leading to remote code execution (RCE) under certain IIS/ASP.NET configurations. The flaw was discovered by security researcher Pietro Foroni of HWG Sababa and addressed in Microsoft's recent Patch Tuesday security updates.

## 🔍 Overview
IIS2Bleed affects the HTTP kernel driver (`http.sys`), which the Microsoft Internet Information Services (IIS) web server uses to receive requests. The vulnerability allows exploitation over the network via improper handling of HTTP range requests over HTTP/2 and HTTP/3. While no exploitation in the wild has been reported, system administrators are advised to install Microsoft's December 2026 security updates immediately. If patching is not possible, disabling both HTTP/2 and HTTP/3 in `http.sys` is recommended.

## 🧩 How it works
The flaw stems from a stale range count in `http.sys`. When the driver discards an unsatisfiable range, it retains the original range count, resulting in an out-of-bounds memory read. As explained by Foroni, “A stale range count in http.sys lets an unauthenticated HTTP/2 or HTTP/3 request read past the end of a cached file.”

*   **Data Leakage:** On IIS servers, attackers can manipulate file placement in the server's memory cache to retrieve sensitive files, including `web.config`.
*   **Key Theft:** The `web.config` file may contain the ASP.NET `machineKey`, a cryptographic key used to protect ViewState integrity.
*   **Remote Code Execution:** Attackers can use the stolen `machineKey` to cryptographically sign malicious ViewState data, making it appear legitimate to the server. This allows the server to trust and deserialize the data, leading to RCE.
*   **Protocol Specificity:** HTTP/1.1 is not affected because it processes range adjustments in the correct order.

## ⚙️ Key details
In lab tests, the researchers demonstrated rapid exploitation capabilities:

*   Against DNN 10.4.1, the researchers obtained the `machineKey` after 36 requests in 0.3 seconds.
*   Remote code execution was achieved in 39 requests and approximately one second.
*   Against a standard ASP.NET website, the entire `web.config` file, including SQL database passwords, was retrieved in 45 requests.
*   A single unauthenticated request could trigger a Windows blue screen of death.

| Affected System | Specifics |
| :--- | :--- |
| Windows Server 2022 | Updated Oct. 25 |
| Windows Server 2025 | OS build 20348.5870 |
| Windows 11 24H2 | KB5132061 |
| Windows 11 Insider Preview | Canary release channel |

Additional notes include:
*   The vulnerability is not exclusive to IIS; other applications using `http.sys` for range processing over HTTP/2 or HTTP/3 may also expose their process memory.
*   Patching does not invalidate previously stolen `machineKey`s, so rotating them is prudent if exposure occurred.
*   Exploitation attempts can be identified in IIS logs by looking for HTTP 404 responses to short filenames followed by HTTP 206 (Partial Content) responses to the same client.

![figure](https://www.bleepstatic.com/images/news/u/1220909/2026/December/leakoverview.jpg)

#IIS2Bleed #Cybersecurity #Microsoft #Vulnerability #PatchTuesday

---

*Source: [Windows IIS2Bleed flaw lets hackers steal ASP.NET keys, gain RCE](https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/)*
