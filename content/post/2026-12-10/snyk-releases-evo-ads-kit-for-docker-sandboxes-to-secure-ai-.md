---
title: "Snyk Releases Evo ADS Kit for Docker Sandboxes to Secure AI Agents"
slug: "snyk-releases-evo-ads-kit-for-docker-sandboxes-to-secure-ai-agents"
description: "Snyk has released the Evo ADS kit for Docker Sandboxes, a security layer that runs inside isolated agent environments to manage supply chain risks, behavior governance, and output assurance for..."
date: 2026-12-10T22:09:02+05:30
tags: [Snyk, Docker, AIagents, Security, DevSecOps]
categories: ["AI", "Software Security", "AI Agents", "Developer Tools", "Cybersecurity"]
image: "https://res.cloudinary.com/snyk/image/upload/v1671633728/wordpress-sync/feature-5FoCS2.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Snyk Releases Evo ADS Kit for Docker Sandboxes to Secure AI Agents

Snyk has released the Evo ADS kit for Docker Sandboxes, a security layer that runs inside isolated agent environments to manage supply chain risks, behavior governance, and output assurance for coding agents.

## 🔍 Overview
Agentic software factories are evolving from single developer-agent pairs to teams running many coding agents in parallel. Each agent picks up tasks, writes code, and opens pull requests. Docker Sandboxes address the security risk of this parallelism by placing each agent in its own microVM. This isolation ensures that a rogue command cannot reach the host, and new agents run without adding risk to the developer's machine. The Snyk Evo ADS kit connects these two components by loading security pillars into the sandboxed agent at startup.

## 🧩 How it works
The Snyk Evo ADS kit is a Docker Sandbox mixin built on Sandbox Kits v3, an OCI-based kit format that Docker is contributing to the CNCF. When a sandbox starts, the kit installs the Evo ADS and Evo Dependency Firewall components selected by the user. It detects which agent is present—such as Claude Code, Cursor, or Codex—and automatically installs the right hooks and skills/commands for that agent, eliminating the need to clone a repository.

The kit comprises four main pillars:

| Component | Function |
| :--- | :--- |
| **Agent Supply Chain Security** | Inventories every Skill, MCP server, and tool the agent has access to, flagging risks like prompt injection, tool poisoning, and hardcoded secrets. It runs at startup and every 15 minutes. |
| **Agent Behavior Governance** | Enforces Evo MCP Governance policy inside the agent's execution loop. If the agent calls a tool on an MCP server that is not on the allowed list or is risky, Evo creates an issue or blocks the call before it runs, depending on policy. |
| **Agent Output Assurance (Snyk Studio)** | Uses Secure at Inception hooks to scan agent-written code in the background as each file is saved. If a new finding appears before the agent finishes its turn, the agent is sent back to fix the issue. |
| **Evo Dependency Firewall** | Routes npm, pip, and uv through the tenant's Snyk registry. Every package the agent requests is checked against policy; known malware is blocked, and versions within a cooldown window are held back in favor of the newest allowed version. |

## ⚙️ Key details
- **Isolation:** The microVM boundary limits the blast radius of bad agent decisions, preventing misconfigured tool calls from reaching the host filesystem or credentials.
- **Reporting:** Agent Supply Chain Security and Agent Behavior Governance report to the Evo console under the same sandbox identity, consolidating findings in one place.
- **Local Execution:** Agent Output Assurance (Snyk Studio) runs locally inside the sandbox and does not report to Evo yet.
- **Logging:** Evo Dependency Firewall logs install requests under Application Supply Chain for the whole tenant, rather than per sandbox.
- **Visibility:** The Evo Machines view provides security teams with a live inventory of sandboxes, listing each as its own machine identified by its Docker sandbox name and ID.
- **Testing:** In testing, a single Cursor sandbox reported 7 MCP servers and 69 skills. With Evo's Allowed MCP Servers policy set to block and one server approved, a second off-list server was blocked.

## 🚀 Availability
- **July:** Snyk began working with Docker’s team to load Evo ADS pillars into sandboxed agents at startup.
- **September:** The Snyk Evo ADS kit for Docker Sandboxes was released, covering Agent Supply Chain Security, Agent Behavior Governance, and Agent Output Assurance.
- **Current:** The kit now includes Evo Dependency Firewall in Open Preview.

![figure](https://res.cloudinary.com/snyk/image/upload/f_auto,c_limit,w_2560,q_auto/v1796851130/Snyk_Blog_Evo_Machines_view_one_machine_per_sandbox_MCP_servers_and_skills_counted_vihzti.png)

![figure](https://res.cloudinary.com/snyk/image/upload/f_auto,c_limit,w_2560,q_auto/v1796851131/Snyk_Blog_Evo_MCP_Governance_unapproved_server_blocked_in_the_sandbox_xocvz6.png)

![figure](https://res.cloudinary.com/snyk/image/upload/f_auto,c_limit,w_2560,q_auto/v1796851130/Snyk_Blog_Secure_at_Inception_hook_flags_the_issue_agent_fixes_it_rescan_is_clear_d8rokj.png)

#Snyk #Docker #AIagents #Security #DevSecOps

---

*Source: [Secure AI Agents in Docker Sandboxes with Snyk Evo | Snyk](https://snyk.io/blog/contained-and-visible-bringing-agentic-development-security-and-dependency-firewall-into-docker/)*
