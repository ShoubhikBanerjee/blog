---
title: "Apple Removes 19 Fake Meta Ad Apps That Stole Facebook Sessions"
slug: "apple-removes-19-fake-meta-ad-apps-that-stole-facebook-sessions"
description: "Apple has removed 19 fake ad management apps from the App Store that impersonated Meta's Ad Manager to steal access to Facebook accounts. The apps were designed to look like legitimate business tools..."
date: 2026-12-04T06:10:02+05:30
tags: [Apple, Meta, Cybersecurity, AppStore, Malware]
categories: ["AI", "Cybersecurity", "Mobile Security", "Threat Intelligence", "Social Engineering"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/03/apple.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Apple Removes 19 Fake Meta Ad Apps That Stole Facebook Sessions

Apple has removed 19 fake ad management apps from the App Store that impersonated Meta's Ad Manager to steal access to Facebook accounts. The apps were designed to look like legitimate business tools but contained malicious code to hijack user sessions.

## 🔍 Overview
- Apple removed 19 apps that impersonated Meta's Ad Manager.
- Two specific apps, AdCampaign Analytics and Ads Manager Marketing Suite, appeared as paid search results above Meta’s official app for more than one day.
- Researcher Hussein Saleh identified that Apple approved these lookalike apps between November 18 and 30.
- Saleh had previously reported a similar campaign in July 2025, noting that the same technique has resurfaced.

## 🧩 How it works
The malicious listings featured descriptions resembling ordinary business tools. However, once launched, they switched to a Meta-branded Facebook sign-in screen.
- The apps opened Facebook’s genuine login page inside a browser they controlled.
- At least three of the apps contained code and strings consistent with session-cookie theft, including cookie names like `c_user`, `xs`, and `datr`.
- Saleh explained: “The apps open the real facebook.com login inside their own browser, so they can read Facebook's session cookies.”
- The researcher noted: “All three I downloaded contain those cookie names (c_user, xs, datr…) and storage keys like saved_fb_c_user. Two-factor authentication doesn't help.”
- Device mode influenced app behavior; in airplane mode, they appeared as harmless business tools, but with an internet connection, they turned into Meta Ads Manager within seconds.

## ⚙️ Key details
- The legitimate Meta Ads Manager app is used for creating, running, and tracking paid ads on Facebook and Instagram.
- Saleh logged in with a test account and observed the threat actors hijack it within hours to promote risky destinations.
- Apple tightened its App Store rules regarding hidden features and misleading representation six weeks before this recent wave of attacks.
- Apple removed the 19 apps shortly after the issue was reported but did not answer questions regarding the incident.
- Saleh stated that simply removing the apps does not address the problem, as they often return under different names and publishing accounts.
- “Every time I sent Apple a new app, they removed that one, and within a few days new ones appeared, approved by review the same way,” Saleh said.

## 💡 Why it matters
The incident highlights the risk of malicious apps evading app store reviews. Past incidents involving misleading apps escaping Apple's review include cryptocurrency wallet apps, Ledger, Sparrow Wallet, and LastPass. To keep safe from fake apps, the general recommendation is to download business tools only from the vendor’s official page and avoid products from unknown publishers or those with few reviews.

![figure](https://www.bleepstatic.com/images/news/u/1220909/2026/December/adsmanager.jpg)

#Apple #Meta #Cybersecurity #AppStore #Malware

---

*Source: [Fake Meta Ads Manager apps in App Store stole Facebook accounts](https://www.bleepingcomputer.com/news/security/fake-meta-ads-manager-apps-in-app-store-stole-facebook-accounts/)*
