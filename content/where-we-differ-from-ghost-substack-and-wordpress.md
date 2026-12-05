---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a17138-2dd7-71f5-b3e4-d6278a50ca5a
kind: article
title: Where we differ from Ghost, Substack and WordPress
description: The one structural difference between Galascribe and Ghost, Substack and WordPress as of 2026-10. Your writing is Markdown files in a GitHub repository you own.
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- comparison
- ownership
- markdown
- hosting
status: published
createdAt: '2026-10-25T04:01:09.000Z'
publishedAt: '2026-11-22T09:51:55.916Z'
summary: 'The one structural difference we chose on purpose: your writing is Markdown files in a GitHub repository you own, so leaving is a git clone. In Ghost, Substack and WordPress the application holds your writing, which by our reading of their documentation means posts are rows in a database. This post sets out the difference, with each claim about the others dated 2026-10 and sourced to their own documentation.'
faq:
- question: 'Where does my writing live on Galascribe compared with Ghost or Substack?'
  answer: 'On Galascribe the writing is a Markdown file in a GitHub repository that belongs to you. In Ghost, Substack and WordPress the application holds it, which by our reading means posts are rows in a database.'
- question: 'Can I take my content with me if I leave Galascribe?'
  answer: 'Your writing is already files in your repository, so leaving is a git clone.'
- question: 'Where does Galascribe build and publish my site?'
  answer: 'Inside your own GitHub account, using GitHub''s build minutes, not on our servers. The default destination is GitHub Pages.'
- question: 'How do Ghost, Substack and WordPress.com handle leaving?'
  answer: 'All three offer a way out. Substack''s help centre describes an export that produces a zip of your publication''s data, including your posts and your subscriber list. WordPress.com''s export is an XML file of posts, pages, comments, categories and tags that links to your media instead of containing it. Ghost lets you self-host with direct SSH and database access.'
updatedAt: '2026-11-25T18:00:00.000Z'
slug: where-we-differ-from-ghost-substack-and-wordpress
redirects: []
listen:
  audio: assets/listen/where-we-differ-from-ghost-substack-and-wordpress.mp3
  durationSeconds: 425
  format: conversation
extensions: {}
---

On 2026-10-11 we wrote down what a writer expects from a publishing service and set Galascribe next to Ghost, Substack, WordPress.com and five other services. The row that matters most here is ownership. Here is that row, for three of those services, in public.

A note on method. Everything below about the other three comes from their own documentation pages, which we read on 2026-10-24. Their products change, so read each claim as "as of 2026-10" and check their pages before you decide anything about ours.

## The one structural difference

In Ghost, Substack and WordPress, the application holds your writing. Ghost's hosting documentation names MySQL 8.0 or 8.4 as its supported database. WordPress's requirements page recommends MariaDB 10.11 or newer, or MySQL 8.0 or newer. Our reading is that your posts are rows in that database, and on Substack and WordPress.com somebody else runs the whole thing for you.

In Galascribe, the writing is a Markdown file in a GitHub repository that belongs to you. The README that every new site starts with says "This repository is your publication" and lists what it holds: your settings, your author profile, and every article and page you write. The default destination is GitHub Pages. When Galascribe builds and publishes your site, the README says, the work happens inside your own GitHub account, using GitHub's build minutes, not on our servers. Our software changes files in that repository. It is not where the files live.

All three of the others offer a way out, and that deserves saying. Substack's help centre describes an export that produces a zip of your publication's data, including your posts and your subscriber list. WordPress.com's export is an XML file of posts, pages, comments, categories and tags; its support page says the file links to your media instead of containing it, and leaves out your theme and plugins. Ghost lets you self-host with direct SSH and database access, and its hosting page describes that option as "Best for teams who are comfortable managing servers".

So the difference is not that they trap you. It is where the working copy sits. With them, leaving is an export you run at the end. With us, leaving is a `git clone`, because the files were never anywhere else. We made the longer argument in our post "Your writing should live in a repository you own".

Likes and comments are held in our database, because a static site cannot count them. Everything you write, the articles and pages, is in your repository. The files are plain Markdown, and the renderer is published as versioned packages.

## What this means for you

If your first requirement is that your archive sits in a repository you control, that is what we built.

Whichever service holds your writing, do the export or the clone today and open the result, so you know what you would be holding. If you want to try ours, the start flow is at [app.galascribe.com](https://app.galascribe.com/)
