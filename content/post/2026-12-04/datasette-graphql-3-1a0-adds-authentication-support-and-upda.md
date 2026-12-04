---
title: "Datasette GraphQL 3.1a0 adds authentication support and updated GraphiQL"
slug: "datasette-graphql-3-1a0-adds-authentication-support-and-updated-graphiql"
description: "datasette-graphql 3.1a0 has been released. This Datasette plugin provides an automatic GraphQL API for SQLite databases. The new version introduces improvements to authentication handling and..."
date: 2026-12-04T22:07:22+05:30
tags: [Datasette, GraphQL, SQLite, GraphiQL, Authentication]
categories: ["AI", "Databases", "API Development", "Developer Tools"]
author: "Shoubhik Banerjee"
draft: false
---

# Datasette GraphQL 3.1a0 adds authentication support and updated GraphiQL

datasette-graphql 3.1a0 has been released. This Datasette plugin provides an automatic GraphQL API for SQLite databases. The new version introduces improvements to authentication handling and upgrades the bundled GraphiQL interface.

## 🔍 Overview

The primary function of the plugin is to provide an automatic GraphQL API for SQLite databases. This release focuses on making that API work more reliably in environments that require security measures.

## ⚙️ Key details

- **Authentication**: GraphQL queries now run as the signed-in actor. This allows queries to function on instances and tables that require authentication, regardless of whether the actor signed in with a cookie or an API token.
- **GraphiQL Upgrade**: The bundled GraphiQL version was upgraded from 1.5.1 to 4.1.2.
- **Endpoint Fix**: GraphiQL now sends queries to the correct endpoint when Datasette is running with a base_url, including in Datasette Lite.
- **Compatibility**: The plugin now requires Datasette 1.0a47 or later.

## 💡 Why it matters

Getting GraphiQL working with Datasette Lite allows for linking to live demos of different queries without the need to run a dedicated server. The README now includes links to these live demos in several places. The specific choice to bump to GraphiQL 4.1.2 but no later was made because versions 5 and 6 switch from CodeMirror to Monaco, and Monaco currently does not have a good story for running on a mobile phone.

#Datasette #GraphQL #SQLite #GraphiQL #Authentication

---

*Source: [Release: datasette-graphql 3.1a0](https://simonwillison.net/2026/Dec/3/datasette-graphql/)*
