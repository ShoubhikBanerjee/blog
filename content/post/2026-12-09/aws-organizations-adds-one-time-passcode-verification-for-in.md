---
title: "AWS Organizations Adds One-Time Passcode Verification for Invitation Acceptance"
slug: "aws-organizations-adds-one-time-passcode-verification-for-invitation-acceptance"
description: "AWS Organizations now supports one‑time passcode (OTP) verification for accepting invitations, adding an extra layer of protection against unauthorized account transfers."
date: 2026-12-09T06:16:07+05:30
tags: [AWS, Security, IAM, CloudManagement]
categories: ["AI", "Cloud Computing", "Security", "Identity And Access Management", "Infrastructure"]
image: "https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/08/otp-blog-main-image-1200x600-1.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Organizations Adds One-Time Passcode Verification for Invitation Acceptance

AWS Organizations now supports one‑time passcode (OTP) verification for accepting invitations, adding an extra layer of protection against unauthorized account transfers.

## 🔍 Overview
- OTP verification is required when an invitation to join an AWS Organization is marked for one‑time passcode.
- The OTP is sent to the invited account’s primary email address; the management account that sent the invitation does **not** receive it.

## 🛡️ How it works
1. **Inviter** – an administrator in the organization’s management account sends an invitation via the AWS Management Console or the `InviteAccountToOrganization` API.
2. **Invitation record** – Organizations creates a handshake (e.g., `h-examplehandshakeid111`) and emails the OTP to the invited account’s primary email address.
3. **Acceptor** – an IAM user or role in the invited account receives the OTP, needs the `organizations:AcceptHandshake` permission, and enters the OTP in the console or passes it with the handshake ID via the AWS CLI/SDK.
4. **Optional leave** – if the invited account is already in another organization, the acceptor also needs `organizations:LeaveOrganization`.
5. **Completion** – after a correct OTP is entered, the account moves to the new organization; the new management account assumes billing and SCP enforcement.

## ⚙️ Key details
- **OTP validity:** 15 minutes per code.
- **Invitation window:** 15 days; a new OTP can be requested if the previous one expires.
- **Region availability:** US East (N. Virginia) Region.
- **CLI requirement:** AWS CLI version 2.43.4 or later to pass an OTP.
- **Additional permission:** `organizations:ResendOneTimePasscode` is required to call the new `ResendOneTimePasscode` API operation.
- **Default SCP:** New organizations created in the console apply a default SCP that denies `organizations:LeaveOrganization` and `account:CloseAccount` for member accounts in specific regions (US East (N. Virginia), AWS GovCloud (US‑East), AWS GovCloud (US‑West), China (Beijing), China (Ningxia)).

## 🚀 Availability
- OTP verification is currently offered only in the US East (N. Virginia) Region.
- To use OTP with the AWS CLI, ensure you are running version 2.43.4 or later.

## 💡 Why it matters
- Adds the primary email address owner to the approval workflow, reducing the risk of unauthorized transfers between organizations.
- IAM permissions alone are no longer sufficient; an attacker would also need access to the invited account’s email.
- The OTP step cannot be bypassed, ensuring the account remains where it is until the correct code is entered.


![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/08/fig1-invitation-email-otc.png)

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/08/fig2-console-code-entered.png)

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/08/fig3-resend-otp-email.png)

#AWS #Security #IAM #CloudManagement

---

*Source: [AWS Organizations adds one-time passcode verification for accepting organization invitations | Amazon Web Services](https://aws.amazon.com/blogs/security/aws-organizations-adds-one-time-verification-code-to-organization-invitations/)*
