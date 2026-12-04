---
title: "AWS Quick adds open-source script for usage analytics via S3"
slug: "aws-quick-adds-open-source-script-for-usage-analytics-via-s3"
description: "AWS Quick now provides an open-source setup script that delivers usage logs to an Amazon S3 bucket and creates Quick datasets for analytics. This update allows administrators to track chat activity,..."
date: 2026-12-04T22:07:22+05:30
tags: [AWS, AmazonQuick, Analytics, DataManagement, Security]
categories: ["AI", "Cloud Computing", "Data Analytics", "Security & Identity"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Quick adds open-source script for usage analytics via S3

AWS Quick now provides an open-source setup script that delivers usage logs to an Amazon S3 bucket and creates Quick datasets for analytics. This update allows administrators to track chat activity, agent hours, feedback, and index usage within their own AWS account.

## 🧩 How it works
A guided, open-source script automates the creation of monitoring infrastructure. The process involves:
- **Log Delivery**: AWS Quick publishes usage events as vended logs. The script creates Amazon CloudWatch Logs deliveries that write these events to an S3 bucket owned by the user.
- **Resource Creation**: The script provisions S3 buckets, CloudWatch Logs deliveries, Amazon Athena workgroups, AWS Glue tables, IAM policies, and Quick resources.
- **Dataset Configuration**: It creates four SPICE datasets in Quick covering chat activity, agent hours, feedback, and index usage.
- **Dashboarding**: An optional starter dashboard is created on these datasets.

## ⚙️ Key details
- **Data Granularity**: Logs identify individual users because each `user_arn` includes the Quick username, often an email address.
- **Refresh Schedule**: When enabled, a daily schedule refreshes each dataset in full at 02:00 UTC. Users can trigger "Refresh now" for sooner results.
- **Retention**: A prompt sets log retention for new buckets, defaulting to 365 days. The `--bucket` flag allows reusing an owned bucket, writing files only under `quick-usage-analytics/`.
- **Kiro Integration**: For users with a Kiro profile, the script creates `kiro-usage-*` datasets. Kiro reports one row per user, day, and client, so monthly reporting requires counting distinct users rather than rows.

## 📊 Data metrics
The evidence provides examples of data outputs from the analytics setup:

| Metric | Example Value | Calculation |
| :--- | :--- | :--- |
| Messages | 970 | One chat record per message |
| Active users | 8 | Distinct `user_arn` values |
| Ratings | 227 | Total ratings in the period |
| Not Useful share | 23.3% | 53 Not Useful ratings divided by all ratings |
| Kiro rows | 399 | Loaded into `kiro-usage-user_report` dataset |

## 🚀 Prerequisites
- An AWS account with AWS Quick in the desired Region (e.g., us-east-1).
- A Quick user with the Admin or Admin Pro role, who becomes the dataset owner.
- For Kiro integration: a Kiro profile in the same account, Kiro administrator permissions, and CloudShell in that profile’s Region.

## 💡 Security and Access
- **IAM Controls**: Anyone with IAM access to the S3 bucket can read the records. Users and groups without an IAM policy assignment lose access to the S3, Athena, Amazon Redshift, and Amazon RDS data they use.
- **Sharing**: In Quick, only the dataset owner can use the datasets and dashboard until they are shared. Once shared, every viewer sees individual activity.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-2.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-3.png)

#AWS #AmazonQuick #Analytics #DataManagement #Security

---

*Source: [Monitor AWS Quick and Kiro usage and adoption across your organization | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/monitor-aws-quick-and-kiro-usage-and-adoption-across-your-organization/)*
