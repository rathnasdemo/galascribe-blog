---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a2d808-f6bf-7ab0-b50a-4b205a9d4057
kind: article
title: 11 strangers were confirmed on a newsletter they never asked for. It had 7 real subscribers
description: Álvaro Blanco's small newsletter got between zero and three sign-ups a day. Then in December 2026 a bot filled its form with other people's addresses for two…
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- discuss
- security
- webdev
- newsletter
status: published
createdAt: '2027-01-02T20:13:15.000Z'
publishedAt: '2027-01-02T20:13:15.000Z'
slug: 11-strangers-were-confirmed-on-a-newsletter-they-never-asked-for-it-had-7-real
redirects: []
extensions: {}
---

Álvaro Blanco's small newsletter got between zero and three sign-ups a day. Then in December 2026 a bot filled its form with other people's addresses for two days, and 11 of those strangers ended up marked as confirmed.

That should not happen on a list with a confirmation email. It changes how I would clean up after a bot, because "confirmed" is the column most of us would trust.

## The confirmation email was the part that did harm

Blanco's form already sent a link to each new address and waited for it to be opened. This kept most of the fakes off the list. But around 425 of those emails went out during the attack, nearly all to people who had not asked for one.

Two spam complaints came back. Blanco worked that out as roughly 0.46% of the emails sent, just under the level at which, Blanco writes, Amazon's email service may pause an account.

The pause is real for some. In January 2026 the blog The Autodidacts reported that two or three complaints had stopped all its sign-in and confirmation emails.

## Nobody had to click for a stranger to be confirmed

Blanco's explanation for the 11 is that company mail filters open every link in a message to check it. The form saw a visit and recorded a yes. If you run your own form, Blanco's repair is worth copying: the link now opens a page with a button, and only pressing the button confirms.

That helps with the next attack, but it does nothing for a list that has already been hit. Blanco's had more false confirmations than real subscribers. A stranger let in by a mail filter and a reader who opened the link both show as "confirmed", and I would still need a way to tell them apart.

## Asking them again repeats the mistake

Kit's help page suggests deleting the obvious fakes, then emailing the rest and removing anyone who doesn't opt in again. I disagree with that last email. It gives the same strangers a second message to report. If staying on the list takes one click on a link, the filter that said yes the first time can say yes again.

## The sign-up time is harder to fake

Flavio Copes, who writes about programming, had 34 confirmed addresses after an attack in August 2026 and could not tell how they got confirmed. Copes removed them all because they came from the same hours as the rest.

I would use that rule, even though it can cost me a real reader. It fails in two cases. A slow bot that adds one address a day leaves no crowd to find. And a busy day may be real if somebody linked to you, so look for that link before you remove anyone. If you recognise most of the names from your busiest day, my rule is wrong for that day.

## Find your crowded day

1. Search your inbox for out-of-office replies you can't explain. Those are what alerted Copes.
2. Sort your subscribers by sign-up date and count how many joined on each of the last 30 days.
3. On any day far above your usual, mark the people you recognise.
4. Leave everyone else from that day out of your next issue, including the confirmed ones.

Start with the count, because it tells you whether you need the rest. How many people joined on your busiest day, and how many of them do you recognise?

Sources:

- https://alvaroblanco.dev/en/blog/subscription-bombing-newsletter-attack/
- https://flaviocopes.com/newsletter-spam-attack
- https://www.autodidacts.io/ghost-newsletter-sign-up-spam/
- https://help.kit.com/en/articles/3075200-listbombs
