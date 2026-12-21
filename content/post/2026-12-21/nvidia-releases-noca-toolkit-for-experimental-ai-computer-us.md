---
title: "NVIDIA releases NOCA toolkit for experimental AI computer-use agents"
slug: "nvidia-releases-noca-toolkit-for-experimental-ai-computer-use-agents"
description: "NVIDIA has released the Open Computer Agent (NOCA), an experimental toolkit designed for researchers studying secure computer use by AI agents. The tool enables users to run agents across multiple..."
date: 2026-12-21T06:07:19+05:30
tags: [NVIDIA, AIAgents, ComputerUse, CLI, Research]
categories: ["AI", "AI Agents", "Developer Tools", "Machine Learning", "Cybersecurity"]
image: "https://avatars.githubusercontent.com/u/1728152?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA releases NOCA toolkit for experimental AI computer-use agents

NVIDIA has released the Open Computer Agent (NOCA), an experimental toolkit designed for researchers studying secure computer use by AI agents. The tool enables users to run agents across multiple desktops from a single terminal, specifically targeting workflows in isolated environments.

## 🔍 Overview
NOCA is a computer-use agent and CLI designed for desktop, browser, and terminal workflows. It allows researchers to run tasks on isolated target machines, vary the models used for planning and execution, and inspect tool approvals, recorded actions, and outcomes.

## 🧩 How it works
The workflow begins with the user or automation running CLI commands to provision a target VM and start computer, browser, and terminal services on it. The CLI then creates an OpenShell sandbox from the agent image and links it to the VM. Inside this sandbox, the agent calls the VM's services over HTTPS and queries the configured model endpoint for the next action. Throughout the process, the CLI routes model requests and keeps provider credentials out of the sandbox, saving task state and execution events for inspection.

## ⚙️ Key details
The toolkit consists of several distinct components that work together to facilitate experimentation:
* **CLI (Go)**: Creates and manages VMs and agent sandboxes, routes model requests, and starts and monitors tasks.
* **Agent (Python)**: An experimental package built on Pydantic AI that handles planning, tool execution, and result assessment with computer, browser, and terminal tools.
* **VM services**: HTTPS services on the target machine that allow the agent to control its screen, browser, and terminal.
* **OpenShell**: Provides the sandbox in which the agent runs, featuring runtime controls for filesystem and network access.
* **Documentation site**: Setup guides, architecture notes, and CLI reference built with Fern.

## 🎓 Research Applications
NOCA supports specific areas of investigation for AI safety and performance:
* **Security controls**: Studying how sandbox policies, credential separation, and tool approvals constrain agent access and actions.
* **Planning and execution**: Investigating how agents convert natural-language goals into actions across graphical applications, browsers, and shells.
* **Model configurations**: Comparing different models used for planning, execution, and assessment.
* **Task analysis**: Inspecting recorded actions, intermediate state, and outcomes to study agent behavior and failure cases.

## 🚀 Availability
The code, setup guides, and example runs are published as GitHub release archives and installed by the CLI. The agent is available as the container image `ghcr.io/nvidia/noca`. The target machine is separate from the agent sandbox, and its controllers act through the target user's session. For example, the toolkit supports parallel execution, such as an experiment with eight VMs, eight sandboxes, and eight tasks running in parallel scripted from one terminal.

#NVIDIA #AIAgents #ComputerUse #CLI #Research

---

*Source: [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)*
