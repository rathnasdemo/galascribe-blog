---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a2bd94-4fad-7482-9b81-33980776a6a4
kind: article
title: Gemini Carbon and Neon get encryption safeguards, with no appeal described
description: Two Gemini models, Carbon and Neon, are getting safeguards against breaking widely used encryption. If you do security work, you may lose help you had a right…
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- ai
- security
- discuss
status: published
createdAt: '2026-12-28T16:55:43.000Z'
publishedAt: '2026-12-28T16:55:43.000Z'
slug: gemini-carbon-and-neon-get-encryption-safeguards-with-no-appeal-described
redirects: []
extensions: {}
---

> **Update, 29 December 2026:** I left something out. The same Google post links to its Fairwind Program, where approved security teams, vendors and research labs can ask for access to Gemini models made for defense. So part of what I predict below, a way to request access, already exists for some defenders. Two things still stand. Fairwind’s page does not mention cryptography or refusals, so I cannot tell whether its members get past this block. And I found no way for anyone else to report or appeal a wrong refusal. The program: https://deepmind.google/fairwind-program/

Two Gemini models, Carbon and Neon, are getting safeguards against breaking widely used encryption. If you do security work, you may lose help you had a right to ask for, and I think that is acceptable only when you can appeal a wrong refusal.

## What the safeguards are for

Most of what you do online leans on cryptography. It keeps messages private. Cryptanalysis is the study of how to break those protections. It is how weak designs get found, and it is also how an attacker would get in.

Gemini is Google's AI model. Google says the new safeguards are "intended to prevent using Gemini to break widely used cryptographic schemes". The company also describes limits on work that weakens the hard math problems those schemes depend on. It is updating its prohibited use policy to say that reducing the security of widely used cryptography is not allowed.

If the math behind a popular scheme fails, the damage does not stay with one company. Everyone who relies on that scheme has the same problem at once. I understand why a model maker would not want its tool to be the thing that gets there.

## What still works, and what may not

The safeguards are rolling out on Carbon and Neon. Google says these kinds of work remain supported:

- porting code to post-quantum cryptography, the kind designed to resist quantum computers
- textbook study of cryptography and cryptanalysis
- generating and checking mathematical proofs

That list matters. If you read the news as "Gemini will no longer touch cryptography", you read too much into it. Moving code to newer algorithms is some of the most useful security work ahead, and Google says Gemini will still help with it.

The catch is in Google's own words. The safeguards "can occasionally result in unnecessary refusals". Google says it is refining them to reduce false positives. Its post describes no appeal process and no exemption program for researchers who get blocked.

## Where I stand

I try to talk about AI with both columns filled in: what it gives and what it takes. Here it may give the public some protection. It may take a useful tool away from a defender in the middle of a legitimate job.

Defenders test by attacking. You look for the weak point before someone else finds it. From inside one chat window, that request can look much like the hostile one. So I do not expect any filter to sort them perfectly, and Google does not claim that its safeguards do.

That is why an appeal matters to me more than the block itself. A promise to refine the filter helps the next person. It gives the blocked person nothing to do today. An appeal route would let a researcher explain the context and get an answer. It would also show Google where the filter is wrong, using real cases.

My prediction is that Google will publish some way to report a wrong refusal or request access before the end of 2027. If that date passes without one, I was wrong, and the refinement promise will deserve much less trust.

## Should you switch?

Not yet. An admitted risk of unnecessary refusals is not enough reason to move your whole workflow. It is enough reason to test it. Pick a few tasks from your real security work, such as a library review, a migration step and a question about a known attack from a textbook. Run them on the model you use. Write down what it refuses and how it words the refusal.

Then decide what you will do when it says no. That could be a vetted library, a reference book, a colleague or a second tool. Do this before a deadline, when a refusal costs you a few minutes instead of a release. Keep the examples too. If an appeal route appears, you will have something concrete to send.

I am fine with a careful tool. I am not fine with a careful tool that cannot be told it was wrong.

What did you do the last time an AI model refused a security task that you could defend as legitimate?

Sources:

- https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
