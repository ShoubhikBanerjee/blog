---
title: "AWS and CentralSquare Run Workshops on AI-Driven Development Lifecycle"
slug: "aws-and-centralsquare-run-workshops-on-ai-driven-development-lifecycle"
description: "Between March and June 2026, Amazon Web Services (AWS) and CentralSquare ran five in-person, hands-on workshops where CentralSquare’s engineering teams applied the AI-Driven Development Lifecycle..."
date: 2026-12-09T12:07:43+05:30
tags: [AWS, AmazonBedrock, AIDLC, DevOps, AgenticAI]
categories: ["AI", "Artificial Intelligence", "Cloud Computing", "Software Engineering"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/07/ML-22253-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS and CentralSquare Run Workshops on AI-Driven Development Lifecycle

Between March and June 2026, Amazon Web Services (AWS) and CentralSquare ran five in-person, hands-on workshops where CentralSquare’s engineering teams applied the AI-Driven Development Lifecycle (AI-DLC) to real work, including support requests, test-coverage gaps, framework upgrades, data migrations, and net-new features. The AWS workshops provided fundamentals and a vision for AI-DLC, which CentralSquare translated into its own infrastructure: an AI harness, agent orchestration, and a shared skills library that its teams build on daily. Since the first workshop in March 2026, CentralSquare’s engineering teams have applied these practices to their own code.

## 🧩 How it works
CentralSquare engineers worked in Kiro and Claude Code, AI coding tools that read a codebase and propose changes when a developer asks. Claude Code ran Anthropic Claude models on Amazon Bedrock. As CentralSquare uses AWS as its preferred cloud provider, it chose Amazon Bedrock so that model access runs through the AWS accounts and governance the company already operates. Amazon Bedrock also offers foundation models (FMs) from Amazon and other leading AI companies through a single AWS service, allowing teams to evaluate and adopt additional models under the same account and credentials.

The teams connected Kiro and Claude Code to their DevOps system through the Model Context Protocol (MCP), an open standard that gives AI applications access to external tools and data. This system holds the teams’ tickets and their continuous integration and continuous delivery (CI/CD) pipelines. With that connection in place, the tools act as AI agents, carrying out multistep tasks instead of answering one request at a time. An agent can read a ticket, its attachments, and its history, then write its analysis back where the team already works. With an MCP connection to the monitoring system, one engineer located an issue in about a minute, a task that previously took hours of log analysis.

Teams also captured how they handle recurring jobs as skills, reusable written instructions for the tool, much like the checklist a new team member follows. One skill reads a work item, traces the request into the codebase, and writes a root cause analysis onto the ticket. A second skill implements the fix and presents it for developer approval. One product owner built a pre-screening step that analyzes incoming defects and drafts test cases before a developer picks up the ticket. On those pre-screened defects, developer ramp-up dropped from hours to minutes. Claude Code’s /init command generates a CLAUDE.md file that records how to build the project, how the code is organized, and which conventions to follow.

## 📊 Performance Improvements

| Task | Before AI-DLC | With AI-DLC |
| :--- | :--- | :--- |
| Author tests for a payment application | ~3 weeks | ~1 day |
| Remove an unsupported third-party UI component | ~1.5 weeks | ~1 day |
| Summarize six long customer-support cases | ~90 minutes | ~5 minutes |
| Locate an issue in monitoring data | Hours of log analysis | ~1 minute |
| Developer ramp-up on a pre-screened defect | Hours | Minutes |
| Vue 2 to Vue 3 framework upgrade | Stalled for 2 months | Unblocked in a 2-day workshop |

## ⚙️ Key details
As CentralSquare adopts agentic AI, the teams can also build on capabilities such as Amazon Bedrock AgentCore, for deploying and operating agents securely at scale.

#AWS #AmazonBedrock #AIDLC #DevOps #AgenticAI

---

*Source: [How CentralSquare builds and tests software with AI-driven development | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/how-centralsquare-builds-and-tests-software-with-ai-driven-development/)*
