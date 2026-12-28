---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a2bd7c-2aae-7beb-9c5f-683d16a04f53
kind: article
title: AI labs limit some kinds of work, a developer says, and one model is not enough
description: If your product depends on work that AI labs limit, you could lose it. I want a business I own, and a product that a lab's usage policy can switch off is not…
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- ai
- discuss
- programming
- opensource
status: published
createdAt: '2026-12-28T16:29:20.000Z'
publishedAt: '2026-12-28T16:29:20.000Z'
slug: ai-labs-limit-some-kinds-of-work-a-developer-says-and-one-model-is-not-enough
redirects: []
extensions: {}
---

If your product depends on work that AI labs limit, you could lose it. I want a business I own, and a product that a lab's usage policy can switch off is not one.

The developer is Josh Strange. In an essay dated December 27, he argues that frontier labs restrict what users can do and call it safety.

## What the essay says

Strange names these areas where he sees the labs holding users back:

- Training models
- Finding bugs
- Building products that compete with the labs

The bug claim is the one I would look at first. He says safeguards can block you from finding or fixing bugs in your own code. That is ordinary engineering work. If a filter cannot tell your repair job from an attack, you pay for that mistake.

He also points to restricted cybersecurity programs, where trusted partners get better models than the public does. So the same company can offer one level of capability to some customers and another level to you. For a small team, that matters. If a competitor is a trusted partner and you are not, you are not building with the same tool. I would want to know who picks the partners, and on what evidence.

Strange calls all of this anti-competitive. He writes that if the labs continue down this path, "open models are our only way out." This is an opinion essay by one person. Treat it as a claim to check, not as a finding.

## Where I stand

Build a business you own, not a job. I would add that you do not fully own it if one supplier can switch off the thing you sell.

I am optimistic about these models. I also do not take "safety" as the end of the discussion. Some limits can protect people. A limit on competing products also protects the company that wrote it. Ask what the evidence is for each rule, and who benefits from it.

The limit on competing products can reach further than it first looks. A product you build to help people work may sit close to something a lab decides to sell later. So I would read that term again each time I add a feature, not only on the day I sign up.

It is tempting to read the essay as a reason to leave the big labs. I don't read it that way. An open model you have only downloaded is not yet a fallback. A fallback is a model that has done your real task, with your real inputs, and produced something you would ship. Until then it is a file and a hope.

I also expect this to last. Before the end of 2027, I expect both Anthropic and OpenAI to still limit using their models to build competing products. If either one drops that limit, I was wrong.

## Should you switch?

Not yet. First find out how exposed you are. It is a small job, and you can start it today.

Pick the one feature your customers pay for. Read the usage terms of the model behind it and mark any rule that your feature, or your next one, comes close to. Then collect a set of real inputs for that feature and run them on a second model, open weights included.

Write down what the second model got wrong, what it would cost you to run, and what you would have to change in your code to point at it.

If the answers are small, you have a fallback and you can keep using whichever model does the job best. If they are large, you have learned that part of your business sits on someone else's permission. That is worth knowing while the main model still says yes.

I would keep the best tool and refuse to let it be the only one. If your main model refused your core request tomorrow, what would you still be able to sell?

Sources:

- https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/
