---
title: "GitHub November Availability Report: Azure Migration and Actions Incident"
slug: "github-november-availability-report-azure-migration-and-actions-incident"
description: "In November, GitHub experienced five incidents resulting in degraded performance across its services. The team continues to share monthly updates on the work behind GitHub's availability and..."
date: 2026-12-10T18:17:30+05:30
tags: [GitHub, DevOps, Infrastructure, CloudMigration, Azure]
categories: ["AI", "Engineering", "Cloud Computing", "Reliability Engineering", "Developer Tools"]
image: "https://blog.github.com/wp-content/uploads/2025/09/wallpaper-generic-blog-header.png"
author: "Shoubhik Banerjee"
draft: false
---

# GitHub November Availability Report: Azure Migration and Actions Incident

In November, GitHub experienced five incidents resulting in degraded performance across its services. The team continues to share monthly updates on the work behind GitHub's availability and reliability, highlighting recent infrastructure milestones and a significant service disruption.

## 🚀 Availability

The short version of November is that github.com now runs mostly on independently scalable Azure capacity and has started serving traffic from a second Azure region. However, incidents in mid-November and early December showed that the team still has to find and remove new limits that come with new infrastructure.

## 🏗️ Key Infrastructure Updates

The biggest milestone came on Saturday, December 5, when six tightly coupled core databases were moved to Azure Central US together. This move included the databases behind repositories, issues, pull requests, and sign-in. The team chose a low-traffic weekend window and moved related background work at the same time; the next weekday peak was uneventful.

Key metrics and changes from this period include:
- **Database Migration**: With the December 5 move, 46 of 51 production MySQL primaries now run in Azure, up from 32 at the start of November. Four of the remaining five will move this month, while the last one, which supports Git storage, is expected to move in January.
- **Traffic Distribution**: Before the December 5 move, Central US served a peak of 78.6% of requests to GitHub's core application. The latest reading after the move puts it at roughly 90%. Most customer requests now run on this footprint.
- **Capacity Expansion**: Since March, traffic to migrated services has more than doubled. To stay ahead of this growth, each of the nine Central US Kubernetes clusters was expanded from 880 to 1,030 nodes, and load-balancer capacity was nearly doubled.
- **Multi-Region Traffic**: On December 1, East US 3 served its first production traffic. It is currently small, handling about 1% of github.com traffic (read requests only), with a goal to grow it to roughly 30% of read traffic by year end.
- **Load Shedding**: Priority-based load shedding is now deployed at every compute site. In a planned production test limited to staff repositories, it rejected lower-priority requests while Git clones and pages serving issues and pull requests stayed available.
- **Disaster Recovery**: A database move was run as a disaster-recovery exercise. It recovered in 4 minutes and 40 seconds with no data loss, against a one-hour target.

## ⚠️ GitHub Actions Incident

Customers reported that GitHub Actions workflow runs failed to start, stopped updating partway through, or showed the wrong status. At the worst point, 65% of workflow runs were affected. Services that depend on Actions were also degraded, including:
- Webhooks
- GitHub Pages deployments
- Copilot code review
- GitHub Enterprise Importer migrations

The incident occurred during a planned migration of a core Actions database to a new cloud region. GitHub shifted Actions service traffic to the new region in stages while actively monitoring each one. As more traffic shifted, requests exceeded GitHub’s configured internal rate limits and capacity in the new region, causing a large share of them to be rejected.

These limits were set too low prior to the migration due to a change in the scope of the rate limit counters in the new region compared to the original data centers. Services retried those requests but did not treat rate-limit responses as failures, causing them to keep retrying rather than backing off. As a result, GitHub Actions could not reliably create or update workflow runs, leading to failures in dependent services.

![figure](https://blog.github.com/media/blog/github-availability-report-november-2026/0-nov9-actions-workflow-runs-failing.png)

![figure](https://blog.github.com/images/categories/engineering.png)

#GitHub #DevOps #Infrastructure #CloudMigration #Azure

---

*Source: [GitHub availability report: November 2026](https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/)*
