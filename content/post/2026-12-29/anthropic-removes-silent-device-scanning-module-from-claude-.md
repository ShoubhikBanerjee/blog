---
title: "Anthropic removes silent device scanning module from Claude Desktop"
slug: "anthropic-removes-silent-device-scanning-module-from-claude-desktop"
description: "Anthropic has removed an undisclosed module from the Claude Desktop app that was used to silently gather information about some users’ devices, following community backlash that described the..."
date: 2026-12-29T18:06:51+05:30
tags: [Anthropic, Claude, Privacy, Security]
categories: ["AI", "AI Security", "Privacy", "Software Updates"]
image: "https://platform.theverge.com/wp-content/uploads/sites/2/2026/12/STKB364_CLAUDE_2_C_96d15c-3.jpg?quality=90&strip=all&crop=0%2C10.732984293194%2C100%2C78.534031413613&w=1200"
author: "Shoubhik Banerjee"
draft: false
---

# Anthropic removes silent device scanning module from Claude Desktop

Anthropic has removed an undisclosed module from the Claude Desktop app that was used to silently gather information about some users’ devices, following community backlash that described the inspection feature as “spyware.”

## 🔍 Discovery and Scope
The “Umber Finch” module was uncovered by Chinese developer WildVariable, who found that it performed 153 native system queries about his PC and generated a report containing 136 data fields. The feature was undocumented and collected information without clear notice.

*   **Data collected:** Hardware specifications, security software details, and user activity.
*   **Duration:** Ran between December 15th and December 27th.
*   **Affected users:** Fewer than 10 percent of Free, Pro, Max, and Ultra accounts.

## 💡 Anthropic’s Explanation
In an updated Claude Support article, Anthropic described the module as a “fraud prevention test.” The company stated that the test was introduced after detecting a spike in account abuse, which included fake accounts being created and sold to users who do not live in regions supporting Claude Desktop or who were previously banned from the service.

Anthropic clarified that the test “did not read your chats, documents, or anything you typed.”

## ⚙️ Remediation and Status
Anthropic has terminated the test and removed the code from the application. The company is also deleting the data that was gathered using the module. Users can remove any inactive code by updating to the latest version of the Claude Desktop app.

![figure](https://platform.theverge.com/wp-content/uploads/sites/2/2026/12/STKB364_CLAUDE_2_C_96d15c-3.jpg?quality=90&strip=all&crop=0%2C0%2C100%2C100&w=2400)

#Anthropic #Claude #Privacy #Security

---

*Source: [Anthropic removes Claude feature that silently scanned your devices](https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner)*
