---
title: "AWS Launches Security Incident Response Console and Containment Runbooks"
slug: "aws-launches-security-incident-response-console-and-containment-runbooks"
description: "Amazon Web Services (AWS) has updated its security incident response guidance, introducing a dedicated Security Incident Response console and specific containment runbooks to help users manage..."
date: 2026-12-17T12:07:32+05:30
tags: [AWS, Security, IncidentResponse, CloudSecurity]
categories: ["AI", "Security", "Cloud Computing", "DevOps", "Incident Management"]
image: "https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/17/tshirtempire-ai-generated-9619160.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Launches Security Incident Response Console and Containment Runbooks

Amazon Web Services (AWS) has updated its security incident response guidance, introducing a dedicated Security Incident Response console and specific containment runbooks to help users manage security events. The new process emphasizes preserving evidence and working with AWS responders through a formal support case rather than email or chat.

## 🧩 How it works
When a user suspects their AWS account has been involved in a security event, they are advised to open an AWS Support Case and preserve evidence until deciding which resources to change or remove. In the Security Incident Response console, users can create and resolve cases with AWS, where AWS responders work alongside the user. 

- **Case Classification**: Choose "Active Security Incident" if seeing activity that was not created by the user, such as unexpected API calls in AWS CloudTrail. Otherwise, choose "Investigations and Inquiries".
- **Response Time**: AWS aims to acknowledge the case within 15 minutes.
- **Information Requirements**: Users must provide all details up front, including every affected account ID (production, non-production, and management), start time, observed activities, IP addresses, access key IDs, roles/resources involved, actions taken, and business impact.
- **Communication Channel**: AWS responders work from the support case, not from email or chat.
- **Closure Policy**: If AWS Security Incident Response requests critical information and receives no reply within 5 business days, it closes the case.

## ⚙️ Key details
The evidence highlights specific operational guidelines for managing compromised resources:

- **Containment Strategy**: Deactivate rather than delete, deny rather than remove, and isolate rather than terminate until the full scope is known. This approach prevents breaking production workloads that may depend on the resources.
- **IAM Key Exposure**: AWS can attach a quarantine policy when it detects that an IAM access key has been exposed publicly, such as in a public code repository. This policy limits some actions but does not stop the exposed key from working. AWS attaches this policy instead of deactivating the key because deactivation can break production workloads.
- **Automated Runbooks**: AWS provides containment runbooks (`AWSSupport-ContainIAMPrincipal`, `AWSSupport-ContainEC2Instance`, `AWSSupport-ContainS3Resource`) that execute these containment steps and back up original settings for potential restoration. `DryRun` is on by default; users must set it to false to make the change.
- **Evidence Collection**: Before changing or removing any resource, users should capture Amazon EBS snapshots of affected instances, copies of CloudTrail, VPC Flow Logs, application logs, attached IAM policies, and a record of each resource’s configuration.

## 🚀 Availability
- **Included Plans**: Security Incident Response is included in supported commercial Regions for Enterprise Support or Unified Operations. The account team can help turn it on after the case is open.
- **Self-Service**: On any other AWS Support plan, users can turn it on themselves.
- **Pricing**: Pricing is based on the findings ingested, with the first 10,000 per month being free.
- **Multiple Accounts**: If the feature is not turned on and more than one account is affected, a case must be opened from each account.
- **Basic Support**: Choose "Account and billing" as the case type.
- **Sign-in Issues**: Use the AWS account support contact form (which does not require sign-in) and choose "I’m having issues signing into or accessing my account" as the case type.
- **GovCloud (US)**: AWS handles security incidents in AWS GovCloud (US) through its standard incident response process via the GovCloud Support Center, requiring sign-in with GovCloud credentials.

#AWS #Security #IncidentResponse #CloudSecurity

---

*Source: [What to do when you suspect a security event in your AWS account | Amazon Web Services](https://aws.amazon.com/blogs/security/what-to-do-when-you-suspect-a-security-event-in-your-aws-account/)*
