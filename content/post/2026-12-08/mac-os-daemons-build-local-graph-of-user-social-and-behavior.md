---
title: "Mac OS Daemons Build Local Graph of User Social and Behavioral Data"
slug: "mac-os-daemons-build-local-graph-of-user-social-and-behavioral-data"
description: "Recent analysis indicates that Mac computers ship with a pair of daemons dedicated to building a graph about the user and their social circle. This graph captures who the user is, whom they know, how..."
date: 2026-12-08T18:10:43+05:30
tags: [Privacy, MacOS, LLM, DataCollection, Security]
categories: ["AI", "Security", "Privacy", "Operating Systems"]
author: "Shoubhik Banerjee"
draft: false
---

# Mac OS Daemons Build Local Graph of User Social and Behavioral Data

## 🔍 Overview
Recent analysis indicates that Mac computers ship with a pair of daemons dedicated to building a graph about the user and their social circle. This graph captures who the user is, whom they know, how those people are related to each other and the user, communication patterns, locations, activities, and timing.

## 🧩 How it works
The graph is constructed on the device by cross-referencing data from multiple system components. It serves as a queryable store that Large Language Models (LLMs) retrieve from, according to allegations regarding the mechanism.

## ⚙️ Key details
- **Data Sources**: Contacts, Calendar, Photos, Messages, Mail, location data, Screen Time, and a long tail of behavioral signals.
- **Privacy Status**: As far as is known, all this information stays on the computer and is not shared with Apple.
- **Documentation**: There is little available documentation explaining how this entire mechanism works on the Mac.

| Component | Role |
| :--- | :--- |
| Daemons | Build the graph on the device |
| Data Sources | Cross-referenced to populate the graph |
| LLMs | Retrieve from the queryable graph store |

#Privacy #MacOS #LLM #DataCollection #Security

---

*Source: [What Apple Knows About Its Users - Schneier on Security](https://www.schneier.com/blog/archives/2026/12/what-apple-knows-about-its-users.html)*
