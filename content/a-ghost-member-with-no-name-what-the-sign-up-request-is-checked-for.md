---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a27e26-6da4-7a50-ac5d-1cc07b0c39b5
kind: article
title: 'A Ghost member with no name: what the sign-up request is checked for'
description: Your Ghost pop-up requires a name, yet members arrive without one. We read Ghost's own sign-up code, step by step, to see what the server checks.
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- webdev
- tutorial
- security
- help
- ghost
- newsletters
status: published
createdAt: '2026-12-16T09:19:37.000Z'
publishedAt: '2026-12-16T09:19:37.000Z'
slug: a-ghost-member-with-no-name-what-the-sign-up-request-is-checked-for
redirects: []
extensions: {}
summary: 'Three Ghost site owners asked the same question in two days: how do fake subscribers get in without the name the sign-up pop-up requires? We read Ghost''s source for a sign-up. Since 6.53.0 the server wants a token that it hands to anyone who asks, then an email and nothing else. It creates the member only when the emailed link is opened, and stores a location taken from the sender of the request.'
faq:
- question: How can someone join my Ghost site without the name my sign-up form requires?
  answer: The name rule belongs to the pop-up form. Ghost's server accepts a sign-up request that carries an email address and, since Ghost 6.53.0, a token that the server gives to anyone who asks. It stores an empty name when none was sent. Any form or script that sends the request directly never meets the pop-up's rule.
- question: Does a sign-up request alone create a member in Ghost?
  answer: No. In the code we read on 15 December 2026, the request only sends an email with a link. The member is created when that link is opened, and nothing further is asked of whoever opens it.
- question: What can a Ghost site owner do on the server side against fake sign-ups?
  answer: Ghost's help page names one setting, Settings, Membership, Spam filters, which blocks whole email domains, one per line. Since Ghost 6.53.0 a request without an integrity token is refused by default; on an older self-hosted Ghost the setting is verifyRequestIntegrity. Ghost(Pro) says it also blocks spam sign-ups when it sees patterns of abuse across its network.
---

Between 14 and 15 December 2026 we met the same question three times: on Bluesky, in r/Ghost and on Ghost's own forum. Each time a site owner had fake subscribers in the members list, and each time the puzzle was the same. The sign-up pop-up requires a name. These members have none. How did they get in?

On the forum a moderator answered in one sentence: "The api (which your sign up form is calling) doesn't enforce a name." That is true. We wanted the lines behind it, so we read the two functions in Ghost's source that handle a sign-up (the `main` branch of TryGhost/Ghost, read 15 December 2026). This is what they do, in order.

## Before either function: the integrity token

Added on 16 December 2026, the day this went out. Our first reading began at the two functions below and missed the check that runs before them. An answer on Ghost's forum named it, and we read the lines.

Files: `ghost/core/server/web/members/app.js` and `ghost/core/server/services/members/middleware.js`.

0. The route `/api/send-magic-link` passes through `verifyIntegrityToken` first. A request with no `integrityToken`, or with one that does not validate, is logged ("Request with missing integrity token." or "Request with invalid integrity token.") and, when the setting `verifyRequestIntegrity` is on, refused. Ghost switched that setting on by default on 14 July 2026, in the commit "Improved protection against spam member signups". The commit is in release 6.53.0 and not in 6.52.0.
   The same file hands out the token. The route `/api/integrity-token` has no check in front of it: whoever asks gets one. So the token stops a script that only sends the form, and does not stop one that asks for a token first.

## The request: `sendMagicLink` and `_handleSignup`

File: `ghost/core/server/services/members/members-api/controllers/router-controller.js`.

1. No email in the request: refused. An email that is not shaped like one: refused. This function requires nothing else in the request.
2. A field named `honeypot` that is filled in: the code logs "Honeypot field filled, this is likely a bot" and answers as if the email had been sent. A script that leaves that field empty passes.
3. A site that is invite-only or paid-only refuses the request.
4. An email whose domain is on the site's blocked list is refused.
5. The name is read as `name: req.body.name`. It is taken as sent. No line checks that it is there. The sender's IP address is stored beside it.
6. An email with a link goes to the address. No member exists yet.

## The opened link: `getMemberDataFromMagicLinkToken`

File: `ghost/core/server/services/members/members-api/members-api.js`.

7. The link's token is unpacked with `name = ''`: an empty name when none was sent.
8. If a member with that email exists, this is a sign-in. Otherwise a member is created, with that empty name. Nothing is asked of whoever opened the link. Opening it is the confirmation.
9. The new member's location is looked up from the IP address stored in step 5. That is the address the sign-up request came from, not the address of whoever opened the link.

## What this tells you about your list

- **A missing name is not a fault in your site.** The Name rule lives in the pop-up. A form in your theme, an embedded form on another page, or a script that sends the same request never meets it.
- **Every fake member is there because its link was opened.** The request alone leaves nothing behind (step 6). We did not read who or what opens those links, and Ghost's pages that we read do not say, so we will not guess.
- **The stored location points at the sender.** A name can be left out and an email can be anyone's, but step 9 takes the location from the machine that sent the request. We could not find a Ghost help page that says where the admin shows this field, so check your own members list before you rely on it.
- **Check your version first.** Below 6.53.0 a request with no token is let through (step 0) unless you set `verifyRequestIntegrity` to true in your own configuration. If fake members still arrive on 6.53.0 or later, the sender is fetching a token before each request, and the token is no longer what stands in its way.
- **One filter is yours.** Step 4 is the list at Settings → Membership → Spam filters. Ghost's help page: "Add one domain per line". If the fake addresses share domains, this stops them before any email is sent.
- **On Ghost(Pro), write to support.** The same page says they "proactively monitor and block spam signups automatically ... whenever we spot patterns of abuse across our network".

What we read is the code as it stood on one day. If your Ghost is older, or self-hosted and behind on updates, the steps may differ.

## Sources

- Ghost source, sign-up request: https://github.com/TryGhost/Ghost/blob/main/ghost/core/server/services/members/members-api/controllers/router-controller.js
- Ghost source, opened link: https://github.com/TryGhost/Ghost/blob/main/ghost/core/server/services/members/members-api/members-api.js
- Ghost source, the integrity token: https://github.com/TryGhost/Ghost/blob/main/ghost/core/server/services/members/middleware.js and https://github.com/TryGhost/Ghost/blob/main/ghost/core/server/web/members/app.js
- Ghost commit of 14 July 2026 that switched the check on by default: https://github.com/TryGhost/Ghost/commit/bd15edcd
- Ghost forum, the answer that named the token: https://forum.ghost.org/t/64491
- Ghost help, signup spam protection: https://ghost.org/help/signup-spam-protection/
- Ghost forum, the question and the moderator's answer: https://forum.ghost.org/t/how-do-spam-sign-ups-bypass-the-subscribe-form/64481
