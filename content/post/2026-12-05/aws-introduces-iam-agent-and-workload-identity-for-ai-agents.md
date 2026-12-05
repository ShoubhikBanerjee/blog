---
title: "AWS Introduces IAM Agent and Workload Identity for AI Agents"
slug: "aws-introduces-iam-agent-and-workload-identity-for-ai-agents"
description: "This week, AWS introduced a capability to provide each workload, including each AI agent, a unique identity in AWS Identity and Access Management (IAM) with IAM agent and workload identity. This..."
date: 2026-12-05T12:07:06+05:30
tags: [AWS, IAM, AIagents, WorkloadIdentity, Security]
categories: ["AI", "AI Agents", "Cloud Security", "Identity and Access Management"]
image: "https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/01/ahmedalmaslamani-ai-generated-8857204_1920-1260x630.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Introduces IAM Agent and Workload Identity for AI Agents

This week, AWS introduced a capability to provide each workload, including each AI agent, a unique identity in AWS Identity and Access Management (IAM) with IAM agent and workload identity. This feature allows organizations to manage these identities centrally and enables AWS Security Token Service (AWS STS) to check facts about each workload before issuing short-lived credentials.

## 🧩 How It Works
The preview supports workloads and agents on Amazon Elastic Kubernetes Service (Amazon EKS), Amazon Bedrock AgentCore Runtime, and Amazon Bedrock AgentCore Gateway. The process begins when a workload or agent starts and sends attestation facts to AWS STS. AWS STS verifies these facts against the workload identity template in the provider. The template builds the workload identifier using a pattern such as `spiffe://corp.example.com/{PathPrefix}/{PathPattern}`.

- **For AWS services:** IAM adds the identity to the workload’s IAM role session.
- **For non-AWS services:** The workload presents short-lived credentials as a JSON Web Token (JWT) or an X.509 certificate.

The preview supports the Secure Production Identity Framework for Everyone (SPIFFE), meaning AWS issues JWTs and X.509 certificates as corresponding SPIFFE Verifiable Identity Documents (SVIDs).

## ⚙️ Key Details
One provider gives your organization a single naming root, such as `spiffe://corp.example.com`. You decide which accounts can create identities under each part of the namespace, for example `spiffe://corp.example.com/payments/`, through templates. IAM places the workload identifier in the IAM role session, in the URI subject alternative name (SAN) of the X.509 certificate, and in the `sub` claim of the JWT. AWS CloudTrail records the workload’s unique identifier alongside the role in the `onBehalfOf.subject` field. AWS STS publishes the provider’s OpenID Connect (OIDC) discovery document, public JWT signing keys, and SPIFFE trust bundle, allowing a service outside AWS to verify a workload’s credentials without AWS credentials of its own.

| Service | Identifier Template Example |
| :--- | :--- |
| Amazon EKS | `spiffe://corp.example.com/{AccountId}/{aws:RequestedRegion}/eks/{ClusterName}/ns/{Namespace}/sa/{ServiceAccount}` |
| Amazon Bedrock AgentCore Runtime | `spiffe://corp.example.com/{AccountId}/{aws:RequestedRegion}/agentcore-runtime/{AgentRuntimeName}` |
| Amazon Bedrock AgentCore Gateway | `spiffe://corp.example.com/{AccountId}/{aws:RequestedRegion}/agentcore-gateway/{GatewayName}` |

For instance, a payments AI agent on Amazon EKS in account 111122223333 receives the workload identifier `spiffe://corp.example.com/111122223333/us-west-2/eks/payments-cluster/ns/payments/sa/payments-agent`. When a workload starts, Amazon EKS supplies facts that the pod can’t change, and AWS STS evaluates them against the template’s attestation policy.

## 💡 Why It Matters
Resource-based policies, resource control policies (RCPs), and other IAM policy types can restrict access by workload identifier. The agent and workload identity provider is the top-level resource for your workload identities, including a trust domain such as `corp.example.com` that begins every identity name. Path prefixes help organize identities by assigning accounts or teams to their own part of the identity namespace.

## 🚀 Availability
The preview supports workloads and agents on Amazon EKS, Amazon Bedrock AgentCore Runtime, and Amazon Bedrock AgentCore Gateway.

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/01/5-workload-identity-components.png)

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/01/1-workload-to-aws-service-Figure-2.png)

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/01/4-agent-to-saas-federation-Figure-3.png)

#AWS #IAM #AIagents #WorkloadIdentity #Security

---

*Source: [AWS IAM now gives each AI agent and workload its own identity (preview) | Amazon Web Services](https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/)*
