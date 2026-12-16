---
title: "Churchill Downs Scales Paddock PRO AI Assistant for High-Traffic Derby Launch"
slug: "churchill-downs-scales-paddock-pro-ai-assistant-for-high-traffic-derby-launch"
description: "Churchill Downs, working alongside scientists and architects from the AWS Generative AI Innovation Center, has prepared Paddock PRO, its agentic AI assistant built on Amazon Bedrock, to handle..."
date: 2026-12-16T18:08:19+05:30
tags: [AWS, AmazonBedrock, AIAgents, GenerativeAI]
categories: ["AI", "Machine Learning", "AI Agents", "Cloud Architecture"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/11/ML-22525-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Churchill Downs Scales Paddock PRO AI Assistant for High-Traffic Derby Launch

Churchill Downs, working alongside scientists and architects from the AWS Generative AI Innovation Center, has prepared Paddock PRO, its agentic AI assistant built on Amazon Bedrock, to handle high-volume traffic for the Kentucky Derby.

## 🔍 Overview
On TwinSpires.com, Paddock PRO answers questions about horses, jockeys, and track conditions. It also helps players—including many who are placing their first wager of the year—think through wagers before deciding what, if anything, to bet. 

Most AI assistants grow into their traffic, but Paddock PRO faced its biggest day at launch, with more than a million people expected during peak wagering windows. At the start of the work, the agent handled 10–15 prompts per minute with a median time to first token of about 30 seconds. To prepare for the race, the team anticipated about 300,000 unique players wagering in the two hours before the Derby, which represented about 200 times the starting throughput. 

## 🧩 How it works
The architecture of Paddock PRO utilizes several AWS services to manage security, routing, and tool-calling execution:

| Component | Action or Role |
| :--- | :--- |
| **TwinSpires AI (TSAI) API** | Runs on Amazon Elastic Container Service (Amazon ECS) to manage security, validation, prompt routing, and streaming. |
| **Amazon Bedrock** | Provides orchestration, enabling the agent to plan multi-step tasks and call tools. It gives access to hundreds of foundation models from leading AI companies, such as Anthropic. |
| **AWS Lambda Functions** | Manages serverless code to run about 10 tool groups and 20 APIs, calling TwinSpires wagering and racing APIs, a weather service, and a bloodstock database. |
| **Amazon Athena** | Runs serverless SQL queries over data stored in Amazon Simple Storage Service (Amazon S3). |
| **Amazon Bedrock Knowledge Bases** | Answers reference questions from TwinSpires website content using a fully managed retrieval-augmented generation (RAG) capability. |

During analysis, developers discovered that the agent used the knowledge base for fewer than 5% of prompts. Since 95% of answers came from tool groups calling live APIs, Paddock PRO’s performance was mostly a tool-calling problem, and cost per interaction varied with the number of tools the agent called.

## ⚙️ Key details
With the Derby just a month out, the Churchill Downs team kept the original agent architecture on Amazon Bedrock and made targeted changes to ensure reliability under pressure:
* **Load Testing**: The team tested the system against the production account's Amazon Bedrock service quotas to identify failure points, finding that input tokens per minute became the first binding limit.
* **Cross-Region Inference**: Churchill Downs implemented cross-Region inference, which automatically routes requests to an AWS Region within a defined geography (such as the US) to run inference and build agents at scale.
* **Future Versioning**: Collaborating with AWS architects, the team also helped design its next version on Amazon Bedrock AgentCore.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/15/ml-22525-fig1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/15/ml-22525-fig2.png)

#AWS #AmazonBedrock #AIAgents #GenerativeAI

---

*Source: [How Churchill Downs prepared Paddock PRO for Derby scale on Amazon Bedrock | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/how-churchill-downs-prepared-paddock-pro-for-derby-scale-on-amazon-bedrock/)*
