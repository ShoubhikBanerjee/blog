---
title: "Cloudflare Releases Autonomous WAF to Detect Stateful Attacks"
slug: "cloudflare-releases-autonomous-waf-to-detect-stateful-attacks"
description: "Cloudflare has introduced Autonomous WAF, a new feature of its Web Application Firewall that analyzes a zone's traffic over time to identify anomalies, stateful attacks, and agentic vulnerability..."
date: 2026-12-23T12:07:02+05:30
tags: [Cloudflare, WAF, Cybersecurity, AI, WebSecurity]
categories: ["AI", "Cybersecurity", "Web Security", "Machine Learning", "Cloud Computing"]
image: "https://blog.cloudflare.com/_emdash/api/media/file/01MAFQB43SQNKB7JKCEXRGAAV7.png"
author: "Shoubhik Banerjee"
draft: false
---

# Cloudflare Releases Autonomous WAF to Detect Stateful Attacks

Cloudflare has introduced Autonomous WAF, a new feature of its Web Application Firewall that analyzes a zone's traffic over time to identify anomalies, stateful attacks, and agentic vulnerability scanning.

## 🔍 Overview
- Autonomous WAF analyzes traffic over time to detect attacks that are not obvious from single requests.
- It was released in closed beta and detects patterns such as scanning for /backup.zip, /db.sql, /.env, brute‑forcing login pages, and accessing /api/admin/users.

## 🧩 How it works
- Instead of judging requests individually, Autonomous WAF looks at an enrolled zone’s recent traffic as a whole, roughly every 10 minutes, and compares it with that zone’s baseline.
- Statistical checks compare the last few minutes of traffic with the zone’s history and look for outliers: a client or fingerprint that suddenly accounts for a large share of requests, unusual error rates, bursts against a single endpoint, or sequences typical of scanning tools.
- A lightweight model ranks the candidates and filters out traffic that is unusual but benign, such as a marketing campaign, a new deployment, or a major event like holiday shopping season.

## ⚙️ Key details
- The first release does not block or challenge any traffic by default; it only alerts the application owner and recommends a WAF rule to block further attempts.
- Autonomous WAF is an optional feature part of the Cloudflare WAF.
- Since early December, it has been analyzing traffic for a set of test zones.
- The requests probed for backup archives, plugin administration endpoints, and an administrator user API.
- An authentication endpoint received over a million login requests in less than an hour, all from a single residential IP address and all sent to the same login URL.
- Almost two‑thirds of those requests reached the origin, and real users trying to log in saw more errors, with the slowest responses taking five times longer than usual.
- Almost two‑thirds of the requests received a bot score in the likely‑human range, and no rate limiting rule fired.
- The HTTP DDoS protection eventually challenged the flood, but only after about 40 minutes.
- These patterns are only visible when looking across many requests and over time.

## 🚀 Availability
- Autonomous WAF is currently in closed beta.
- Future plans include fully automating the loop ahead of general availability, allowing Autonomous WAF to deploy temporary rules independently and cut mitigation time from first probe down to minutes.

#Cloudflare #WAF #Cybersecurity #AI #WebSecurity

---

*Source: [Introducing Autonomous WAF: the attack is in the pattern](https://blog.cloudflare.com/autonomous-waf/)*
