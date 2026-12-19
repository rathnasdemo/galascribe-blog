---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a17138-2dcb-795f-be5b-0e20705a4455
kind: article
title: Running on free tiers on purpose, and where we pay
description: Creator sites cost us nothing to serve, and our paid core of a host,
  a database, storage and a registry was estimated at about $49 a month.
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- hosting
- costs
- github
- cloudflare
status: published
createdAt: '2026-10-25T04:01:09.000Z'
publishedAt: '2026-12-19T08:02:07.686Z'
slug: running-on-free-tiers-on-purpose
redirects: []
listen:
  audio: assets/listen/running-on-free-tiers-on-purpose.mp3
  durationSeconds: 404
  format: conversation
summary: 'Galascribe serves every creator site from GitHub Pages and the App from
  Cloudflare Pages, so readers never touch our servers or bill. Paid compute is one
  DigitalOcean Droplet, a managed PostgreSQL database, storage and a registry, planned
  at about $49 a month on 2026-09-09. The free tiers cost us too: GitHub Actions minutes
  ran out, so we deploy from a workstation.'
faq:
- question: How does Galascribe keep reader costs at zero?
  answer: Every creator's site is served by GitHub Pages from a repository the creator
    owns. We do not serve their HTML, so page views, bandwidth and caching never reach
    our servers or our bill. The build runs as a workflow in the creator's own repository,
    under their GitHub account.
- question: What does Galascribe pay for?
  answer: One DigitalOcean Droplet runs the API, with the background worker in the
    same process since 2026-09-30. There is one single-node managed PostgreSQL database,
    object storage for backups and exports, a container registry and Google Workspace
    for mail. The 2026-09-09 estimate was about $49 a month, a planning figure and
    not an invoice.
- question: What happens to published Galascribe sites if the API is down?
  answer: Every published page still loads, because the decision record requires that
    published author sites stay readable when the control plane is down. The exception
    is likes and comments, which need our API. The article loads as before and its
    reaction section says responses are unavailable.
- question: Why did Galascribe stop using GitHub Actions for private repositories?
  answer: One push to the API repository cost 15 to 20 minutes, and GitHub's free
    plan gave an account's private repositories 2,000 minutes a month; its billing
    page, read again on 2026-12-05, states the same allowance as $12 of included compute
    a month, which at its standard Linux rate of $0.006 a minute is 2,000 minutes.
    By 2026-09-27 GitHub declined to start jobs. We now deploy from the workstation,
    with guards, and push private commits with skip actions.
- question: What are the limits of GitHub Pages for creators?
  answer: As read on 2026-10-24 and again on 2026-12-05, GitHub documents a published
    site of no more than 1 GB, a soft bandwidth limit of 100 GB a month and a 10-minute
    deployment timeout. On GitHub Free the repository must be public. We measured
    a cache max-age of 600 seconds, so we poll for about eleven minutes to verify
    a publish.
extensions: {}
---

Fifteen to twenty minutes: that is what one push to the main branch of our API repository used to cost in GitHub Actions. The quality gate, the release gate, the image build, the vulnerability scan and the deploy all ran. A pull request cost about eight. GitHub's free plan gave an account's private repositories 2,000 minutes a month between them, which is 100 to 133 pushes, or three to four a day, with nothing left for pull requests. (GitHub's billing page, read again on 2026-12-05, states the free plan's allowance as $12 of included compute a month; at its standard Linux rate of $0.006 a minute that is the same 2,000 minutes. Runs in public repositories, for GitHub Pages and for Dependabot stay free.) By 2026-09-27 we had none. GitHub declined to start jobs on our private repositories until the account's spending limit was raised.

That ceiling is the limit of the free plan, and we answered it on purpose by moving the deploy to a workstation, described below. The rest of the stack was a deliberate split, decided on 2026-09-09: free hosting wherever it can carry the load, paid compute where it cannot, and nothing in a reader's path that depends on our servers. Here is what that looks like in practice, including the parts that are not free.

