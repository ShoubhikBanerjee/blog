---
title: "Modular AI Travel Agents application leverages MCP and multi-framework orchestration"
slug: "modular-ai-travel-agents-application-leverages-mcp-and-multi-framework-orchestration"
description: "A new modular reference application called AI Travel Agents has been deployed on Azure Container Apps. The application demonstrates how to enhance travel agency operations by orchestrating multiple..."
date: 2026-12-06T22:07:20+05:30
tags: [AIAgents, MCP, LangChain, LlamaIndex, MicrosoftAgentFramework]
categories: ["AI", "AI Agents", "Enterprise Software", "DevOps", "Model Context Protocol"]
image: "https://avatars.githubusercontent.com/u/1844662?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Modular AI Travel Agents application leverages MCP and multi-framework orchestration

A new modular reference application called AI Travel Agents has been deployed on Azure Container Apps. The application demonstrates how to enhance travel agency operations by orchestrating multiple AI agents using LangChain.js, LlamaIndex.TS, and Microsoft Agent Framework. It leverages Model Context Protocol (MCP) to provide tools and services to agents for handling customer queries, destination recommendations, and itinerary planning.

## 🔍 Overview
The AI Travel Agents application is a robust enterprise sample designed to be modular and scalable. It assists employees in processing customer inquiries by coordinating various AI agents. The architecture ensures that agents work together seamlessly by integrating multiple MCP servers built with diverse technologies.

## 🧩 How it works
The application utilizes three distinct orchestration options available as standalone services. Each orchestrator coordinates the interaction between the agents and MCP clients. The specific roles of the agents in the travel workflow are:

- **Customer Query Understanding**: Extracts key preferences from customer inquiries.
- **Destination Recommendation**: Suggests destinations based on customer preferences.
- **Itinerary Planning**: Creates a detailed itinerary and travel plan.
- **Echo Ping**: Echoes back any received input, serving as an example of an MCP server.

All agent tools are exposed as MCP servers and are called by MCP clients. These servers are implemented independently using various technologies to enable interoperability.

## ⚙️ Key details
| Component | Technology/Implementation |
| :--- | :--- |
| LangChain.js | TypeScript/Node.js |
| LlamaIndex.TS | TypeScript/Node.js |
| Microsoft Agent Framework | Python |
| MCP Servers | Python, Node.js, Java, .NET |

The system is containerized using Docker, allowing for easy deployment and management via Azure Container Apps. Monitoring is handled through the Aspire Dashboard, which provides insights into agent performance and behavior via OpenTelemetry integration.

## 💡 Why it matters
This application serves as a reference for building scalable systems where heterogeneous technologies (Python, Node.js, Java, .NET) are combined through MCP. It illustrates a practical approach to agent orchestration where different frameworks can manage the same set of tools, offering developers multiple pathways for integrating AI agents into enterprise workflows.

#AIAgents #MCP #LangChain #LlamaIndex #MicrosoftAgentFramework

---

*Source: [Azure-Samples/azure-ai-travel-agents](https://github.com/Azure-Samples/azure-ai-travel-agents)*
