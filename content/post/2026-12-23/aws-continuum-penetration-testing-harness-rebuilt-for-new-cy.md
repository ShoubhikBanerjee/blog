---
title: "AWS Continuum Penetration Testing Harness Rebuilt for New Cyber Models"
slug: "aws-continuum-penetration-testing-harness-rebuilt-for-new-cyber-models"
description: "Amazon Web Services has updated AWS Continuum for Penetration Testing by rebuilding its multi-agent architecture around the latest cyber models. This update allows the system to plan tests..."
date: 2026-12-23T12:07:02+05:30
tags: [AWS, Cyphe, AIagents, Security, PenetrationTesting]
categories: ["AI", "Cybersecurity", "AI Agents", "Cloud Computing", "Automated Testing"]
image: "https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/22/arch-post-for-social.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Continuum Penetration Testing Harness Rebuilt for New Cyber Models

Amazon Web Services has updated AWS Continuum for Penetration Testing by rebuilding its multi-agent architecture around the latest cyber models. This update allows the system to plan tests dynamically rather than following predefined vulnerability checklists, significantly improving detection rates in internal benchmarks.

## 🔍 Overview
AWS Continuum for Penetration Testing is a capability that helps find security issues in applications at machine speed by testing them the way an attacker would. Initially made generally available in early 2026, the original design used a multi-agent architecture built for models available at that time. These earlier models could execute individual exploits with clear instructions but could not sustain open-ended testing across large applications. As a result, the initial architecture divided work among specialized workers, each assigned to one predefined vulnerability class.

## 🧩 How it works
The new architecture is built around models that can approach an application like an experienced tester. These models form their own hypotheses about application weaknesses, write and adapt exploits as they learn how the application responds, and chain multiple steps into single attack paths. The updated harness no longer tells agents exactly what to test. Instead, it allows them to plan from the application in front of them, assigns workers to specific threat hypotheses, and feeds learning from each round into the next.

## ⚙️ Key details
- **Benchmark Methodology:** Internal benchmarks use 22 widely used open source web applications seeded with 122 vulnerabilities from OWASP Top 10 categories. A second benchmark isolates architecture performance across 47 applications.
- **Detection Improvements:** Testing without source code, detection of verified vulnerabilities rose from 42 percent at launch to 70 percent with the new architecture. With source code, detection reached 81 percent.
- **Accuracy:** Security engineers reviewed findings produced with source code and confirmed approximately 9 out of 10 as real, exploitable security defects.
- **Performance Attribution:** The 28-point gain without source code was attributed to a 12-point model upgrade and a 16-point architectural change.

| Architecture Variant | Source Code Used | Detection Rate |
| :--- | :--- | :--- |
| Original agent at launch | No | 42% |
| Same architecture, frontier cyber model | No | 54% |
| New architecture | No | 70% |
| New architecture | Yes | 81% |
| New architecture (47-app benchmark) | N/A | 79% |
| Previous architecture (47-app benchmark) | N/A | 48% |

## 🚀 Availability
The new architecture was deployed on October 28, 2026. Users test the system the way a customer would, providing the application’s URL and user credentials, with source code recommended for optimal results.

## 💡 Why it matters
By shifting from static vulnerability classes to dynamic hypothesis formation and exploit chaining, the updated architecture allows the system to sustain complex testing across large applications without a script or checklist. This approach enables the service to more effectively identify how roles could cross security boundaries and replicate attacks through multiple steps.

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/21/continuum-benchmark-calibrated-Figure-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/21/new-arch-Figure-2.png)

#AWS #Cyphe #AIagents #Security #PenetrationTesting

---

*Source: [Inside the new architecture behind AWS Continuum for Penetration Testing | Amazon Web Services](https://aws.amazon.com/blogs/security/inside-the-new-architecture-behind-aws-continuum-for-penetration-testing/)*
