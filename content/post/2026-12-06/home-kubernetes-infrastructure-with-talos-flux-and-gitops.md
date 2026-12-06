---
title: "Home Kubernetes Infrastructure with Talos, Flux, and GitOps"
slug: "home-kubernetes-infrastructure-with-talos-flux-and-gitops"
description: "A mono repository manages home infrastructure and a Kubernetes cluster, following Infrastructure as Code (IaC) and GitOps practices."
date: 2026-12-06T22:07:20+05:30
tags: [Kubernetes, GitOps, Talos, Flux, Homelab]
categories: ["AI", "DevOps", "Cloud Infrastructure", "Kubernetes", "Automation"]
image: "https://avatars.githubusercontent.com/u/213795?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Home Kubernetes Infrastructure with Talos, Flux, and GitOps

## 🏗️ Overview
A mono repository manages home infrastructure and a Kubernetes cluster, following Infrastructure as Code (IaC) and GitOps practices.

## 🧩 How it works
The cluster is deployed using Talos, with Flux serving as the primary GitOps tool. Flux watches the `kubernetes` folder in the repository to make changes to the cluster based on the state of the Git repository.
*   **GitOps Flow:** Renovate watches the repository for dependency updates and creates pull requests automatically. Once a pull request is merged, Flux applies the changes to the cluster.
*   **Kustomization Logic:** Flux searches the `kubernetes/apps` folder recursively. It stops at top-level `kustomization.yaml` files to apply listed resources. These files typically contain a namespace resource and Flux kustomizations, which apply `HelmRelease` or other application resources.
*   **Dependency Management:** A Kustomization can depend on other Kustomization resources; Flux applies a Kustomization only after its dependencies are healthy.

## ⚙️ Key details
The infrastructure utilizes specific tools for networking, security, storage, and automation:

| Component | Function |
| :--- | :--- |
| Talos | Deploys the Kubernetes cluster |
| Cilium | Provides eBPF-based networking |
| Envoy-Gateway | Routes HTTP traffic to applications using the Gateway API |
| Cloudflared | Sends public traffic through a Cloudflare tunnel |
| External-DNS | Automatically keeps DNS records in sync |
| Cert-Manager | Manages SSL/TLS certificates |
| External-Secrets & 1Password Connect | Injects secrets into Kubernetes |
| Rook | Provides distributed storage for persistent volumes |
| Kopiur | Handles backups and restores |
| Spegel | Runs a stateless OCI image mirror inside the cluster |
| Actions-Runner-Controller | Runs self-hosted GitHub Actions runners in the cluster |

The cluster operates as a semi-hyper-converged system, where workloads and block storage share node resources. A separate server running ZFS provides NFS/SMB shares, bulk file storage, and backups. Developers can explore these practices using the `onedr0p/cluster-template` repository.

## 💡 Why it matters
The system integrates continuous integration workflows by running self-hosted GitHub Actions runners directly within the Kubernetes cluster, allowing for automated updates and application deployment through a standardized Git repository.

#Kubernetes #GitOps #Talos #Flux #Homelab

---

*Source: [onedr0p/home-ops](https://github.com/onedr0p/home-ops)*
