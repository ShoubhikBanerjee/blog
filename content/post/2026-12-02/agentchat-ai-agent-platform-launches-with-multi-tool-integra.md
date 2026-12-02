---
title: "AgentChat AI Agent Platform Launches with Multi-Tool Integration"
slug: "agentchat-ai-agent-platform-launches-with-multi-tool-integration"
description: "AgentChat is a new AI development: a LLM-based intelligent agent communication platform with built-in default agents and user-customizable agents. The platform enables agents to understand and assist..."
date: 2026-12-02T18:13:21+05:30
tags: [AIagents, LLM, FastAPI, LangChain, MCP, RAG]
categories: ["AI", "AI Agents", "Software Development", "Machine Learning", "Data Management"]
image: "https://avatars.githubusercontent.com/u/105286202?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# AgentChat AI Agent Platform Launches with Multi-Tool Integration

AgentChat is a new AI development: a LLM-based intelligent agent communication platform with built-in default agents and user-customizable agents. The platform enables agents to understand and assist with complex tasks through multi-turn dialogue and task collaboration. It integrates LangChain, Function Call, MCP protocol, RAG, Memory, HITL, Skill, Milvus, and ElasticSearch to achieve efficient knowledge retrieval and tool invocation, using FastAPI for high-performance backend services. The agentchat is a front-end and back-end separated intelligent agent application platform. Users can connect model services, bind tools, Skill, MCP and knowledge bases to agents, and use these capabilities in conversations. They can also use Mars to initiate search, research and report tasks, and view execution processes and results. For first-time use, SQLite, memory cache, local files and Chroma can be used without additional deployment of MySQL, Redis, MinIO or Milvus. When external databases, caches or object storage are needed, the corresponding configurations can be switched. The platform supports flexible sessions: switching agents within the same session; generating 2–10 character topic titles based on the first question asynchronously. Agents can select models, configure prompts, and combine tools, MCP, Skill and knowledge bases. Mars tasks can be initiated from the exploration page to view tool execution processes and Markdown reports. The platform supports built-in tools, OpenAPI imports, and connections to SSE/Streamable HTTP MCP services, with support for conversational MCP creation and manual confirmation. Skill includes six category templates: research reports, data analysis, product documentation, code review, email writing, and knowledge organization. Knowledge bases allow document upload, vectorization, binding to agents, retrieval reordering, and optional full-text search. User resources are isolated: upon registration, users obtain independent default agents, tools, Skill and MCP copies, without affecting others' edits. The platform tracks model calls and session Token usage, providing data dashboards, request tracking, and tool runtime logs. It uses AG-UI adaptation layer to unify messages, tool execution and runtime status events. Model services and external tools have separate configuration requirements. Basic chat can start by configuring a conversational model; knowledge bases require available vector models; some tools need separate API Keys. This version includes interface and brand updates, session redesign, user resource isolation, AG-UI, Token statistics, unified logs, and GitHub CI. Changes can be viewed in the update log. Users can input a goal on the exploration page to view task execution processes and complete reports, such as comparing the influence of China's four ancient capitals or creating travel guides for these cities. Model management displays six manufacturer models with names, manufacturer icons and interface configurations; show_model and actual request model identifiers are managed separately. Health checks should return {"status":"OK"}; API documentation is available at Swagger UI. This indicates the service has started, but model availability still requires message verification.

#AIagents #LLM #FastAPI #LangChain #MCP #RAG

---

*Source: [Shy2593666979/AgentChat](https://github.com/Shy2593666979/AgentChat)*
