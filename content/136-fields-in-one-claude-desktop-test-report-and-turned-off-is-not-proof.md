---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a2bd64-1c6d-7505-bd00-27b717f6261f
kind: article
title: 136 fields in one Claude Desktop test report, and "turned off" is not proof
description: A report with 136 fields is what one offline test of Claude Desktop on Windows produced, according to outside researchers.
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- security
- ai
- discuss
- privacy
status: published
createdAt: '2026-12-28T16:03:04.000Z'
publishedAt: '2026-12-28T16:03:04.000Z'
slug: 136-fields-in-one-claude-desktop-test-report-and-turned-off-is-not-proof
redirects: []
extensions: {}
---

> **Update, 29 December 2026:** Anthropic has now answered most of this. Its help page says the test ran from 15 to 27 December on fewer than 10% of the Free, Pro, Max and Ultra accounts using Claude Desktop, and never on Team or Enterprise. It lists the kinds of data it collected. It says that data is being deleted, except where the law requires keeping it, and that the code is out of the app from version 20.3155.2 on the stable channel. So update the app first. I still miss three things: the full field list, how the accounts were picked, and a word on the keyboard and mouse counts that researchers reported. The page: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude

A report with 136 fields is what one offline test of Claude Desktop on Windows produced, according to outside researchers. What you stand to lose is knowing which details of your computer left it. An Anthropic engineer says the test behind this is now off, and I don't accept that as the end of the matter.

## What the device check is

Claude Desktop is Anthropic's Claude app that you install on your computer. Inside it, researchers found a module. In plain words, it is code that asks your machine questions about itself and puts the answers into a report.

Think of the things a fraud team might want to know. Is this a real PC or a virtual machine? Is traffic going through a proxy? Anthropic says the goal was to catch account farms and people who resell access.

That goal is reasonable. Reselling access is against Anthropic's policy, and any company that sells access to a model has to deal with abuse. The problem is what the method touches on the computer of anyone who gets checked.

## What happened

On December 27, Addy Osmani, who works on Claude Code at Anthropic, confirmed it. In his words, "This was a test on some Claude Desktop accounts to help us catch account farms and people who resell access to Claude". He also wrote: "It didn't read your chats and we've turned off the test." He said Anthropic would share more about how it works if it decides to make this part of its abuse prevention.

The larger numbers come from researchers, not from Anthropic. Their offline Windows run recorded 153 system queries and the 136-field report. The reported checks include hardware and device identifiers, Microsoft Defender and BitLocker status, proxy settings, signs of a virtual machine, and counts of keyboard and mouse actions over five seconds. The reported test did not capture typed characters.

MakeUseOf reports two more things. A remote switch controlled the check, with no user setting to turn it off. The module also remains in the app. Treat both as reports that Anthropic has not confirmed.

## Where I stand

Show proof, not claims. A company that ran this test should now describe it in full.

I also think the big number is easy to misread. An offline run shows what the code can ask for. It does not show what Anthropic received from real users, so 136 fields is not a count of what was taken from you. The reporting does not show that your chats were read either. A fair criticism has to stay inside those limits.

Those limits cut both ways. Outsiders can't settle what was received, so the company that received it has to. These are things Anthropic has not said:

- how many accounts were included
- how those accounts were chosen
- what happened to the data already collected

Anthropic's privacy policy says it receives some device and connection information and uses data to prevent fraud and abuse. It does not specifically describe this experiment. A general line about abuse prevention is a weak answer to a question about one particular module.

I would also separate "off" from "gone". A test that is switched off can still sit on your disk. If a remote switch controls it, as reported, you are relying on whoever holds that switch.

My prediction is specific. By the end of 2027, Anthropic will not have published a field by field record of what this test received. If it does, I'm wrong, and that would be good news.

## Should you treat this as closed?

Not yet. If you use Claude Desktop, or you approve it for a team, do one thing today. Write down which machines run it and what else lives on them, such as source code, production credentials or customer data.

Then send Anthropic your requests in writing. Ask for the list of fields collected from your accounts, the date that data will be deleted, and a statement on whether the module is still in the current app. If your security review can't get those answers, record that as an open risk with an owner. Keep it open until you have proof and not only a statement.

What would Anthropic have to show you before you closed that risk?

Sources:

- https://analyticsindiamag.com/ai-news/anthropic-engineer-admits-company-put-claudes-pc-detective-to-work
- https://cybersecuritynews.com/claude-desktop-device-check/
- https://www.makeuseof.com/claude-desktop-ran-153-hidden-checks-on-pcs-in-a-secret-anthropic-test/
