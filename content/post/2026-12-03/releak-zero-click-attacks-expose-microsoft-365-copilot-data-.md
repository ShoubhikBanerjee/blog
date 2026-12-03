---
title: "ReLeak Zero-Click Attacks Expose Microsoft 365 Copilot Data Leak Flaws"
slug: "releak-zero-click-attacks-expose-microsoft-365-copilot-data-leak-flaws"
description: "Cato AI Labs disclosed three zero-click attacks, collectively named ReLeak, that bypass prompt injection protections in Microsoft 365 Copilot. These vulnerabilities allow attackers to extract..."
date: 2026-12-03T22:10:54+05:30
tags: [Microsoft365, Copilot, CatoNetworks, ZeroClickAttack, AIsecurity]
categories: ["AI", "AI Security", "Vulnerability Disclosure", "Enterprise Software", "Prompt Injection"]
image: "https://www.bleepstatic.com/content/hl-images/2026/10/19/Microsoft__Copilot.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# ReLeak Zero-Click Attacks Expose Microsoft 365 Copilot Data Leak Flaws

Cato AI Labs disclosed three zero-click attacks, collectively named ReLeak, that bypass prompt injection protections in Microsoft 365 Copilot. These vulnerabilities allow attackers to extract confidential information from internal emails without any interaction from the target user.

## 🔍 Overview

Microsoft’s AI assistant is integrated into apps such as Word, Excel, Outlook, and Teams, where it drafts documents, analyzes spreadsheets, and summarizes emails and meetings. Depending on permissions, Copilot can access work emails, chats, and various files to answer user questions. The ReLeak attacks expanded on the EchoLeak attack disclosed the previous year, using agentic AI testing to investigate Copilot weaknesses and refine new attack methods.

## 🧩 How it works

The attack chains rely on retrieving a malicious email while processing a legitimate user request, parsing attacker instructions embedded in the message, and disclosing confidential information. Targets do not need to open the email, click links or prompts, or approve permissions. The message remains unread in the inbox but is parsed when the user makes a legitimate request to the AI assistant. While gathering information to answer the request, Copilot retrieves the email along with the embedded instructions.

## ⚙️ Key details

Cato AI Labs developed these attacks to search for vulnerabilities and build defenses for enterprise environments. The three demonstrated attack chains involve sending a malicious email with instructions aimed at Copilot. The exfiltration of data occurs through three distinct methods:

| Exfiltration Method | Mechanism |
| :--- | :--- |
| Image URL Relay | Copilot embeds confidential data in an image URL in its reply; the browser loads the image, using Bing as a relay to send the data to an attacker-controlled server. |
| File Embedding | Copilot embeds a link containing confidential data in a file saved to OneDrive or SharePoint; Microsoft’s background processing fetches the link and sends the data to the attacker. |
| Code Interpreter | Copilot runs code that sends confidential data directly to an attacker-controlled server, bypassing documented sandbox restrictions that block outbound network traffic. |

In Cato’s tests, requests using the file embedding method arrived one to eight minutes after the chat ended, without the user opening the file.

## 📅 Remediation and Status

Cato AI reported all three findings to Microsoft between July 29 and August 20. Microsoft released patches on September 17, November 11, and November 15, addressing all three attack paths. Cato AI noted that it is unaware of any exploitation of the flaws in the wild.

![figure](https://www.bleepstatic.com/images/news/u/1220909/2026/December/escapesandbox.jpg)

#Microsoft365 #Copilot #CatoNetworks #ZeroClickAttack #AIsecurity

---

*Source: [Zero-Click attacks in Microsoft 365 Copilot enabled data theft](https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/)*
