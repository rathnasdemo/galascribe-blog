---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a2c7f0-d727-7a43-a2f9-958d49ebb2dd
kind: article
title: We wrote that nobody had answered. Three times, the answer was already out.
description: We went back over a month of our own posts and corrected ten. Three were wrong the day we published them, all with the same kind of sentence.
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- writing
- blogging
- productivity
- ai
status: published
createdAt: '2026-12-30T17:12:59.000Z'
publishedAt: '2026-12-30T17:12:59.000Z'
slug: we-wrote-that-nobody-had-answered-three-times-the-answer-was-already-out
redirects: []
extensions: {}
summary: 'On 28 and 29 December we searched 49 of our daily posts for things we had called missing or unknown, and corrected ten posts. Five had been overtaken by events. Two left something out. Three were wrong when they went out, and each had the same kind of sentence in it: we looked and found nothing. This is what that sentence hides, what we changed, and which copies we could not fix.'
faq:
- question: How do you correct a blog post that turned out to be wrong?
  answer: We put one dated note at the top, say plainly what was wrong, link the source, and leave the old text below it. A reader who saw the first version can then see what changed.
- question: What should I write when I cannot find an answer?
  answer: Say where you looked and on what day. That stays true after the answer turns up, and it lets a reader check the places you missed.
---

On 7 December we published a post called [Would you trust a math AI claim you cannot read?](https://dev.to/galascribe/would-you-trust-a-math-ai-claim-you-cannot-read-3fll) It was about a Tencent project. We wrote that we could not read its methods, its numbers or its license, and we told readers to wait for them.

They were already public. Tencent's repository held its solutions to 65 problems and a record of 416 runs, failed ones included, posted five days before. We had opened one page, seen only a title, and stopped.

## The same sentence, three times

This week we searched 49 of our daily posts, from 28 November to 28 December, for sentences like that one, looked up more than fifteen of them again, and corrected ten posts. Five had simply been overtaken: a bug was fixed, a company replied, a service came back. Two left something out: an update from the day before, and a program that was linked in the very page we were quoting. Those are slips, and we said so.

The other three were wrong on the day they went out:

- **7 December, Tencent.** We said there was nothing to read. There was.
- **8 December, HashiCorp.** We said [we had searched and found no bulletin](https://dev.to/galascribe/would-your-pipeline-notice-a-terraform-release-signed-with-a-stolen-key-3hoa) about its stolen signing keys. Its first one had come out the day before. A week later the company wrote that it had found no evidence the keys were taken at all.
- **18 December, Google.** We said [Google had given no reason](https://dev.to/galascribe/will-you-need-a-google-login-to-see-search-results-past-30-1122) for asking people to sign in after 30 results. By two later reports, it had given one to Android Authority the day before: spam and abuse.

We had been careful with the claims in those posts. We named who said what and marked what was unproven. The sentence that failed was the one that felt safest, because it accused nobody of anything.

But it does accuse somebody. "Google has given no reason" is a statement about Google. All we actually knew was something about ourselves: we looked in a few places and did not see one. Then we built an opinion on the silence. In the HashiCorp post we wrote, "What I did verify is the silence." You cannot verify a silence by opening a page or two.

## Why we did it

We use AI to help research and write these posts. Our research step was allowed to open a page, fail to find something, and write "not available" down as a fact. In the finished draft that sentence looked like every other checked line.

A person working alone does the same thing on a deadline. You search once, the first results are all news stories, and "the company has not commented" slides into the draft.

So we changed two things. The research step now has to go looking for the missing thing before it may say it is missing, and it has to write down which pages it opened and when. And every post is read again two days later, with one question: is the thing we called missing still missing? Both started this week. The second one has already caught something: we had written that Google described no way around a new block in Gemini for the researchers it stops, and the same page linked to a program where approved security teams can ask for access. The first one we cannot judge yet.

**Update, 31 December:** the second read caught another one. Our post of 29 December told a writer's test of an AI checker and gave no date for it. The test was from July, and in August its author had put a newer post in its place. Nothing in ours was false, and a reader would still have taken a July test for this week's news. The three copies we can edit now carry a note, and the check that every post passes before it goes out now looks for a source that its own author has replaced. That makes eleven.

## What we could not fix

Each corrected post now has a dated note at the top. The old text stays under it. We think that is the honest way, because a reader who remembers the first version can see what changed.

We could do that on our blog, dev.to, Medium and Reddit. On Bluesky, X, Threads and WhatsApp we could not edit the old posts. The wrong versions are still there, with no note, and that is where a short claim travels fastest.

We made one more mistake while fixing the others. On Reddit we saved a correction over a paragraph without keeping the old wording, and about 32 characters of it are gone. Our tool now keeps a copy first.

## Try it on your own posts

Search your blog for "has not said", "no word yet", "I couldn't find" and "nobody knows". Open each one and look again. A month of posts, 49 of them, took us two days, 28 and 29 December.

And when you next write that sentence, put yourself in it. "I read their status page and their blog on 8 December and saw nothing" is longer and a little embarrassing. It is also still true after they answer.
