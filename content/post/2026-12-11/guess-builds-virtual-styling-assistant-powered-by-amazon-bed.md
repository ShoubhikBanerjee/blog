---
title: "GUESS Builds Virtual Styling Assistant Powered by Amazon Bedrock"
slug: "guess-builds-virtual-styling-assistant-powered-by-amazon-bedrock"
description: "GUESS has built a virtual styling assistant powered by Amazon Bedrock to help shoppers instantly discover complete, shoppable looks from its live catalog. The assistant helps customers find..."
date: 2026-12-11T18:15:43+05:30
tags: [GUESS, AmazonBedrock, AWS, GenerativeAI, RetailTech]
categories: ["AI", "Generative AI", "Retail", "Cloud Computing"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/09/ML-21044-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# GUESS Builds Virtual Styling Assistant Powered by Amazon Bedrock

GUESS has built a virtual styling assistant powered by Amazon Bedrock to help shoppers instantly discover complete, shoppable looks from its live catalog. The assistant helps customers find coordinated products across categories in response to natural language prompts, displaying options with catalog images and pricing.

## 🔍 Overview

The virtual styling assistant is designed to handle requests for coordinated outfits, such as "I need a date night outfit that sparkles." It processes these requests by searching the live GUESS catalog, which features a continuously rotating selection of seasonal stock keeping units (SKUs) spanning apparel, accessories, and sub-brands.

When generating recommendations, the assistant follows specific guidelines:
* **Multiple Options:** The response can contain up to three suggested looks.
* **Coordinated Outfits:** For a date-night request emphasizing "sparkle," the assistant might return two suggested looks. The first look could combine a pink sequined mini dress, gold-tone earrings, and metallic strappy heels, while the second combines a black sequined mini dress, gold-tone earrings, and black strappy heels.
* **Curated Pairings:** The assistant is guided by curation prompts to pair a bold piece with neutral or supportive items, while also directing choices regarding color, pattern, and formality.
* **Visual Information:** The interface displays each suggested item alongside its catalog image and example price on separate product cards.

## 🧩 How it works

The system is hosted on AWS and executes tasks in a fixed workflow sequence using several managed services.

### Architecture and Workflow

The infrastructure separates catalog preparation from the retrieval and curation tasks run during a shopper request:

| AWS Service | Role in the Assistant |
| :--- | :--- |
| **Amazon S3 & Amazon CloudFront** | Serve the React frontend interface to shoppers. |
| **Amazon API Gateway** | Passes incoming request data to the backend. |
| **AWS Lambda** | Runs an orchestration function that invokes other functions and loads conversation context. |
| **Amazon DynamoDB** | Stores and loads conversation context. |
| **Amazon Bedrock** | Provides model inference for intent parsing and outfit curation, plus text and image embeddings for catalog retrieval. |
| **Amazon OpenSearch Serverless** | Searches and retrieves candidate items based on generated query embeddings. |

### Retrieval and Curation Sequence

When a shopper makes a request, the workflow operates through a multi-step sequence:
1. **Intent Parsing:** One model call on Amazon Bedrock translates the shopper's message into a search plan.
2. **Product Retrieval:** The search function retrieves candidate products from Amazon OpenSearch Serverless, adds availability information through an integration, and uses application code to filter the retrieved products.
3. **Outfit Curation:** A second model call on Amazon Bedrock selects and curates outfit combinations from the filtered candidates.

This modular boundary allows GUESS to inspect search plans, reproduce retrieval queries, or evaluate curation without needing to change every stage of the pipeline at once.

## ⚙️ Key details

GUESS is able to configure and evaluate the generative stages independently to optimize performance and cost:
* **Independent Model Configuration:** The model configuration for each generative stage can be changed independently. This lets GUESS evaluate and test each part of the workflow.
* **Optimized Selection:** While a smaller model might suit constrained selection, GUESS is able to test its quality, latency, and cost on representative shopper requests to ensure it meets requirements.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/09/ML-21044-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/09/ML-21044-2.png)

#GUESS #AmazonBedrock #AWS #GenerativeAI #RetailTech

---

*Source: [How GUESS builds shoppable looks with Amazon Bedrock | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/how-guess-builds-shoppable-looks-with-amazon-bedrock/)*
