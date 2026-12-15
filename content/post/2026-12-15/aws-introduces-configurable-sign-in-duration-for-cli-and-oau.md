---
title: "AWS Introduces Configurable Sign-In Duration for CLI and OAuth Applications"
slug: "aws-introduces-configurable-sign-in-duration-for-cli-and-oauth-applications"
description: "AWS has introduced a new capability allowing users to maintain authenticated sessions for up to 90 days for the AWS Command Line Interface (AWS CLI) and OAuth-enabled applications, such as the AWS..."
date: 2026-12-15T22:12:05+05:30
tags: [AWS, IAM, CloudSecurity, Authentication, DeveloperTools]
categories: ["AI", "Cloud Computing", "Identity Management", "Software Development"]
image: "https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2025/09/15/businessman-unlocking-lock-touch-screen-1260x630.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Introduces Configurable Sign-In Duration for CLI and OAuth Applications

AWS has introduced a new capability allowing users to maintain authenticated sessions for up to 90 days for the AWS Command Line Interface (AWS CLI) and OAuth-enabled applications, such as the AWS Model Context Protocol (MCP) server.

## 🧩 How it works

When a user authenticates via `aws login` or an MCP client, AWS creates an authenticated session that enables applications to obtain short-lived credentials without repeated sign-ins. Previously, this OAuth session was limited to 12 hours. The new Sign-In Duration setting allows administrators to configure this session length for individual IAM users and roles.

## ⚙️ Key details

*   **Duration:** Configurable for up to 90 days.
*   **Security:** Uses short-lived, automatically rotating credentials. Refresh tokens for extended sessions are signed with post-quantum signatures using the ML-DSA algorithm.
*   **Monitoring:** Each session has a unique Amazon Resource Name (ARN) for identification, and renewals are recorded in AWS CloudTrail as `CreateOAuth2Token` events.
*   **IdP Interaction:** The configured AWS Sign-In Duration takes precedence over external Identity Provider (IdP) session durations for supported OAuth applications.
*   **Management:** Administrators can list and revoke active sessions to maintain control over authenticated access.

## 💡 Why it matters

This feature provides an alternative to using long-lived static access keys, which do not rotate automatically and are harder to revoke. By enabling extended sessions, developers can avoid re-authenticating daily while maintaining the security benefits of the short-lived credential model.

### Important Considerations

| Setting | Description |
| :--- | :--- |
| Sign-In Duration | Governs the active OAuth session for CLI and MCP clients. |
| Maximum Session Duration | A separate IAM setting for general credential lifetimes. |
| Offboarding | Disabling a user in an external IdP does not automatically end an active sign-in session; it must be revoked manually. |

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/10/aws-sign-induraiton-figure-1.jpeg)

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/10/external-idp-sessions-figure-2.jpeg)

#AWS #IAM #CloudSecurity #Authentication #DeveloperTools

---

*Source: [Extend AWS sign-in duration up to 90 days for AWS CLI, SDK, and MCP | Amazon Web Services](https://aws.amazon.com/blogs/security/extend-aws-sign-in-duration-up-to-90-days-for-aws-cli-sdk-and-mcp/)*
