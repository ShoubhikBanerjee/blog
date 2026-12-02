---
title: "Official n8n Node Released for Qdrant Vector Similarity Search Engine"
slug: "official-n8n-node-released-for-qdrant-vector-similarity-search-engine"
description: "An official n8n node has been released to interface with Qdrant. Qdrant is a vector similarity search engine that provides a production-ready service with a convenient API to store, search, and..."
date: 2026-12-02T22:12:35+05:30
tags: [n8n, Qdrant, VectorSearch, Database, Automation]
categories: ["AI", "Workflow Automation", "AI Infrastructure", "Databases"]
image: "https://avatars.githubusercontent.com/u/73504361?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Official n8n Node Released for Qdrant Vector Similarity Search Engine

An official n8n node has been released to interface with Qdrant. Qdrant is a vector similarity search engine that provides a production-ready service with a convenient API to store, search, and manage vectors.

## ⚙️ Key details
To configure the connection to Qdrant, the node requires:
* The REST URL of your Qdrant instance
* Your Qdrant API key if authentication is enabled

## 🧩 How it works
The n8n node supports a comprehensive set of operations to manage your Qdrant data and perform similarity searches:

### Collection Management
* List all collections in the Qdrant instance
* Create a new collection with specified vector parameters
* Update parameters of an existing collection
* Get information about a specific collection
* Check if a collection exists
* Delete a collection

### Point and Vector Operations
* Insert or update points in a collection
* Get a single point by ID or get multiple points by their IDs
* Remove points from a collection
* Count points in a collection with optional filtering
* Scroll through all points in a collection
* Perform multiple point operations in a single request
* Update vectors for existing points
* Remove vectors from points

### Search and Analytics
* Search for similar vectors
* Perform multiple vector searches in batch
* Group search results by payload field
* Calculate distance matrix between pairs of points
* Calculate distance matrix using offsets

### Payload and Index Management
* Set payload for points
* Replace entire payload for points
* Remove payload from points
* Clear all payload fields
* Get payload field statistics
* Create an index for payload fields

#n8n #Qdrant #VectorSearch #Database #Automation

---

*Source: [qdrant/n8n-nodes-qdrant](https://github.com/qdrant/n8n-nodes-qdrant)*
