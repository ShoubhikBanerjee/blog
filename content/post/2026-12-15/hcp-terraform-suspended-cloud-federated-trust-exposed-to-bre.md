---
title: "HCP Terraform Suspended: Cloud Federated Trust Exposed to Breach"
slug: "hcp-terraform-suspended-cloud-federated-trust-exposed-to-breach"
description: "HCP Terraform has been suspended since December 9, 2026. As of December 14, it is not yet clear what caused the suspension or whether it is connected to the December 5 malicious activity involving..."
date: 2026-12-15T22:12:05+05:30
tags: [HCPTerraform, OIDC, CloudSecurity, FederatedTrust, HashiCorp, CICD]
categories: ["AI", "Cloud Security", "Identity and Access Management", "DevSecOps", "Incident Response"]
image: "https://www.bleepstatic.com/content/posts/2026/12/14/Keys-can't-be-rotated_BC_Token-Security.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# HCP Terraform Suspended: Cloud Federated Trust Exposed to Breach

HCP Terraform has been suspended since December 9, 2026. As of December 14, it is not yet clear what caused the suspension or whether it is connected to the December 5 malicious activity involving HashiCorp's CI systems. HashiCorp stated on December 11 that a small subset of HCP Terraform customers had been affected and notified directly, but it has not confirmed that attackers issued workload identity tokens or accessed customers' cloud environments.

## 🔍 Overview

- HCP Terraform suspended since December 9, 2026 (as of December 14).
- Connection to the December 5 malicious activity on HashiCorp's CI systems remains unconfirmed.
- HashiCorp reported a small subset of customers affected; no confirmation yet of workload identity token issuance or customer cloud access.
- HashiCorp stated there is no evidence its release-signing key, Signore1, was compromised or exfiltrated. Whether the same is true for the keys HCP Terraform uses to sign identity tokens accepted by AWS, Azure, and Google Cloud is unknown.

## 🧩 How OIDC Federation Works

Under OpenID Connect (OIDC) federation, a cloud identity (an AWS role, an Entra app, or a Google Cloud workload identity pool) trusts an external issuer. Conditions on the token's subject and other claims determine which jobs receive credentials, and the cloud checks each token against the platform's published public keys.

GitHub Actions, GitLab, and HCP Terraform can all connect to AWS, Azure, and Google Cloud via these federated trust relationships. Federation removes standing secrets from the pipeline, but at a cost: when a trusted provider is breached, rotating the secrets still leaves you exposed, because as long as whoever is inside the platform can issue tokens for your projects, your clouds will honor them. In other words, nothing for you to rotate. You can only narrow the trust or revoke it.

## ⚙️ Key Details

- About 5,200 AWS roles and Entra apps in monitored environments trust a CI/CD issuer.
- In instances where a cloud trusts HCP Terraform directly, more than four in five of the roles and apps that trust it have admin-level access.
- HCP Terraform's subject format: `organization:<org>:project:<project>:workspace:<workspace>:run_phase:<phase>`.
- A condition such as `organization:acme:project:*:workspace:*:run_phase:*` lets any workspace run in the organization take the role.
- For GitHub Actions, `repo:acme/*` does the same for repositories that use the name-only subject.
- Repos created after July 15, 2026 include the owner and repo IDs in the subject line, so trust conditions may expect a different format.
- Secrets stored in Terraform state sit inside the breached service and keep every secret Terraform created readable to anyone with access to it, admin passwords and keys included.

## 🛡️ Remediation Steps by Cloud

| Cloud | What to check |
|---|---|
| AWS | List the OIDC providers trusted by the account, as well as the roles with a trust policy that names a provider. |
| Azure | Look for app registrations whose federated credentials name the issuer. Collect the appId and the service principal's object ID; sign-in logs record both, and role assignments are keyed on the object ID. |
| Google Cloud | List the providers in each workload identity pool and the service accounts the pool can impersonate. |

- Revoking the trust can prevent new sessions through that trust, but it does not necessarily invalidate credentials already issued.
- When the service returns, restore the trust only once HashiCorp says the workload identity token keys are either safe or have been rotated.
- Ideally, restore trust just for named workspaces, as narrowing limits the runs that can take the role.

## 💡 Why It Matters

When a cloud provider trusts an external platform to issue short-lived credentials, rotating stored secrets is not enough. Security teams must also know which identities that platform can assume, what those identities can access, and how to revoke that trust. The HCP Terraform suspension is a concrete example: the federated relationships that eliminate long-lived secrets from pipelines introduce a single point of failure in the issuer, and the blast radius in monitored environments tends to lead to admin.

#HCPTerraform #OIDC #CloudSecurity #FederatedTrust #HashiCorp #CI/CD

---

*Source: [Cloud security: Credentials can be rotated, but trust can't](https://www.bleepingcomputer.com/news/security/cloud-security-credentials-can-be-rotated-but-trust-cant/)*
