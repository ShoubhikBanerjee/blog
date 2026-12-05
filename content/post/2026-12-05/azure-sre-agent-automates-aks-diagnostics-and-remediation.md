---
title: "Azure SRE Agent Automates AKS Diagnostics and Remediation"
slug: "azure-sre-agent-automates-aks-diagnostics-and-remediation"
description: "A new fully automated Azure environment is available for demonstrating Azure SRE Agent capabilities. Users can deploy a breakable multi-service application on AKS and allow the SRE Agent to diagnose..."
date: 2026-12-05T22:07:35+05:30
tags: [S, R, E, A, g, e, n, t, A, z, u, r, e, K, u, b, e, r, n, e, t, e, s, D, e, v, O, p, s, A, I, K, 8, s, A, u, t, o, m, a, t, i, o, n]
categories: ["AI", "A", "I", "A", "g", "e", "n", "t", "s", ",", "A", "z", "u", "r", "e", ",", "K", "u", "b", "e", "r", "n", "e", "t", "e", "s", ",", "O", "p", "e", "r", "a", "t", "i", "o", "n", "s"]
image: "https://avatars.githubusercontent.com/u/23407342?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Azure SRE Agent Automates AKS Diagnostics and Remediation

A new fully automated Azure environment is available for demonstrating Azure SRE Agent capabilities. Users can deploy a breakable multi-service application on AKS and allow the SRE Agent to diagnose and fix issues.

## 🧩 Capabilities and Configuration

The deployment utilizes a configuration layer that includes:

- Knowledge base runbooks
- Custom agents
- Connectors
- Scheduled tasks

**Custom Agents** include:

| Agent Name | Capability |
| :--- | :--- |
| incident-handler | Alert investigation |
| cluster-health-monitor | Proactive checks |
| code-analyzer | GitHub source code RCA |

**Connectors** available include the following:

- Azure Monitor and Microsoft Learn MCP
- Optional Outlook email
- Optional GitHub MCP source-code search

Scheduled tasks perform the following actions:

- Daily health
- Daily RBAC/cost/network audit
- Hourly automation-health checks

## 📊 Observability and Monitoring

The setup includes a full observability stack comprising Log Analytics, Application Insights, and Managed Grafana. Observability views provided include Container Insights ingestion verification and an AKS Grafana dashboard.

Container Insights uses the current `ContainerLogV2` profile and verifies the monitoring agent, DCR association, log records, and Kubernetes inventory before deployment is considered ready. Additionally, the deployment verifies recent Container Insights records and provisions the `SRE Lab - AKS Overview` dashboard.

## 💰 Configuration Details

The configuration parameters provide the following cost estimates:

| Configuration | Daily Cost | Monthly Cost |
| :--- | :--- | :--- |
| Default deployment | ~$22-28 | ~$650-850 |
| + SRE Agent | ~$32-38 | ~$950-1,150 |

## 🚀 Deployment and Interaction

Deployment is automated via Bicep and requires Azure CLI with Bicep CLI 0.32.4 or later, along with kubectl and kubelogin. The deployment preflight verifies required AKS provider and subscription feature registration, regional VM size availability, and sufficient vCPU quota.

To verify configuration, users can check "Builder > Agent Canvas" and "Knowledge Files" in the Open SRE Agent Portal (URL displayed in deployment output or visit [sre.azure.com](https://sre.azure.com)).

Users interact with the environment by opening a terminal and typing `menu` to see available commands, including break scenarios, fix commands, and kubectl shortcuts.

### Diagnostic Queries

The SRE Agent can be directed with specific queries such as:

- "Why are pods crashing in the pets namespace?"
- "Run a health check on my cluster"
- "Trace the dependency chain — what broke first?"

### GitHub Integration

For application service-code RCA, users connect the upstream `Azure-Samples/aks-store-demo` repository or their fork. GitHub issue creation remains reviewable and scoped to the selected repository and branch, while pull-request writes are prohibited.

### Incident Response

The standard deployment includes the Azure Monitor automation profile: four one-minute log alerts, the default action group, and scheduled SRE Agent health and audit tasks. This supports incident response with an enabled Review-mode AKS response plan.

### Prerequisites

For a consistent development experience, a Dev container is recommended.

#S #R #E #A #g #e #n #t #, # #A #z #u #r #e #K #u #b #e #r #n #e #t #e #s #, # #D #e #v #O #p #s #, # #A #I #, # #K #8 #s #, # #A #u #t #o #m #a #t #i #o #n

---

*Source: [matthansen0/azure-sre-agent-sandbox](https://github.com/matthansen0/azure-sre-agent-sandbox)*
