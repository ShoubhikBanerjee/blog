---
title: "Redis Discloses Security Incident Involving Stolen Backups and Credential Exposure"
slug: "redis-discloses-security-incident-involving-stolen-backups-and-credential-exposure"
description: "Redis has disclosed a security incident in which attackers gained unauthorized access to its development and software release infrastructure, resulting in the exposure of credentials and the theft of..."
date: 2026-12-18T06:20:06+05:30
tags: [Redis, SecurityBreach, SupplyChainSecurity, DataLeak, StepSecurity]
categories: ["AI", "Cybersecurity", "Software Supply Chain", "Incident Response"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/16/redis.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Redis Discloses Security Incident Involving Stolen Backups and Credential Exposure

Redis has disclosed a security incident in which attackers gained unauthorized access to its development and software release infrastructure, resulting in the exposure of credentials and the theft of customer database backups. The initial compromise occurred on December 13. Redis is one of the world's most used in-memory data stores, commonly deployed as a database, cache, message broker, and streaming engine for applications requiring fast read and write operations.

## 🧩 Attack Timeline and Mechanics
According to a StepSecurity report, the attack involved two compromised engineering accounts:
- One account was used to push 27 commits across nine repositories within 15 minutes.
- The other account interacted with the Redis Cloud Terraform provider repository.

On the day following the initial compromise, a threat actor compromised GitHub tokens to add malicious workflows to public and internal Redis repositories. Redis explained that these workflows ran in internal repositories and exposed a limited number of credentials. The attackers also targeted a build environment with access to the private signing key used for Redis's APT repository, which verifies package authenticity on Debian and Ubuntu-based Linux distributions.

## ⚙️ Scope of Compromise
Redis confirmed that the attacker retrieved 8.4 MB of backup data from a small set of 26 entry-level Redis databases purchased through third-party services in Redis-managed storage. The project identified malicious workflow files in nine public repositories, including projects associated with Redis Search, RedisJSON, and Redis Time Series.

| Component | Status |
| :--- | :--- |
| Official Client Libraries | No signs of tampering |
| Distributed Software Packages | No signs of tampering |
| Container Images | No signs of tampering |
| APT Package Signing Key | Replaced by Redis |

Researchers found evidence that four workflow runs had been deleted, likely to reduce the trace left by the attack. StepSecurity noted that there is no evidence that the attacker attempted to abuse the stolen signing key as of their report.

## 💡 Broader Implications and Response
While the exposure of 26 customer database backups is relatively limited given the number of Redis deployments, the compromise of development infrastructure and release credentials raises broader software supply chain security concerns. StepSecurity has found possible connections to a similar attack against Beancount.io, though it lacks sufficient evidence to attribute both incidents to the same attacker.

Redis has replaced its package signing key and is instructing users who install or update the software through its official APT and RPM repositories to remove the old trusted key and configure the replacement. Those who installed or updated Redis software on or after December 14 should follow Redis's incident guidance and contact support if they have concerns; this date serves as a precautionary cutoff since no package tampering has been confirmed.

#Redis #SecurityBreach #SupplyChainSecurity #DataLeak #StepSecurity

---

*Source: [Redis suffers security breach exposing customer database backups](https://www.bleepingcomputer.com/news/security/redis-suffers-security-breach-exposing-customer-database-backups/)*
