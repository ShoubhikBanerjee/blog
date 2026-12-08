---
title: "Splunk Integrates Agentic Workflows with AWS Security Services"
slug: "splunk-integrates-agentic-workflows-with-aws-security-services"
description: "Traditional security information and event management (SIEM) tools often require months of custom configuration, expensive staffing, and significant cost before providing value. To address these..."
date: 2026-12-08T06:13:21+05:30
tags: [A, I, a, g, e, n, t, s, S, e, c, u, r, i, t, y, o, p, e, r, a, t, i, o, n, s, A, W, S, S, e, c, u, r, i, t, y, S, p, l, u, n, k, T, h, r, e, a, t, d, e, t, e, c, t, i, o, n]
categories: ["AI", "A", "I", "A", "g", "e", "n", "t", "s", ",", "A", "W", "S", "C", "l", "o", "u", "d", ",", "S", "e", "c", "u", "r", "i", "t", "y", "O", "p", "e", "r", "a", "t", "i", "o", "n", "s", ",", "T", "h", "r", "e", "a", "t", "D", "e", "t", "e", "c", "t", "i", "o", "n"]
image: "https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/01/SecOps-on-AWS.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Splunk Integrates Agentic Workflows with AWS Security Services

Traditional security information and event management (SIEM) tools often require months of custom configuration, expensive staffing, and significant cost before providing value. To address these challenges, Splunk has introduced Splunk SecOps on AWS, an agentic security operations solution that combines AWS security services with Splunk’s security analytics and more than 20 years of security operations experience.

## 🤖 Agentic Security Operations
The solution pairs Splunk’s analytics with AWS scale. It includes ready-to-use detections informed by Splunk Threat Research, agent-assisted workflows, and an open ecosystem. The goal is to triage, investigate, and resolve threats faster than manual operations allow.

## 🔗 Integration and Data Management
The solution connects directly to AWS Security Hub, Amazon GuardDuty, and Amazon CloudWatch through guided onboarding, requiring no custom integration work. Findings arrive via continuous sync with Security Hub, allowing triage to begin immediately. If Security Hub is not used, the solution can ingest findings directly from GuardDuty.

*   **Data Location:** Your data stays in your AWS account.
*   **Storage Normalization:** AWS and third-party logs are stored in CloudWatch, where the unified data store can normalize them to the Open Cybersecurity Schema Framework (OCSF) and make them available in Amazon S3 Tables.
*   **Search:** Federated search allows detection and investigation across AWS and third-party data lakes without moving it.

## 🧠 AI Agents and Workflow
Splunk SecOps on AWS features AI agents that run on Amazon Bedrock. These agents correlate alerts, pull context, and recommend next steps. The agents handle repetitive tasks so analysts can focus on decisions requiring human judgment.

When a potential threat is detected:
*   The Triage agent picks up the alert in real time.
*   It pulls related context from across the AWS environment.
*   It either resolves the issue using analyst-approved response actions or escalates it with a full briefing.

Analysts do not script each step. Instead, they tell the product the outcome they want, and the agents figure out how to achieve it.

## 🛡️ Governance and Control
Humans remain in control of strategy, guardrails, and oversight. Each agent action is logged to a Splunk audit index.

**Automation vs. Approval**

| Action Type | Example | Requirement |
| :--- | :--- | :--- |
| **Automation** | Enriching a finding, opening a ticket | Low-risk actions may run automatically |
| **Approval** | Containment actions (isolating an instance), disabling an access key | Require analyst approval |

**Permissions and Handoff**
*   **Access:** during onboarding, Splunk SecOps on AWS connects to AWS services using AWS IAM temporary delegation. You approve a time-limited, scoped set of permissions, eliminating the need for long-lived credentials.
*   **Operational Handoff:** If an investigation points to an operational cause—such as a failed deployment or misconfiguration—the solution can hand context to AWS DevOps Agent for operational investigations, allowing security and operations teams to align on a single timeline.

## 🚀 Availability and Deployment
*   **Current Status:** The solution is available today in beta through the early adopter program.
*   **Future Availability:** Availability in the AWS Marketplace is planned for the first half of 2027.
*   **Provisioning:** Guided provisioning is designed to take a team from subscription to first useful output the same day.

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/11/30/splunk-secops-arch-diagram-Figure-1.png)

#A #I # #a #g #e #n #t #s #, # #S #e #c #u #r #i #t #y # #o #p #e #r #a #t #i #o #n #s #, # #A #W #S # #S #e #c #u #r #i #t #y #, # #S #p #l #u #n #k #, # #T #h #r #e #a #t # #d #e #t #e #c #t #i #o #n

---

*Source: [Introducing Splunk SecOps on AWS: Agentic SecOps, built for AWS | Amazon Web Services](https://aws.amazon.com/blogs/security/introducing-splunk-secops-on-aws-agentic-secops-built-for-aws/)*
