---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a17138-2dcc-7897-9099-0a82c5af69e8
kind: article
title: Scheduling a post is not scheduling a publish
description: Galascribe's Schedule button holds one pending publish per site, so we built dated drafts and a ten-minute sweep for blogs instead.
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- publishing
- scheduling
- api
- blogging
status: draft
publishAfter: '2027-01-22'
createdAt: '2026-10-25T04:01:09.000Z'
summary: 'In October 2026 the Schedule button scheduled one deploy at one instant, with one pending schedule per site, so it could not run a blog calendar. Galascribe added Staggered release instead: a draft carries a publishAfter date and a sweep every ten minutes publishes due drafts in the site''s time zone. It has no time of day and needs our API to be running.'
faq:
- question: 'Why can''t the Galascribe Schedule button run a blog calendar?'
  answer: 'When we checked on 2026-10-24 it scheduled a publish: one deploy at one instant, and a site could have one schedule pending at a time; API keys had no scope to schedule, the editor''s publishedAt kept the save date, and editing a scheduled post cancelled the schedule. Since 2026-10-25 the editor''s Schedule button sets a draft''s release date instead.'
- question: 'What is Staggered release on Galascribe?'
  answer: 'A setting in the site''s Settings, off by default, that releases scheduled drafts on their dates. A draft carries a publishAfter date in its front matter, written as YYYY-MM-DD, and the site''s time zone is chosen from the browser''s IANA list. The Posts page marks such drafts as Scheduled.'
- question: 'How does a staggered release publish a post?'
  answer: 'A sweep in the API''s worker runs every ten minutes. For each site with the setting on, it takes dated drafts whose date is today or earlier in the site''s time zone, sets status to published, sets publishedAt to the release moment and removes publishAfter, in one commit and one publish.'
- question: 'Can I set a time of day for a staggered release?'
  answer: 'No. The release has day precision only, so a post dated a Sunday goes out within about ten minutes of midnight at the start of that Sunday in the site''s zone.'
- question: 'Does Staggered release hide the draft until its date?'
  answer: 'No. A dated draft is a file in your repository. If the repository is public, as it must be for Pages on a free GitHub account, anyone can read the post before its day. If the site requires review, the sweep writes nothing and shows the post as waiting for review.'
slug: scheduling-a-post-is-not-scheduling-a-publish
redirects: []
listen:
  audio: assets/listen/scheduling-a-post-is-not-scheduling-a-publish.mp3
  durationSeconds: 383
  format: conversation
extensions: {}
---

The plan we wrote on 2026-10-20 for this blog was eighteen posts, two a week, from 2026-10-25 to 2026-12-25. Galascribe already had a Schedule button that set a date and time for a publish, and the API answered a second pending schedule on the same site with a `409 SCHEDULE_EXISTS`. That one fact ruled out the obvious feature. Three more finished the job, and what we built instead was a different feature that happens to share the word.

## Why the Schedule button could not run a blog

On 2026-10-24 the button scheduled a publish: one deploy at one instant. You saved the post, which made a branch and a pull request in your repository, then chose a date and time, and at that moment the named changes were merged and the site was built. The API accepted a time between 5 minutes and 366 days ahead, and still does for tools that call it directly. Against a blog's calendar it had four problems, all of which we checked in code that day.

First, a site could have one schedule pending at a time. The App said so in its own words, and still does for a schedule already pending: "There can be one at a time." A single schedule can name several changes, but they all go out together. Eighteen posts on eighteen dates means eighteen separate sittings, each started after the previous post has gone live.

Second, a key could not schedule. Our API keys carried scopes for reading, writing content and publishing, and the capability to schedule was in none of them. Scheduling also needed a recent sign-in. The tool that was going to push this blog's posts could not set their dates.

Third, the dates came out wrong. The editor filled a post's `publishedAt` with the moment of saving, and the Schedule button did not change it, so every post would have been dated the day we saved it, not the day it went live.

