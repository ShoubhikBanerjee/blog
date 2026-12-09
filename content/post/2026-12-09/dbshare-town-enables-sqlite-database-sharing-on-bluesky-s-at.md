---
title: "dbshare.town enables SQLite database sharing on Bluesky's AT Protocol"
slug: "dbshare-town-enables-sqlite-database-sharing-on-bluesky-s-at-protocol"
description: "A new platform called dbshare.town, developed by Alex Garcia, allows users to share SQLite databases on top of Bluesky’s AT Protocol distributed social network. The service stores public database..."
date: 2026-12-09T22:09:01+05:30
tags: [ATProtocol, Bluesky, SQLite, Decentralization, DataSharing]
categories: ["AI", "Databases", "Decentralized Web", "Web Development", "Data Management"]
image: "https://static.simonwillison.net/static/2026/dbshare-squirrels.webp"
author: "Shoubhik Banerjee"
draft: false
---

# dbshare.town enables SQLite database sharing on Bluesky's AT Protocol

A new platform called dbshare.town, developed by Alex Garcia, allows users to share SQLite databases on top of Bluesky’s AT Protocol distributed social network. The service stores public database files directly on the user's Personal Data Server (PDS) and supports private databases using the Spaces mechanism, which entered public beta on December 1st.

## 🧩 How it works
The platform functions by having users sign in with their AT Protocol handle, which redirects them to their host (such as Bluesky) and presents an authorization dialog. The app requests specific scopes, including Spaces access to `town.dbshare.vault`. 

- `repo:town.dbshare.database`, `repo:town.dbshare.like`, and `repo:town.dbshare.profile` define collections in the user’s repository that the application can write to. This is where public shared databases are stored on the user's own PDS, not on the dbshare.town service.
- `blob:application/x-sqlite3` and `blob:image/*` define the types of files that can be uploaded by the app.
- A `space` acts as a namespace within the PDS that is private by default, though specific AT Protocol users or groups can be granted access.

Uploaded data is sent directly to the PDS via the `com.atproto.repo.uploadBlob` method. The URL for retrieving a SQLite database file from a PDS is stable, using `?did=` for identity and `&cid=` for a content hash.

## ⚙️ Key details
- Bluesky’s PDS serves open CORS headers, allowing client-side web apps like Datasette Lite to directly access files hosted there without the application needing to proxy the file upload.
- Hosting files in a PDS outsources the complexity and liability of content moderation and DMCA takedown notices to the user’s own provider of choice.
- Apps like dbshare.town act as tools and aggregators but are not responsible for hosting the content themselves.

## 💡 Why it matters
Being able to sign in with Bluesky or AT Protocol to any web application and have that application push file uploads directly to your PDS is a useful capability for decentralized data storage. An example of this in practice is the sharing of a copy of the NYC squirrel census compiled into a SQLite database.

![figure](https://static.simonwillison.net/static/2026/atproto-dbshare.webp)

#ATProtocol #Bluesky #SQLite #Decentralization #DataSharing

---

*Source: [dbshare.town publishes SQLite databases via AT Protocol and Bluesky](https://simonwillison.net/2026/Dec/9/dbshare-town/)*
