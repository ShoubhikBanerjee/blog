---
title: "ScopeWeaver Adds LLM Penetration Testing with Asset Sync and Scope Controls"
slug: "scopeweaver-adds-llm-penetration-testing-with-asset-sync-and-scope-controls"
description: "ScopeWeaver, an LLM multi-agent autonomous penetration-testing system built with a Go backend and Next.js frontend, supports multi-language interfaces and integrates with external asset tracking..."
date: 2026-11-29T22:08:58+05:30
tags: [ScopeWeaver, PenetrationTesting, LLM, Cybersecurity, AssetManagement]
categories: ["AI", "AI Agents", "Cybersecurity", "Software Development", "Network Security"]
image: "https://avatars.githubusercontent.com/u/76669236?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# ScopeWeaver Adds LLM Penetration Testing with Asset Sync and Scope Controls

ScopeWeaver, an LLM multi-agent autonomous penetration-testing system built with a Go backend and Next.js frontend, supports multi-language interfaces and integrates with external asset tracking tools. The system manages test scope through prompt-level guidance, asset recording, and coverage filters rather than acting as a network boundary.

## 🔍 Overview

The platform allows users to select from English, Korean, Simplified Chinese, Traditional Chinese, Japanese, or Spanish within the interface. Standalone penetration-testing conversations can save confirmed findings directly to the Findings page under the unassigned-task group without initiating a formal task. These conversations maintain their own finding history across multiple turns. Users can also sync asset data directly from ScopeSentry by entering the address and API key on the Asset sync page, avoiding the need to collect the same data twice.

## 🧩 How It Works

The application determines language through a specific hierarchy: requests prefer the `lang` parameter, then supported `Accept-Language` preferences, then the `scopeweaver_locale` cookie, and finally the server default. The server's durable default is set by the `language` field in system settings, with the `SCOPEWEAVER_LANGUAGE` environment variable serving as a fallback. Operating-system `LANG` variables do not select the application language.

*   **Language Resolution:**
    *   Bare `zh`, `zh-CN`, and `zh-SG` resolve to Simplified Chinese.
    *   `zh-TW`, `zh-HK`, and `zh-MO` select Traditional Chinese.
    *   Explicit Hans tags keep the Simplified script even with a Traditional region, and explicit Hant tags keep the Traditional script even with a Simplified region.
*   **Task Persistence:** New HTTP-created tasks retain their language across queues and restarts. Older tasks without a saved language use the server default.
*   **Content Handling:** Built-in agent guidance and output instructions use the run language, while user-edited templates and stored evidence remain intact. Report, CSV, and ZIP labels use the language of the export request.
*   **Fallbacks:** Missing or invalid prompts for Auto, Penetration testing, Report writer, and Finding retest roles fall back to their role defaults. Render failures appear in backend logs.

## ⚙️ Key Details

Scope management is defined by the declared test scope, which acts as prompt-level guidance and an asset-recording coverage filter. It does not serve as a network boundary. To block out-of-scope tool calls such as WebFetch or Bash, users must configure Interception rules. By default, no rules are configured beyond built-in destructive-command rules. A real network boundary requires external egress control, such as a firewall or enforced proxy.

| Rule Type | Behavior | Precedence |
| :--- | :--- | :--- |
| Block Rules | Match labels anywhere (e.g., `.gov` matches `x.gov` and `x.gov.uk`) | Takes precedence over allows |
| Allow Rules | Match only the domain or its subdomains (e.g., `juice-shop.internal` allows `a.juice-shop.internal`) | Subordinate to blocks |

Asset allow/block rules gate recording operations such as `insert_assets`, `add_intent`, and agent scope writes, but they do not gate network calls. Agent `add_task_scope` actions and worker automatic scope additions must pass the current asset gate; rule-read errors reject the write or skip the addition. Manual UI scope edits and pre-existing scope rows remain unchanged. Users can edit task rules in Task → Overview and global block rules in System → Intercept → Assets. Task rules apply only inside a task, while standalone chat uses global block rules only.

## 💡 Why It Matters

Existing rules may reject asset inserts that previously passed, ensuring strict adherence to defined scopes. By separating logical scope enforcement from physical network boundaries, ScopeWeaver allows for precise control over autonomous agent actions while integrating with existing infrastructure for security enforcement.

#ScopeWeaver #PenetrationTesting #LLM #Cybersecurity #AssetManagement

---

*Source: [cskwork/scopeweaver](https://github.com/cskwork/scopeweaver)*
