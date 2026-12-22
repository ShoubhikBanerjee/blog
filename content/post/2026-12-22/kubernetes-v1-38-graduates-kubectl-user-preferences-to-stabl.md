---
title: "Kubernetes v1.38 Graduates kubectl User Preferences to Stable"
slug: "kubernetes-v1-38-graduates-kubectl-user-preferences-to-stable"
description: "Kubernetes v1.38 marks the graduation of kubectl user preferences (kuberc) to stable, a development announced on behalf of the Kubernetes SIG CLI. This feature allows individual users to opt into..."
date: 2026-12-22T12:07:54+05:30
tags: [Kubernetes, kubectl, SIGCLI, DevOps]
categories: ["AI", "Cloud Computing", "DevOps Tools", "Container Orchestration"]
author: "Shoubhik Banerjee"
draft: false
---

# Kubernetes v1.38 Graduates kubectl User Preferences to Stable

Kubernetes v1.38 marks the graduation of kubectl user preferences (kuberc) to stable, a development announced on behalf of the Kubernetes SIG CLI. This feature allows individual users to opt into safer command-line behaviors without breaking scripts for other users.

## 🔍 Overview

The kubectl user preferences feature allows each user to customize their command-line experience.
* **Location:** By default, it is located in `~/.kube/kuberc` and is loaded by kubectl during every command invocation.
* **Generation:** You do not need to create it by hand. Running `kubectl kuberc view` will prompt kubectl to offer to generate a file if it does not already exist.
* **Management:** You can manage the file by editing it directly or using the `kubectl kuberc` command, which features two subcommands: `view` (to display the current file) and `set` (to set values in its sections).

## 🧩 How it works

Users can configure their kubectl experience through two primary mechanisms:
* **Aliases:** These let you create shorter alternatives to built-in kubectl commands, optionally with preset flags and arguments. For example, configuring and running `kubectl gj` will execute `kubectl get` with `output=json` as the default.
* **Defaults:** This section lets you set default values for kubectl flags. For example, `apply` commands will use `--server-side=true` by default, and `delete` commands will use `--interactive=true` by default.

## ⚙️ Key details

Credential Plugins allow users to execute binaries to acquire credentials for authenticating the client to the cluster. Because this mechanism previously provided no way to restrict which binaries could run, SIG CLI and SIG Auth have introduced policies that let users restrict which binaries are executed. Users can choose from three available policies:

| Policy | Description |
| :--- | :--- |
| **AllowAll** | No restrictions on which binaries are allowed to run. |
| **DenyAll** | No binaries may run as credential plugins (simplest and recommended option). |
| **Allowlist** | Only binaries on an explicit list may run as credential plugins. |

## 🚀 Availability

To use this feature, make sure to use kubectl v1.38 or later. If you encounter issues, running commands at `-v=5` provides all the debugging information crucial for reporting problems. While kubectl user preferences have graduated as a stable feature, further developments are expected in the future.

#Kubernetes #kubectl #SIGCLI #DevOps

---

*Source: [Kubernetes v1.38: kubectl user preferences (kuberc) are now stable](https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/)*
