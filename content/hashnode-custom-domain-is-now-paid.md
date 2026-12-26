---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a2591a-b63d-74a2-a1de-ded3549818cd
kind: article
title: Hashnode's custom domain is on the $5 plan. What a free blog on your own domain looks like
description: On Hashnode the custom domain, API and GitHub backup are on the Pro plan. What Galascribe gives free, what it lacks, and how a move works.
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- hashnode
- ownership
- migration
- publishing
status: published
createdAt: '2026-12-09T04:40:52.000Z'
publishedAt: '2026-12-09T04:40:52.000Z'
slug: hashnode-custom-domain-is-now-paid
redirects: []
extensions: {}
summary: Hashnode's pricing page lists a custom domain, the GraphQL API, the GitHub backup and the removal of Hashnode's branding under Pro, at $5 a month per seat. Galascribe is free for one site on your own domain, and every post is a Markdown file in a GitHub repository you own on every plan. It has no developer community and no Hashnode importer, so posts move one at a time through the editor's Markdown view. This post says who should stay and who might move.
faq:
- question: Is a custom domain free on Hashnode?
  answer: No. Hashnode's pricing page lists "Custom domain" under Pro, which is "$5 a month per seat", or $50 a year. We read it on 8 December 2026.
- question: Is there a free blog with my own domain and my posts in GitHub?
  answer: Galascribe is free for one site on your own domain. Every post is saved as a Markdown file in a GitHub repository that belongs to you, on every plan, and the site is served from it. You sign in with GitHub.
- question: Can Galascribe import my Hashnode posts?
  answer: No. There is no Hashnode importer. Hashnode's pricing page says posts are Markdown, and Galascribe's editor has a Markdown view, so a post can be pasted in, one at a time. With hundreds of posts that is a real cost, and you should count it before moving.
---

A blog on Hashnode with your own domain needs the Pro plan. Hashnode's pricing page lists these under Pro, at "$5 a month per seat", or $50 a year:

- "Your own domain, SSL included"
- "Headless GraphQL API"
- "GitHub backup"
- "No Hashnode branding"

The free plan is still there ("Start your blog, free"), at a Hashnode address.

Five dollars a month is a fair price for good software, and Hashnode is good software. This post is for the writer who wants two things without a monthly fee: their own domain, and a copy of every post in their own GitHub. We make Galascribe, so read what follows as a maker's answer.

## What Galascribe gives free

**Your own domain.** One site is free, on your own domain or a subdomain of it.

**Your posts in your GitHub, on every plan.** Each post is a Markdown file in a repository that belongs to you, and the site is served from it. There is no backup to switch on, because the repository is where the posts live. If Galascribe closed tomorrow, everything you had published would stay online and stay yours. Publishing a new post does need our service.

**An email newsletter** to 50 subscribers. Basic is $12 a month, or $96 a year, and takes the list to 500.

You sign in with GitHub. For most writers that is the odd part. For you it is one click.

## What it does not have

**A developer community.** Hashnode shows your posts to other developers. We do not put your posts in front of strangers: there is no trending list and nothing that recommends you to readers. People will find you through search, links and your own emails, which is slower.

**An API.** There is no GraphQL endpoint. What you have instead is the repository: plain Markdown files you can clone, read and script against.

**An importer for Hashnode.** We read exports from Substack, WordPress, Medium and Ghost, and not from Hashnode. Posts move one at a time: copy a post's Markdown and paste it into the editor's Markdown view. Ten posts is an evening. Three hundred is a reason to stay.

**Theme code.** There are seven built-in themes, and no theme upload.

## Who should stay on Hashnode

If the community brings you readers, if you use the API for your own front end, or if $5 a month is simply fine, stay. Nothing here is a complaint about Hashnode.

## Who might move

A writer with a small number of posts who wants the domain and the files without a monthly fee, and who would rather have a repository than a backup of one.

## The steps

1. At [app.galascribe.com](https://app.galascribe.com/), continue with GitHub and set up a site. It is four short steps.
2. For each post: New post, switch the editor to Markdown, paste the post, check the preview, save.
3. Press Publish when the posts read right.
4. Point your domain at the new site.
