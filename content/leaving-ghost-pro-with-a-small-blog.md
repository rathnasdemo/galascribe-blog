---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a258ca-f29c-705c-b209-4449884dc8df
kind: article
title: Leaving Ghost(Pro) with a small blog, for the writer who finds $18 a month too much
description: Ghost is good software. For a small blog that earns little, the hosted plan is a real cost. What moves to a free blog you own, and what does not.
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- ghost
- ownership
- migration
- publishing
status: published
createdAt: '2026-12-09T03:13:45.000Z'
publishedAt: '2026-12-09T03:13:45.000Z'
slug: leaving-ghost-pro-with-a-small-blog
redirects: []
extensions: {}
summary: Writers on Ghost's forum and on Bluesky say the same thing in 2025 and 2026, that they like Ghost and that the hosted plan costs too much for a small blog. This is what Galascribe does and does not do for that writer. Posts come over from a Ghost export with their dates and tags, one site is free with email to 50 subscribers and $12 a month to 500, it cannot charge readers, and it needs a free GitHub account.
faq:
- question: Is there a cheaper alternative to Ghost(Pro) for a small blog?
  answer: Galascribe is free for one site on your own domain, with an email newsletter to 50 subscribers, and $12 a month for up to 500. It cannot charge readers, so it suits a blog that is free to read. Ghost's own software is also free if you host it yourself.
- question: Can I move my Ghost posts?
  answer: Yes. Ghost Admin exports everything as one zip file from Settings, Advanced, Import/Export. Galascribe reads that zip in your browser, asks for your Ghost site's address so the links in your posts work, and keeps each post's date and tags. Each picture arrives as a link to the original, and you upload it again in the editor. Nothing goes live until you publish.
- question: What do I lose by leaving Ghost?
  answer: Paid memberships, because Galascribe cannot charge readers. Ghost's themes and integrations. And if your list is larger than 500 subscribers, Galascribe's next plan is $149 a month, which is more than Ghost.
---

Read Ghost's own forum and you find a sentence that keeps coming back from people who like the product. "I like Ghost. It is just expensive now." "Costing too much for a small time writer." Since July 2025 the cheapest hosted plan also cannot charge readers, so a small writer pays a monthly fee for a blog that cannot earn it back there.

Ghost is good software, and none of this is a complaint about it. The question is only what a small blog should cost. We make Galascribe, so read what follows as a maker's answer.

## What it costs

One site on Galascribe is free, on your own domain, with an email newsletter to 50 subscribers. Basic is $12 a month, or $96 a year, and takes the list to 500. Ghost's pricing page listed its Starter plan at $18 a month billed yearly when we read it on 8 December 2026. On that page Starter has no paid subscriptions, a 5 MB limit on each uploaded file, and one built-in theme with no custom themes. Check it yourself, because prices and plans change.

Above 500 subscribers our next plan is $149 a month, which is more than Ghost, so this guide is for a list of up to 500.

## What comes with you

**Your posts, with their dates and tags.** Ghost's help page says "JSON and CSV exports available at any time from Ghost Admin". The export is one zip file. Galascribe reads the zip in your browser and shows what it found before anything is written.

**Your links.** Ghost writes its export without your site's address, so the import asks you to type it once. The links between your posts then point where they should.

**Your members, as subscribers.** The same zip holds members.csv, and Galascribe imports a CSV with an email column. Members who turned your emails off in Ghost are left out and counted, so they stay off your list.

**Your address.** Point your domain at the new site and your links keep working.

## What does not

**Paid memberships.** Galascribe cannot charge readers. If your Ghost site earns money, this is not your next home.

Most Ghost sites do not. Synaps Media, a company that hosts Ghost sites, reads the public side of every live Ghost site it can find. Its report with data as of 1 December 2026 could read the membership settings of about 54,700 sites and says "12% sell paid subscriptions". Among the sites it sorts as Personal the share is 9%, and the median member count of those that posted in the last 90 days and show a count is 19 ([The State of Ghost, November 2026](https://www.synapsmedia.com/state-of-ghost/2026-november/), CC BY 4.0). It counts a site as selling when it has a paid tier and Stripe connected.

**Your theme and integrations.** There are seven built-in themes, and no theme upload.

**Your pictures, for now.** The import cannot copy a picture from another site. Each one arrives as a link to the original, the import tells you how many, and you upload them again in the editor. Save your pictures before you close the Ghost plan, because the links stop working when the old site does.

**Posts without a rendered body.** If a post in the export has no HTML, it is skipped and listed, so you can see which ones.

## The part people find odd

You sign in with a GitHub account. It is free, and it is the point of the product: every post is saved as a plain Markdown file in a repository that belongs to you, and the site is served from it. If Galascribe closed tomorrow, everything you had published would stay online and stay yours. Publishing a new post does need our service.

## The steps

1. In Ghost Admin: Settings, then Advanced, then Import/Export. Open the Export tab, choose All data and download it. Keep the zip, and unzip a copy to get members.csv.
2. At [app.galascribe.com](https://app.galascribe.com/), continue with GitHub and set up a site. It is four short steps.
3. Open Posts and choose Import. Choose the zip and type your Ghost site's address.
4. Check what it found, import, read through the posts, and press Publish when they read right.
5. Import members.csv, point your domain at the new site, then close the Ghost plan.

The side-by-side comparison, with a source for every claim about Ghost, is on the [Ghost alternative page](https://app.galascribe.com/alternatives/ghost).

Own your audience instead of renting it.