## What is free, and what free means here

Every creator's site is served by GitHub Pages from a repository the creator owns. We do not serve their HTML, so a reader's page view, the bandwidth and the caching never reach our servers or our bill. The build runs as a workflow in the creator's own repository, so it runs under their GitHub account, not ours. For a creator, Pages costs nothing on a free GitHub account as long as the repository is public.

Our App is a set of static files on Cloudflare Pages. The decision record for the hosting layout lists what the Cloudflare free plan supplies: DNS for our domain, proxying and TLS for the API, the managed firewall rule set available on that plan, the redirect from the bare domain to the App, and static hosting. It also names what we do not depend on: load balancing, Argo, Access and the other paid products.

Our packages (the schemas, the renderer, the themes and the publishing toolchain) live in public repositories, which do not draw on that allowance, so their checks and npm releases cost us none of them.

The part of the product that a creator's readers touch should cost us nothing per reader, and the decision record states the requirement: published author sites must stay readable when our control plane is down. We think that is the right constraint for a creator product. Your archive is files in your repository, served by a host we do not run, so reading it does not depend on our servers or on our bill being paid.

## What we pay for

The control plane is not free. One DigitalOcean Droplet runs the API, and since 2026-09-30 the background worker runs inside the same process. One single-node managed PostgreSQL database sits in the same region. There is object storage for backups and encrypted exports, a container registry, and a Google Workspace for our mail. We put backups with a different provider from the one that fronts the API on purpose, so a provider-level incident does not take both.

The decision record from 2026-09-09 carries an estimate of the launch bill, written to size the decision and meant to be checked against the providers' pricing before the first invoice: about $24 a month for the Droplet, $15 for the database, $5 for object storage, $5 for the registry and nothing for Cloudflare, roughly $49 in all. It excludes bandwidth overage, snapshot storage, backup retention beyond the included window and any paid Cloudflare product, and it does not include the Workspace. It is a planning figure from 2026-09-09, not an invoice.

When the API is down, every published page still loads, by the rule above. The one exception is the thing that needs us, which is likes and comments. In that case the article loads as before and its reaction section says responses are unavailable.

## Where the free tiers set limits

- **GitHub Pages.** Its limits become our creators' limits. GitHub's documentation, read on 2026-10-24 and again on 2026-12-05, gives a published site no more than 1 GB, a soft bandwidth limit of 100 GB a month and a 10-minute deployment timeout, which is what we had recorded in August 2026. Its cache is a limit too. On 2026-10-22 we measured `max-age=600`, and neither a unique query string nor a no-cache request header got past it, so we verify that a publish is live by polling for up to about eleven minutes and never trust a single read. GitHub's documentation also says that on GitHub Free the repository must be public, and that a Pages site is publicly available on the internet even if its repository is private.
- **Cloudflare in front of the API.** Its protection refuses GitHub-hosted runners, so the deploy's canary check of the API was designed to run from the host itself.

The third limit is the one that changed how we work. On 2026-09-27 we moved every repository to main, stopped opening pull requests, and began deploying from the workstation. Since 2026-10-06 each commit pushed to a private repository ends with `[skip actions]`, and any run a push still starts is cancelled, because a run in progress also blocks the local deploy script. Gates run on the workstation from clean clones. By 2026-10-18 our notes counted 296 recorded deploys. The public repositories still release through Actions, which we accepted because their minutes are free.

A workstation is now our deploy server. We replaced the automation with guards. The deploy script refuses to run when any of the three private checkouts has uncommitted changes or is ahead of its remote, it runs the full test gate for any commit that has no recorded gate, and it stops if a GitHub run is active.

## Before you pick a free tier

Write down the unit the limit is counted in, price your routine action in that unit, and multiply by how often you really do it. We had not done that sum. The unit was minutes, the action was a push, the price was 15 to 20 of 2,000, and the answer was three or four pushes a day.

To set up a site of your own, the start flow is at [app.galascribe.com](https://app.galascribe.com/)
