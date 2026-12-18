---
title: "AWS Announces IAM Cross‑Organization Delegation and Access (CODA)"
slug: "aws-announces-iam-crossorganization-delegation-and-access-coda"
description: "Today AWS announced IAM Cross Organization Delegation and Access (CODA), a new capability in AWS Identity and Access Management (IAM)."
date: 2026-12-18T06:20:06+05:30
tags: [AWS, IAM, Security, Cloud]
categories: ["AI", "Cloud Computing", "Security", "Identity and Access Management"]
image: "https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/05/04/lock1-pixabay-1260x630.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Announces IAM Cross‑Organization Delegation and Access (CODA)

Today AWS announced IAM Cross Organization Delegation and Access (CODA), a new capability in AWS Identity and Access Management (IAM).

## 🔍 Overview
- CODA lets service providers manage time‑bound access to AWS accounts outside their organization without provisioning and tracking IAM roles by hand.
- It is an opt‑in service available at no additional charge with Business Support+, Enterprise Support, Unified Operations, or Partner‑Led Support.
- To use CODA, customers contact AWS Support.

## 🧩 How it works
- In the IAM console, CODA appears under **Managed delegation**.
- A service provider sends a **delegation** that names a capability package, the target accounts, and an end date.
- The customer accepts a single delegation request.
- CODA provisions the roles described by the accepted capabilities in each customer account and records the operator identity for each session in the customer’s CloudTrail logs.
- Access ends automatically on the delegation’s end date.
- Each accepted capability becomes a **grant** in the customer account; a grant is the authorization for that capability.
- An **access group** defines which engineers can start sessions from which grants.
- When a delegation is sent, the provider names an access group; upon acceptance, CODA adds the delegation’s grants to that group.
- Grants can belong to multiple access groups, enabling grouping by customer and by team simultaneously.
- The access group’s resource policy tests the engineer’s principal tags with the `aws:PrincipalTag` condition keys.
- Engineers signing in through AWS IAM Identity Center have their selected attributes arrive as principal tags.

## ⚙️ Key details
- CODA works for accounts whether or not they belong to an AWS Organizations organization.
- Integration with AWS Security Token Service (STS) issues a grant context and returns temporary credentials.
- A **capability** is an IAM permission template that describes one IAM role and carries an inline policy, up to 20 AWS managed policies, or both.
- Capabilities are grouped into a **package** that describes one kind of work.
- A service provider AWS account must have AWS Partner enrollment.

## 🚀 Availability
- CODA is an opt‑in service today.
- No additional charge when used with Business Support+, Enterprise Support, Unified Operations, or Partner‑Led Support.
- Contact AWS Support to enable CODA.

| Support Plan            | Additional Charge |
|-------------------------|-------------------|
| Business Support+       | No                |
| Enterprise Support      | No                |
| Unified Operations       | No                |
| Partner‑Led Support      | No                |

## 💡 Why it matters
- Provides time‑bound cross‑account access without manual role provisioning.
- Automates role deployment, grant lifecycle, and audit logging via CloudTrail.
- Enables fine‑grained, tag‑based access control across customers and internal teams.
- Reduces operational overhead for service providers managing multiple customer accounts.

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/16/fig1-2.png)

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/16/fig2-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/16/fig3-1.png)

#AWS #IAM #Security #Cloud

---

*Source: [Manage time-bound access to customer accounts with AWS IAM Cross Organization Delegation and Access | Amazon Web Services](https://aws.amazon.com/blogs/security/manage-time-bound-access-to-customer-accounts-with-aws-iam-cross-organization-delegation-and-access/)*
