---
title: "Haystackfs: Discord Bot for Attachment Search"
slug: "haystackfs-discord-bot-for-attachment-search"
description: "Haystackfs is a Discord bot that helps users quickly locate and manage attachment files within their Discord servers."
date: 2026-11-30T12:08:52+05:30
tags: [Discord, FileSearch, Bot]
categories: ["AI", "Discord Bots", "File Management", "Search Tools"]
image: "https://avatars.githubusercontent.com/u/13244508?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Haystackfs: Discord Bot for Attachment Search

Haystackfs is a Discord bot that helps users quickly locate and manage attachment files within their Discord servers.

## 🔍 Overview
- Just a file manager for Discord.
- Secure and fast search for files (images, videos, etc).
- Finds attachments by filename, extension, or the text of the message that contains them.
- Searches readable Discord history, including files sent before bot was installed.

## 🧩 How it works
- Use slash commands: /search, /export, /delete, /help.
- /search finds attachments and shows a preview when available. The bot edits its search message when it finds the first 25 matches or finishes scanning.
- Use "Next Page" to continue looking for more matches.
- /export creates a Python download script for one page of matching attachments.
- /delete deletes messages containing matching attachments from one search page in channels where you have Manage Messages.
- /help lists commands and their options.
- Filters: filename, filetype, custom_filetype, author, channel, content, after, before.
- Use exact:True for whole filenames or literal phrases in message text, ignoring case. For example, filename:report.pdf exact:True finds exactly that filename, and custom_filetype:.STO finds attachments with that extension.
- Results can be sent to your DMs with dm:True.

## ⚙️ Key Details
- Public bot can be added to a server via the OAuth link: https://discord.com/api/oauth2/authorize?client_id=837345172105723985&permissions=2147593280&scope=bot%20applications.commands.
- Self-hosting guide: docs/SELF_HOSTING_GUIDE.md (run from source or with Docker).
- Report an issue: https://github.com/dhrumilp15/haystackfs/issues.
- Join the community: https://discord.gg/rp8aZSjevn.

## 🚀 Availability
- Public bot available for any server.
- Self-hosting options available via Docker or source.

#Discord #FileSearch #Bot

---

*Source: [dhrumilp15/haystackfs](https://github.com/dhrumilp15/haystackfs)*
