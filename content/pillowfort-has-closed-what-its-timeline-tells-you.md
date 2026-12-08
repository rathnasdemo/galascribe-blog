---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a255c7-7197-7f2a-86b2-faa0ccba81d5
kind: article
title: Pillowfort has closed. Its 46-day timeline is a lesson for anyone who publishes on a hosted platform
description: Pillowfort told its users on 19 October that its last day would be 4 December. What the timeline tells anyone who publishes on a hosted platform.
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- platforms
- ownership
- shutdowns
- publishing
status: published
createdAt: '2026-12-08T13:11:03.000Z'
publishedAt: '2026-12-08T13:11:03.000Z'
slug: pillowfort-has-closed-what-its-timeline-tells-you
redirects: []
extensions: {}
summary: On 19 October 2026 Pillowfort, a blogging and social platform for fans and creators, announced that its last day would be 4 December, 46 days later. Users were told a blog export was coming "soon", with a browser extension as the stopgap. A blog published with Galascribe is a set of Markdown files in the writer's own GitHub repository, served on their own domain, so the published site does not depend on us staying in business.
faq:
- question: What happened to Pillowfort?
  answer: Pillowfort, a blogging and social platform for fans and creators, announced on 19 October 2026 that it would close. Its last day was 4 December 2026. Founder Julia Baritz wrote that nobody could be found to take over as head of the organization, so the only option left was to close it. Subscriptions were cancelled, refunds were offered for purchases and donations from the previous 75 days, and users were told a blog export feature was coming soon.
- question: Could Pillowfort users export their posts?
  answer: The announcement promised "a blog export feature soon" that would save a text file of all a user's blog posts. In the meantime it pointed to the unofficial Tassel browser extension for downloading an archive of a blog. It gave no export deadline, and the notice does not record whether the official export shipped before the last day.
- question: What happens to a Galascribe blog if Galascribe closes?
  answer: Every post is a Markdown file in a GitHub repository the writer owns, and the site is served from that repository on the writer's own domain. The published site stays up without Galascribe, and taking the files elsewhere is a git clone. What is kept on Galascribe's service, not in the repository, is the newsletter subscriber list (exportable as a CSV) and readers' likes, comments and follows.
---

On 19 October 2026 the people who blog on Pillowfort read a post from the staff account titled "Pillowfort is closing." Pillowfort was a blogging and social platform for fans and creators, and in its founder's words it ran for nearly ten years. The post gave one date: "Pillowfort's last day will be December 4th, 2026." That is 46 days.

The founder's own [announcement](https://web.archive.org/web/20261020001923/https://www.pillowfort.social/posts/8413273) is where the dates and the reasons come from, and both are worth reading closely.

## The timeline

- **19 October 2026:** the closure is announced. The site keeps working.
- **From the announcement:** all subscriptions are cancelled. Paying users keep the features they paid for until the last day. Refunds are offered for any purchase or donation made in the previous 75 days, since 5 August.
- **"Soon":** a blog export feature is promised, one that saves a text file of all your posts. Until it arrives, the notice points to the unofficial Tassel browser extension for downloading an archive of your blog. It gives no deadline for either.
- **4 December 2026:** the last day. The front page now reads [Pillowfort has closed](https://web.archive.org/web/2026id_/https://www.pillowfort.social/), and says the code repository "will be made open source soon."

Julia Baritz, the founder, was direct about why. She had hoped to hand the site to a nonprofit. Many people reached out about it, but "it became apparent that we crucially wouldn't be able to find someone to take over as the head of Pillowfort and lead the organization." She also wrote that the site "never really recovered from the security incident in 2021", when it had to go down for several weeks, and that at its biggest the team was one community manager, one content moderator and three web developers, all part-time. [RuntimeWire](https://runtimewire.com/article/pillowfort-closing-december-2026-julia-baritz) reported the closure two days later.

The notice names no place to go next. It ends with a hope that "someone else will come along and create a better platform for us all."

## Why a blog elsewhere is in the same position

Pillowfort was a particular kind of place, but the arrangement is the usual one. Your posts live on someone else's servers, you reach them through their editor, and your readers reach them at an address the platform controls. When the arrangement ends, three things happen in order. You lose the ability to carry on as before, then the site goes dark, then the work is gone unless you saved it.

Here the closure was an honest one, and it is worth saying so. It came with refunds, an offer of a text export and a stopgap tool, and an apology. Even so, the export was a promise of something coming "soon", on a platform with weeks left. A writer with years of posts had a project to do under a deadline, using a tool the platform did not make, while readers needed to be told where to find them.

None of this was a surprise to a careful reader of the notice. A platform that runs on a skeleton crew, led by a founder who writes that she has been burned out for years, is a platform one person away from stopping. That is not a criticism of Pillowfort. It describes a great many places where people publish.

## The question to ask any host

Whether a host will close is not something a user can find out. A question that can be answered today is this: **on the day the notice arrives, what already exists outside their servers?**

If the answer is "an export I can request, when it ships", you have a project and a deadline. If the answer is "the whole site, in files I already hold, at an address I already own", you have nothing to do.

Galascribe is built so that the second answer is true before anyone needs it. Every post is a Markdown file committed to a GitHub repository that belongs to the writer, and the site is served from that repository on the writer's own domain. If Galascribe closed tomorrow, the published site would stay where it is, and moving the files is a `git clone`. We should be plain about what that does not cover. Writing a new post uses our service. The newsletter subscriber list lives with us and exports as a CSV. Readers' likes, comments and follows are stored on our service, not in the repository.

If you publish on a hosted platform today, it is worth ten minutes to find out which answer you would give. A site that gives the second one starts free, with one site, at [app.galascribe.com](https://app.galascribe.com/).

Own your audience instead of renting it.
