---
title: "Amazon SageMaker AI integrates with AWS Glue Data Catalog and AWS Context"
slug: "amazon-sagemaker-ai-integrates-with-aws-glue-data-catalog-and-aws-context"
description: "Amazon SageMaker AI now integrates with AWS Glue Data Catalog and AWS Context to unify data and AI assets into a single governed experience."
date: 2026-12-11T06:13:09+05:30
tags: [AmazonSageMaker, AWSGlue, MachineLearning, DataManagement, GenerativeAI]
categories: ["AI", "Machine Learning", "Cloud Computing", "Data Engineering", "Artificial Intelligence"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/01/ML-22117-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon SageMaker AI integrates with AWS Glue Data Catalog and AWS Context

Amazon SageMaker AI now integrates with AWS Glue Data Catalog and AWS Context to unify data and AI assets into a single governed experience.

## 🔍 Overview

Many AWS customers use the AWS Glue Data Catalog as the central metadata store for their data lake and analytics workloads. Rather than introduce a separate metadata system only for machine learning, the new integration builds on that foundation, allowing data and AI assets to share one catalog. This system helps eliminate manual data prep and technical debt.

## 🧩 How it works

- Once opted in, SageMaker AI automatically catalogs models, feature groups, evaluators, and datasets in the AWS Glue Data Catalog.
- OpenLineage-compatible lineage links each asset back to its source data, showing where it came from through training and deployment.
- AWS Context adds a governed knowledge graph above the catalog to show how data and AI assets relate to each other.
- Platform teams govern data and AI assets using existing AWS Identity and Access Management (IAM) role-based controls.

| Capability | Function |
| --- | --- |
| AWS Glue Data Catalog | Central metadata store where models, feature groups, evaluators, and datasets are automatically registered alongside source tables |
| AWS Context | Governed knowledge graph enabling search by business meaning and tracking models back to source data |
| Third-Party Catalogs | External connections to tools like Databricks Unity Catalog and Snowflake Horizon Catalog |

## ⚙️ Key details

- In Amazon SageMaker AI Studio, data scientists and ML engineers can discover AI assets alongside cataloged tables, verify how each asset was built, and reuse them for ML and generative AI tasks.
- Data scientists can search the catalog for relevant existing customer tables, feature groups, and models before creating new features or starting training runs.
- Business glossary terms and custom metadata provide business context, purpose, and ownership.
- Teams can inspect and download available lineage to decide what to reuse and focus new engineering on missing components.
- Third-party catalogs such as Databricks Unity Catalog and Snowflake Horizon Catalog can be connected so their existing assets appear in SageMaker AI Studio alongside AWS assets.

## 💡 Why it matters

- Resolves the challenge where data scientists spend days finding trusted data, and teams repeatedly rebuild features, datasets, and evaluations created elsewhere.
- Reduces compute waste by 70% and saves over 700 hours of developer time for every 10 models deployed.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/01/ML-22117-1-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/01/ML-22117-3-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/09/22117-3.png)

#AmazonSageMaker #AWSGlue #MachineLearning #DataManagement #GenerativeAI

---

*Source: [Amazon SageMaker AI now announces integration with AWS Glue Data Catalog and AWS Context | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-ai-now-announces-integration-with-aws-glue-data-catalog-and-aws-context/)*
