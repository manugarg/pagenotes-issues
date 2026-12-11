---
title: 'How do I format notes with Markdown?'
date: 2026-12-11T00:00:00-00:00
draft: false
weight: 2
---

Page Notes can render your notes as formatted Markdown — headings, bold and italic text, bullet and numbered lists, task lists, links, tables, images, blockquotes, and inline or fenced code blocks.

Markdown rendering is off by default so existing plain-text notes don't change unexpectedly. To turn it on, open Page Notes Settings and enable **"Enable markdown support"**.

Once enabled, Markdown renders across the popup, side panel, auto-shown in-page preview, and the All Notes page:

- **Editing**: Notes are always stored as plain Markdown text. Click a note (or the Edit button) to edit the raw Markdown; when you save, it renders again.
- **Line breaks**: Single line breaks are preserved, so you don't need double spaces or blank lines just to start a new line.
- **Turning it off**: Disabling the setting displays your notes as plain text again without changing or losing any content.

A few things worth knowing:

- **Encrypted notes**: Encrypted notes stay encrypted in storage and in the in-page preview. Once you decrypt one in the popup or side panel, it renders as Markdown.
- **Safety**: Raw HTML inside notes is escaped rather than executed. Links only allow `http:`, `https:`, and `mailto:` (opening in a new tab), and images only load over `http:` or `https:` without sending a referrer.
- **Web app**: Markdown rendering is currently supported in the browser extension. Notes still sync normally to `pagenotes.app` and appear there as plain text.
