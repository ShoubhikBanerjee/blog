---
title: "Mastra Releases UI-Dojo Showcase to Integrate Major AI UI Frameworks"
slug: "mastra-releases-ui-dojo-showcase-to-integrate-major-ai-ui-frameworks"
description: "Mastra has released a showcase project demonstrating how to integrate Mastra with popular AI UI frameworks. The project, named ui-dojo, provides working examples of Mastra integrated with three major..."
date: 2026-12-14T18:11:30+05:30
tags: [Mastra, AISDK, AssistantUI, CopilotKit, WebDev]
categories: ["AI", "AI Agents", "Web Development", "Generative AI"]
image: "https://avatars.githubusercontent.com/u/149120496?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Mastra Releases UI-Dojo Showcase to Integrate Major AI UI Frameworks

Mastra has released a showcase project demonstrating how to integrate Mastra with popular AI UI frameworks. The project, named ui-dojo, provides working examples of Mastra integrated with three major AI UI frameworks, alongside demonstrations of advanced patterns such as generative UIs, workflows, and agent networks.

## 🔍 Overview

The ui-dojo project includes integrated examples for the following frameworks and advanced patterns:

| Integration / Pattern | File Path | Description |
| :--- | :--- | :--- |
| AI SDK | `src/pages/ai-sdk/index.tsx` | Built with Vercel's AI SDK and `@mastra/ai-sdk` |
| Assistant UI | `src/pages/assistant-ui/index.tsx` | Built with Assistant UI's Thread components and `useExternalStoreRuntime()` to connect Assistant UI to Mastra's memory |
| CopilotKit | `src/pages/copilot-kit/index.tsx` | Built with CopilotKit's Chat component |
| Generative UIs | `src/pages/ai-sdk/generative-user-interfaces.tsx` | Custom UI components for tool responses |
| Workflows | `src/pages/ai-sdk/workflow.tsx` | Multi-step workflows with the activities workflow |
| Agent Networks | `src/pages/ai-sdk/network.tsx` | Multiple agents coordinating through a routing agent |

## ⚙️ Getting Started

To run the project, the following prerequisites are required:
* Node.js 20 or later
* OpenAI API key

You can set up and start the project using the following commands:

```bash
git clone git@github.com:mastra-ai/ui-dojo.git
cd ui-dojo
pnpm install
cp .env.example .env
pnpm run dev
```

The `pnpm run dev` command runs both the Mastra server and Vite dev server concurrently.

## 🛠️ Available Commands

The project supports the following scripts:
* `pnpm run dev` - Start both Mastra and Vite servers
* `pnpm run mastra:dev` - Start only Mastra server
* `pnpm run vite:dev` - Start only Vite dev server
* `pnpm run vite:build` - Build for production
* `pnpm run lint` - Lint code
* `pnpm run format` - Format code with Prettier

## 💡 Troubleshooting

If you encounter issues while running the project, check the following steps:
* Ensure you have created a `.env` file from `.env.example`.
* Verify that your OpenAI API key is valid, properly formatted, and has sufficient credits.
* Restart the dev server after setting your environment variables.
* Check if another Mastra or Vite process is running. If so, kill the process or change the port in `vite.config.ts`.
* Ensure the Mastra server is running by checking `http://localhost:4750`.
* Check the browser console and terminal for errors.

#Mastra #AISDK #AssistantUI #CopilotKit #WebDev

---

*Source: [mastra-ai/ui-dojo](https://github.com/mastra-ai/ui-dojo)*