Fourth, editing a post that sat in a schedule cancelled the schedule. The editor warned you, and still does for a pending schedule: "Saving your changes cancels that schedule." A calendar you cannot touch is a poor calendar for writers who keep revising.

Our own v1 definition had asked for something else. It said posts were staggered: published at a future preset date declared in the Markdown file itself, written as `YYYY-MM-DD`, read in the owner's time zone, with day-level precision judged sufficient. The v2 button is a scheduled publish. A blog needs a date on each post. On 2026-10-24 I asked for the second as an option, switchable per site.

The next day the button itself changed. Since 2026-10-25 the editor's Schedule press queues the draft on its release date, and the publish sheet offers no date and no time: it says the post goes out on its release date and waits on your site as a draft until then. A timed publish can still be made by a tool that calls the API with `scheduledFor`, and a schedule already pending still shows in the bar and can be cancelled. What follows is the feature that press now runs.

## What we built instead

A draft can carry a `publishAfter` date in its front matter. This is the front matter of the draft of our post about likes and comments:

```yaml
status: draft
publishAfter: '2026-11-15'
```

The field is allowed on drafts only. Saving a dated draft while the setting is off is refused with a `409 STAGGERED_RELEASE_DISABLED`, and putting a date on a published post is refused with a `422 PUBLISH_AFTER_ON_PUBLISHED_POST`.

The setting is a Staggered release section in the site's Settings, just under Publishing, with a switch ("Release scheduled drafts on their dates") and a time zone chosen from the browser's list of IANA zones. It is off by default. While it is on, the editor shows a "Release on" field for drafts, the Posts page marks them "Scheduled" with the date, and Home shows the next release.

The work is done by a sweep inside the API's worker, every ten minutes. For each site with the setting on, it reads the dated drafts at the head of the site's repository and takes those whose date is today or earlier in the site's time zone. It rewrites each file once: `status` becomes `published`, `publishedAt` becomes the moment of release, and `publishAfter` is removed so the renderer never sees it. Everything due goes out in one commit and one system-started publish. The sweep re-judges every file before it rewrites it, so a stale listing cannot publish anything, and a released post is never touched again because it no longer reads as a draft.

Two cases are handled on purpose. If the site requires review, the sweep writes nothing and shows the post as waiting for review; the setting never overrides a person's approval. If a release fails, it is recorded, alerted and retried after 10 minutes, then 30 minutes, 2 hours and 6 hours, and given up after eight attempts. Changing the post's date starts it again. A site that is merely not ready, for instance with a publish in flight, is waited for and not counted as a failure.

We shipped the contract change as schemas 3.19.0 and deployed the API on 2026-10-24. As of 2026-10-25 this blog runs on it: the setting is on, in the America/Los_Angeles time zone, and the front matter of its eight drafts already carries their dates.

## What it does not do

It has no time of day. A post dated a Sunday goes out within about ten minutes of midnight at the start of that Sunday in the site's zone, and our own plan names hours (Sunday 18:00 and Friday 04:00 Pacific) that a date cannot say. It also depends on us. In v1 whether a post published was a function of its dates and today's date alone, so publishing continued when the platform was down. In v2 the site's workflow has no cron, so nothing publishes without our API; when the worker is back, anything whose day has passed goes out on its first sweep.

A release is also deliberately cautious. It goes out only when what is live is exactly the head of the repository it was made on, so a site that holds work nobody has published yet waits until someone publishes it. That keeps the sweep from shipping a half-finished edit along with the post.

It does not hide the draft either. A dated draft is a file in your repository. If the repository is public, as it must be for Pages on a free GitHub account, anyone can read the post before its day.

If you want a post live on a particular date, switch on Staggered release, pick the time zone you think in and put the date on the draft, in the editor's Release on field or with its Schedule button.

To set up a site of your own, the start flow is at [app.galascribe.com](https://app.galascribe.com/)
