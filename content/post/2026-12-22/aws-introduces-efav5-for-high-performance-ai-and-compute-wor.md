---
title: "AWS Introduces EFAv5 for High Performance AI and Compute Workloads"
slug: "aws-introduces-efav5-for-high-performance-ai-and-compute-workloads"
description: "AWS has introduced the fifth generation of the AWS Elastic Fabric Adapter (EFAv5), built on the AWS Nitro System. This new generation is designed to meet the demands of today's AI workloads by..."
date: 2026-12-22T12:07:54+05:30
tags: [AWS, CloudComputing, Networking, AIInfrastructure]
categories: ["AI", "Cloud Computing", "Computer Networking", "Machine Learning"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/17/ML-20859-featured-image-1-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Introduces EFAv5 for High Performance AI and Compute Workloads

AWS has introduced the fifth generation of the AWS Elastic Fabric Adapter (EFAv5), built on the AWS Nitro System. This new generation is designed to meet the demands of today's AI workloads by delivering high-performance networking in the cloud without sacrificing elasticity or security.

## 🔍 Overview

The Elastic Fabric Adapter began in 2016, engineered to bring high-performance networking to the cloud. From the start, EFA has run on programmable AWS Nitro hardware, allowing for continuous improvements through software and firmware that are then built into silicon with each new Nitro generation. 

EFA was previewed at re:Invent 2018 and launched in 2019 on Amazon EC2 C5n and P3dn instances for high-performance computing (HPC) workloads. Since then, the workloads running on EFA have expanded from weather simulations to frontier model training and, increasingly, large-scale distributed inference and storage.

## ⚙️ Key details

Compared to the previous generation (EFAv4), EFAv5 provides significant performance enhancements:

* Up to a 10x message rate improvement
* A 4x throughput improvement
* A step change in latency

## 🧩 Core design principles

EFAv5 delivers these performance improvements while maintaining the five core design requirements of the EFA platform:

* **Security and multi-tenancy** – Traditional cloud security controls protect customer data, and workloads on shared infrastructure stay isolated from one another, even under network contention.
* **Elasticity** – Customers can scale up and down when and where they choose. This includes the ability to deploy firmware updates, bug fixes, security patches, and performance optimizations while workloads keep running, without requiring maintenance windows.
* **Flexibility and interoperability** – Applications and communication libraries can run across different instance types, hardware/software generations, and network technologies without requiring changes to their networking stack.
* **Reliability and resiliency** – Applications are built to keep running through link failures, switch failures, and unpredictable congestion without manual operator intervention.
* **Performance at scale, without compromise** – High message rates, low latency, and bandwidth hold up as jobs grow without sacrificing the first four requirements.

## 🚀 Availability

EFAv5 is available on the following Amazon Elastic Compute Cloud (Amazon EC2) instances:

* **P7n UltraServers (p7n-verarubin)**, accelerated by NVIDIA Vera Rubin NVL72
* **Trn3SR**
* **Trn4**
* **C9gn**

#AWS #CloudComputing #Networking #AIInfrastructure

---

*Source: [Introducing EFAv5: Nearly a decade of engineering on AWS Nitro | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/introducing-efav5-nearly-a-decade-of-engineering-in-the-making/)*
