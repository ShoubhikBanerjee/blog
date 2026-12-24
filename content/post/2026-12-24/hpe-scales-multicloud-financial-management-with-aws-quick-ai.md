---
title: "HPE Scales Multicloud Financial Management With AWS Quick AI"
slug: "hpe-scales-multicloud-financial-management-with-aws-quick-ai"
description: "HPE has evolved its financial operations approach by building an AI-powered semantic layer on Amazon Quick Sights (referred to as AWS Quick in evidence) to make multicloud financial management..."
date: 2026-12-24T06:07:46+05:30
tags: [AWS, FinOps, Multicloud, AmazonRedshift, AmazonQuickSights]
categories: ["AI", "Cloud Computing", "Data Analytics", "AI Agents", "FinOps"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-21543-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# HPE Scales Multicloud Financial Management With AWS Quick AI

HPE has evolved its financial operations approach by building an AI-powered semantic layer on Amazon Quick Sights (referred to as AWS Quick in evidence) to make multicloud financial management self-service. This update allows anyone at HPE to ask natural language questions across AWS and other cloud service providers (CSPs) and receive fast, trustworthy answers in the same conversation, replacing the previous process of filing tickets and waiting for the FinOps team.

## 🧩 How it works

The solution centralizes cost and usage data from multiple CSPs, scaling from a single payer account with AWS-only data to 1.5K+ accounts across multiple CSPs. Each CSP delivers its Cost and Usage Report (CUR) to its own storage, such as Amazon S3 for AWS and dedicated storage for other providers. Individual ETL pipelines curate and normalize this data, loading it into an Amazon Redshift cluster. For providers that cannot ingest directly into Redshift, Amazon S3 serves as intermediary storage. The curated data is stored in dedicated CUR tables per provider within Redshift.

To address scalability challenges where ETL updates previously caused dashboard downtime and separate tables prevented unified multicloud analysis, HPE implemented Amazon Redshift materialized views (MVs). These views serve as the primary analytics layer and continue serving the previous version of data during ETL pipeline refreshes, minimizing downtime. The MVs are categorized into two types:

| View Category | Function |
| :--- | :--- |
| Cost Views | Aggregate cost data across data sources and normalize it into a common schema |
| Purchase Option Views | Consolidate Savings Plans, Reserved Instances, and other committed use discounts from all CSPs |

Each materialized view is scoped to a specific business unit to provide performance isolation and access control. On top of these views, 10+ Quick Topics provide the semantic layer that enables natural language interaction across the entire dataset.

## ⚙️ Key details

- The platform manages 700+ Quick datasets split across two access modes: approximately 60% on SPICE (Super-fast, Parallel, In-memory Calculation Engine) for fast in-memory performance and approximately 40% on direct query for real-time access to the latest data.
- These datasets are powered by 80+ registered data sources, including Amazon Redshift connections, Amazon Athena connections, and billing exports from other CSPs.
- The platform covers AWS extensively, with 40+ dedicated views.
- HPE maintains multiple Redshift-backed materialized views as the primary analytics layer.
- HPE maintains multiple Athena-backed views that provide direct access to raw AWS Cost and Usage Report (CUR) data through AWS Data Exports.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-21543-2.jpg)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-21543-4.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-21543-5.png)

#AWS #FinOps #Multicloud #AmazonRedshift #AmazonQuickSights

---

*Source: [How Hewlett Packard Enterprise (HPE) built multicloud financial management with AWS Quick | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/)*
