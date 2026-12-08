---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a254ed-e4a1-7cbd-a5ac-da77a0348e5f
kind: article
title: Anything is closing its app builder. Its timeline is a lesson for anyone who publishes on a hosted platform
description: Anything, valued at $100M in 2025, switches its editor off on 11 December and its hosting off on 4 January. The lesson for anyone on a hosted platform.
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- platforms
- ownership
- shutdowns
- publishing
status: published
createdAt: '2026-12-08T09:13:26.000Z'
publishedAt: '2026-12-08T09:13:26.000Z'
slug: anything-is-closing-its-app-builder-what-the-timeline-tells-you
redirects: []
extensions: {}
summary: 'On 6 December 2026 the app builder Anything told its users it is winding down. Its own notice gives the dates: the editor is turned off on 11 December, hosting stops on 4 January 2027, and anything not exported is deleted on 4 March. A blog published with Galascribe is a set of Markdown files in the writer''s own GitHub repository, served on their own domain, so the published site does not depend on us staying in business.'
faq:
- question: What is happening to Anything?
  answer: Anything, a San Francisco vibe-coding startup, is winding down its AI app builder and its hosting. Its closure notice says new sign-ups are closed, the editor is turned off on 11 December 2026, hosting is turned off on 4 January 2027 (apps go offline), and projects, databases, assets and secrets not exported by 4 March 2027 are permanently deleted. It recommends moving apps to Replit or exporting them as a zip file.
- question: Did Anything run out of money?
  answer: It has not said. TechCrunch reported on 6 December 2026 that, unlike the Indian app builder Rocket, which shut down days earlier after a funding round fell through, Anything has not disclosed whether financial constraints played a role. In September 2025 it had raised funding at a $100 million valuation.
- question: What happens to a Galascribe blog if Galascribe closes?
  answer: Every post is a Markdown file in a GitHub repository the writer owns, and the site is served from that repository on the writer's own domain. The published site stays up without Galascribe, and taking the files elsewhere is a git clone. What is kept on Galascribe's service, not in the repository, is the newsletter subscriber list (exportable as a CSV) and readers' likes, comments and follows.
---

On Saturday 6 December 2026 the people who build apps on Anything got an email. Anything is a San Francisco startup that let you describe an app in words and have it built and hosted for you. In September 2025 it raised money at a $100 million valuation, a few weeks after its launch. Fifteen months later it is winding down app building and hosting.

The company's own [closure notice](https://www.anything.com/docs/closure) gives the dates, and the dates are the lesson.

## The timeline

- **Now:** new sign-ups are closed and will not reopen. Everything else keeps working.
- **11 December 2026:** the editor is turned off. Nobody can change an existing app or start a new one. Published apps stay live.
- **4 January 2027:** hosting is turned off. Every app on the platform goes offline. The platform's own `.created.app` addresses can stop working.
- **4 March 2027:** projects, databases, assets and secrets that were not exported are permanently deleted.

Anything is doing this more decently than many. There is a migration page, an export of code, database, assets and secrets as one zip file, a recommended new home (Replit, a competitor), and a way to take a domain bought through them to another registrar. Three months to export is more than some closed platforms have offered. None of that changes what the first date means: from the day of the email, a builder has five days to make a last change to something they may have been working on for a year.

[TechCrunch](https://techcrunch.com/2026/12/06/vibe-coding-startup-anything-shuts-down-its-ai-app-builder-a-year-after-reaching-100m-valuation/) notes that Anything has not said whether money was the reason. Days earlier another app builder, Rocket, announced its own shutdown after a funding round fell through. Two in one fortnight, one of them with a nine-figure valuation twelve months old.

## Why a blog is in the same position

An app builder and a blog platform look like different businesses. From the user's chair they are the same arrangement: your work lives on someone else's servers, you reach it through their editor, and your readers reach it through an address they control. When the arrangement ends, three things happen in order, and the Anything timeline shows them in their usual order: first you lose the ability to change what is there, then what is there goes offline, then it is gone.

Writers have lived through this often enough that the pattern is familiar. [Typepad](https://everything.typepad.com/blog/2025/08/typepad-is-shutting-down.html) told its users in August 2025 that it would close on 30 September 2025, after 22 years. Listed, the blogging service of the Standard Notes app, [closes on 31 December 2026](https://listed.to/). Each gave an export. Each also gave a deadline, and a deadline is the real product of a shutdown: a few weeks in which to learn a new tool, rebuild, and tell your readers where you went, while the old address decays.

## The one question to ask any host

Whether a host will close is not something a user can find out, and a $100 million valuation did not settle it for Anything. A question that can be answered today: **on the day the email arrives, what already exists outside their servers?**

If the answer is "an export I can request", you have a project to do under a deadline. If the answer is "the whole site, in files I already hold, at an address I already own", you have nothing to do.

Galascribe is built so that the second answer is true before anyone needs it. Every post is a Markdown file committed to a GitHub repository that belongs to the writer, and the site is served from that repository on the writer's own domain. If Galascribe closed tomorrow, the published site would stay where it is, and moving the files is a `git clone`. We should be plain about what that does not cover: writing a new post uses our service, the newsletter list lives with us (it exports as a CSV), and readers' likes, comments and follows are stored on our service, not in the repository. The posts and the site are yours in the sense that matters on the day of the email.

If you have something on a hosted platform today, it is worth spending ten minutes finding out which answer you would give. To start a site that gives the second one, the start flow is at [app.galascribe.com](https://app.galascribe.com/).

Own your audience instead of renting it.
