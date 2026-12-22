---
title: "AWS WAF Adds Opt‑In Console Rule Management"
slug: "aws-waf-adds-optin-console-rule-management"
description: "AWS WAF now offers an opt‑in rule management experience in the AWS Management Console."
date: 2026-12-22T12:07:54+05:30
tags: [AWS, WAF, Console, Security, API]
categories: ["AI", "Cloud Security", "Web Application Firewall", "AWS Services"]
image: "https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/17/aws-waf-image.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# AWS WAF Adds Opt‑In Console Rule Management

AWS WAF now offers an opt‑in rule management experience in the AWS Management Console.

## 🔍 Overview
- AWS WAF now offers an opt‑in rule management experience in the AWS Management Console for AWS WAF.
- It changes only the console.
- The AWS WAF API and your existing rules are unchanged.

## ⚙️ Key Features
- **Full‑page rules table**: See each rule’s priority, name, type, action, and web ACL capacity unit (WCU) cost in one table, listed by default in evaluation order.
- **Full‑page create and edit**: Create and edit all rule types on a full‑width page with a redesigned visual builder.
- **JSON editor for rules**: Edit rules in JSON, including deeply nested statements, with errors highlighted as you type.
- **Reorder and bulk delete**: Move rules and delete several rules at once from the rules table.
- **Read‑only rule detail page**: View a rule’s full configuration without opening the editor, in a layout that matches the editor.
- **Default action**: What AWS WAF does with requests that reach the end of rule evaluation without a terminating action applied to them (Allow or Block).
- **WCU usage**: How many WCUs the protection pack uses, compared to its capacity.
- **Priority**: The numeric value AWS WAF uses to determine evaluation order; lower values run first.
- **Type**: The kind of rule, such as Custom, Rate‑based, IP set, or Geo match.
- **Action**: For individual rules: Block, Allow, Count, CAPTCHA, Challenge, or Monetize.

## 📌 How to Use
- Reorder rules from the Actions menu or by editing a rule’s priority in the table.
- Nothing is saved until you confirm.
- Choose **Actions** → **Rule order** → *Move to top*, *Move up*, *Move down*, or *Move to bottom*.
- Alternatively, click the pencil icon in the Priority column, enter a new priority value that no other rule uses, and click the check mark to apply it.
- To apply the new order, choose **Save changes**.
- To keep the current order, choose **Discard changes**.

## 🚀 Availability
- The new experience is available at no additional cost in commercial AWS Regions and AWS GovCloud (US) Regions.

## ⚠️ Console‑Only
- The new experience changes only the console; the AWS WAF API and your existing rules remain unchanged.

#AWS #WAF #Console #Security #API

---

*Source: [Introducing the new rule management experience in the AWS WAF console | Amazon Web Services](https://aws.amazon.com/blogs/security/introducing-the-new-rule-management-experience-in-the-aws-waf-console/)*
