---
title: "Cloudflare introduces Cloud Workload Security for inline API policy enforcement"
slug: "cloudflare-introduces-cloud-workload-security-for-inline-api-policy-enforcement"
description: "Cloudflare is introducing Cloud Workload Security (CWS) in beta, a new approach to security that moves checks directly into the API request path to prevent misconfigurations before resources are..."
date: 2026-12-10T22:09:02+05:30
tags: [CloudSecurity, API, Cloudflare, DevSecOps, PolicyAsCode]
categories: ["AI", "Cloud Security", "API Management", "Infrastructure as Code", "Compliance"]
image: "https://blog.cloudflare.com/_emdash/api/media/file/01M9BK9JTV4EEA7AHJKCXR2K7X.png"
author: "Shoubhik Banerjee"
draft: false
---

# Cloudflare introduces Cloud Workload Security for inline API policy enforcement

Cloudflare is introducing Cloud Workload Security (CWS) in beta, a new approach to security that moves checks directly into the API request path to prevent misconfigurations before resources are created.

## 🧩 How it works
CWS operates as a proxy deployed locally within your environment, ensuring that you maintain full ownership of your data and logs. It evaluates API calls made by developers, CI/CD pipelines, or workloads against defined guardrails. If a request breaks policy, it is blocked inline and actionable feedback is returned to the caller. This allows developers to fix deployment code before infrastructure is ever created, stopping misconfigurations at the source. Security teams can simultaneously forward all event data directly to SIEMs like Splunk for centralized auditing.

The system identifies risks that native authorization checks might miss. For example, an API call can pass permission checks and still create an unsafe resource, such as an unencrypted database or a publicly accessible function. CWS introduces a control point in the API call path to ensure the resource complies with policy before reaching the cloud provider.

### Example: AWS Security Groups
An AWS identity and access management (IAM) policy can grant a pipeline permission to add security group rules without restricting ports or source IP ranges. CWS maps attempts to open Secure Shell (SSH) access on port 22 from any IPv4 address (0.0.0.0/0) to the same AWS operation, `ec2:AuthorizeSecurityGroupIngress`. It evaluates the request parameters against the same policy, blocking requests containing the public range. If a private range such as `10.0.0.0/8` is specified, the request passes the CWS policy check and continues to AWS. The same policy can be extended to block the IPv6 equivalent range `::/0` and protect against later changes through `ec2:ModifySecurityGroupRules`.

### Example: Cloudflare R2
A team with EU data residency requirements can configure a CWS policy to block R2 bucket-creation requests that do not specify the EU jurisdiction. CWS checks this setting in requests made through the Cloudflare REST API before the bucket is created.

## 💡 Why it matters
Traditional workflows can result in a developer accidentally setting a `PubliclyAccessible` parameter to `true`, causing the cloud provider to create a cluster exactly as requested, potentially making company data publicly reachable. CWS moves this decision into the request path. It checks API calls before they reach the cloud provider, blocks the risky create request, and returns feedback so the developer can correct the parameter and redeploy. The misconfigured cluster is never deployed publicly, so there is no exposed resource to remediate. On the first attempt, CWS identifies the breach of policy, blocks the request, and tells the developer why. The corrected request then passes policy evaluation and continues for execution, resulting in a resource created without any public exposure.

## 🚀 Availability
CWS is currently in beta with support for AWS, Google Cloud, and Cloudflare APIs.

#CloudSecurity #API #Cloudflare #DevSecOps #PolicyAsCode

---

*Source: [Introducing Cloud Workload Security: A policy check before cloud changes](https://blog.cloudflare.com/introducing-cloud-workload-security/)*
