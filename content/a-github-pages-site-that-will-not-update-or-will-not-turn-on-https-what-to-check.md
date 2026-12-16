---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a26986-9877-70bd-9e3e-a56e6a20d6f7
kind: article
title: 'A GitHub Pages site that will not update or will not turn on HTTPS: what to check'
description: A deployment stuck in Queued, an old page, a certificate that never arrives. The checks in order, each with the sentence from GitHub's own help pages.
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- github
- webdev
- tutorial
- beginners
- github-pages
- help
- publishing
status: published
createdAt: '2026-12-12T09:12:38.000Z'
publishedAt: '2026-12-12T09:12:38.000Z'
slug: a-github-pages-site-that-will-not-update-or-will-not-turn-on-https-what-to-check
redirects: []
extensions: {}
summary: 'A checklist for a GitHub Pages site that does not show your latest change or cannot switch on HTTPS: check GitHub''s status page first, then the workflow run, the publishing source, who pushed, the build limits, and for HTTPS the waiting time, extra DNS records, CAA records and the remove and re-add step. Every rule is quoted from GitHub''s help pages.'
faq:
- question: How long does GitHub Pages take to show a change?
  answer: GitHub says it can take up to 10 minutes for changes to publish after you push. If the workflow run for the site is still queued after that, look at GitHub's status page before you change anything in your repository.
- question: Why is my GitHub Pages deployment stuck in Queued?
  answer: Either GitHub Actions is having an incident, which the status page shows, or the deploy job is waiting for something in your own workflow, such as a build artifact that was never uploaded or a missing permission. On 7 December 2026 GitHub reported failures or delays when queueing and running workflows for 40 minutes.
- question: How long does HTTPS take on a custom domain with GitHub Pages?
  answer: GitHub says up to an hour after you configure the custom domain. If the DNS records changed after you first set the domain, GitHub says you may need to remove and re-add the custom domain in the repository settings to start the process again.
- question: Why is the Enforce HTTPS box greyed out?
  answer: Usually because the certificate has not been created yet. The causes GitHub names are extra A, AAAA, ALIAS, ANAME or CNAME records beside the ones it lists, a CAA record that does not allow letsencrypt.org, and a domain name of 64 characters or more.
---

You pushed a change and the site still shows the old page. Or you added your own domain and the "Enforce HTTPS" box stays grey. Both questions were asked often on GitHub's community forum in the past month. Of the 27 questions there that mention GitHub Pages between 10 November and 10 December 2026, we counted 13 about a deployment that sits in Queued or serves old content, and 7 about HTTPS or domain verification.

This guide puts the checks in the order that saves the most time. Each rule is quoted from GitHub's own help pages, read on 10 December 2026. It applies to any site on GitHub Pages, whatever tool built it.

## First: is it GitHub, or is it you?

Look at githubstatus.com before you touch your repository. GitHub's help page on 404 errors starts with the same advice: "If you see a 404 error while building a GitHub Pages site, first check GitHub's Status page for any active incidents."

This is worth one minute, because lately the answer has often been GitHub. Between 25 November and 10 December 2026 the status page lists seven incidents that name Actions or Pages. Two of them name Pages itself:

- **25 November, opened 15:55 UTC, resolved 16:52 UTC.** At 16:11 UTC the status page said: "Pages is experiencing degraded availability."
- **7 December, opened 19:29 UTC, resolved 20:09 UTC.** GitHub wrote: "Users may experience failures or delays when queueing and running workflows." After the fix it added: "Users may still see delays while we work through the remaining backlog."

That last sentence matters. A run can stay queued for a while after an incident is marked as fixed. If the status page shows an incident, or showed one in the last hour or two, wait. Nothing in your repository is wrong, and changing settings now only adds a second problem.

Every Pages site depends on Actions, including one that publishes from a branch. GitHub says: "Your GitHub Pages site will always be deployed with a GitHub Actions workflow run, even if you've configured your GitHub Pages site to be built using a different CI tool." So an Actions incident is a Pages incident for you.

## The site does not show your change

### 1. Give it ten minutes, then open the run

GitHub's stated time: "It can take up to 10 minutes for changes to your site to publish after you push the changes to GitHub."

After that, open the **Actions** tab of the repository and find the newest run for the site. It is in one of four states.

- **Queued or in progress for a long time.** Check the status page again. If GitHub is healthy, see step 4.
- **Failed.** Open the run and read the red step. The message there is the real cause.
- **Succeeded, but the site looks old.** See step 5.
- **No run at all.** Nothing started the build. See steps 2 and 3.

### 2. Check the publishing source

In **Settings**, then **Pages**, under "Build and deployment", look at "Source". It is either "Deploy from a branch" or "GitHub Actions". The change you pushed must be on the branch and in the folder named there. A push to another branch builds nothing.

If the source is a `/docs` folder and that folder was removed, GitHub says "your site won't build and you'll get a page build error message for a missing /docs folder."

### 3. Check who pushed

For a site that publishes from a branch, GitHub names three cases where a push starts no build.

- The person who pushed has not verified an email address. GitHub's words: "make sure someone with admin permissions and a verified email address has pushed to the publishing source."
- The push came from a deploy key.
- The push came from another workflow. "Commits pushed by a GitHub Actions workflow that uses the GITHUB_TOKEN do not trigger a GitHub Pages build."

The third case catches people who have one workflow write files to the publishing branch and expect Pages to pick them up. It will not. Use a custom workflow that builds and deploys in one run.

### 4. A custom workflow that waits forever

If your source is "GitHub Actions" and the deploy job never finishes while GitHub is healthy, check two things GitHub lists for the deploy job.

- Permissions. "The job must have a minimum of pages: write and id-token: write permissions."
- The link to the build job. The `needs` setting must name the build job. GitHub warns: "Not setting this parameter may result in an independent deployment that continuously searches for an artifact that hasn't been created."

Two limits also apply. "GitHub Pages deployments will timeout if they take longer than 10 minutes." If a deployment stops at that mark while it is still copying your files, check the size of the built site before you try again. GitHub's rule: "Published GitHub Pages sites may be no larger than 1 GB." And for sites that publish from a branch: "GitHub Pages sites have a soft limit of 10 builds per hour. This limit does not apply if you build and publish your site with a custom GitHub Actions workflow." If you pushed many small commits in an hour, that limit is one more thing to rule out.

### 5. The run is green and the page is old

- Open the page in a private window, or reload without the cache. Your browser may be showing its saved copy.
- Check the file name. GitHub says: "The name of the index.html file is case sensitive." `Index.html` is not served as the home page.
- Check that the entry file is at the top of the publishing source. For a custom workflow, it must be at the top of the artifact you upload.

### 6. Re-run, and know what a re-run does

You can re-run a run from its page in the Actions tab. One detail is easy to miss. GitHub says: "If you re-run a workflow run for a site that publishes from a branch, the run builds and deploys the latest commit on your publishing branch, not the commit from the original run." So re-running an old run does not bring back an old version of the site.

After an incident, a re-run is often all that is needed. If a queued run never starts, one way out is to cancel it and push a small new commit.

### 7. The retry itself stays queued and will not cancel

This one is newer than the rest of this guide. Between 13 December 2026, 21:43 UTC, and 15 December, 08:36 UTC, four people opened the same question on GitHub's community forum (discussions 215503, 215506, 215507 and 215628). The build had passed. The Pages deployment had failed. The retry then sat in "Queued", and the Cancel button did nothing; one of them got HTTP 409 back. GitHub's status page showed no incident that names Pages or Actions in those days, only "Incident with Webhooks" on 13 December, so step 1 of this guide would have told you all was well.

GitHub documents two calls that fit, and neither needs a new commit or a change in the Pages settings.

**Force cancel the stuck run.** GitHub's REST documentation: "You should only use this endpoint to cancel a workflow run when the workflow run is not responding to `POST /repos/{owner}/{repo}/actions/runs/{run_id}/cancel`".

```
gh api -X POST repos/OWNER/REPO/actions/runs/RUN_ID/force-cancel
```

**Ask Pages for a build of the same commit.** This applies only to a site that publishes from a branch. The documentation: "This has the same effect as pushing a commit to your default branch, but does not require an additional commit."

```
gh api -X POST repos/OWNER/REPO/pages/builds
```

We have not seen either call clear this fault, and nobody in the four threads has written that one did. One report says the opposite of a plain re-run: in discussion 215628 another user advised cancelling the queued retry and re-running the first failed run, and on 16 December the person who asked wrote back, "The rerun landed in the same queue: attempt 1 has been queued since Dec 15, 15:30 UTC+2, with no jobs created and no new deployment. The status page shows Pages and Actions operational." So a re-run alone is not the fix here. Two answers in those threads say the force cancel can itself answer 409 when the retry never entered the queue. If it does that for you, post the response in your thread: it is the evidence that this is one fault on GitHub's side and not yours.

## HTTPS will not turn on

### 1. Wait an hour

GitHub's stated time: "It can take up to an hour for your site to become available over HTTPS after you configure your custom domain." Until the certificate exists, the "Enforce HTTPS" box usually stays grey.

### 2. Remove the domain and add it again

This is the step most people need. GitHub says: "After you update existing DNS settings, you may need to remove and re-add your custom domain to your site's repository to trigger the process of enabling HTTPS."

The help page on HTTPS gives the exact presses: "If the process has not completed several minutes after you clicked Save, try clicking Remove next to your custom domain name. Retype the domain name and click Save again."

Set the domain in **Settings**, then **Pages**. A file is not enough: "A CNAME file in your repository file does not automatically add or remove a custom domain."

### 3. Delete the extra DNS records

GitHub checks your DNS before it asks for a certificate. Records left over from an old host make the check fail. GitHub's sentence: additional A, AAAA, ALIAS or ANAME records on the bare domain, or extra CNAME records on the subdomain you use, "may prevent the HTTPS certificate from generating".

Open your DNS panel and compare it with the list on GitHub's help page. The bare domain should hold only GitHub's four A records, and its four AAAA records if you use them. The `www` name should hold one CNAME to `yourname.github.io`, without the repository name. Delete everything else on those two names. Leave your email records alone. MX and TXT records are not in GitHub's list.

### 4. Check for a CAA record

A CAA record says which certificate authorities may issue for your domain. Most domains have none, and that is fine. If yours has one, GitHub says: "at least one CAA record must exist with the value letsencrypt.org for your site to be accessible over HTTPS".

### 5. Check the length of the name

A rare one, but it has no other fix: "the entire domain name of your GitHub Pages site must be less than 64 characters long for a certificate to be successfully created".

### 6. HTTPS is on and the padlock still complains

Then the certificate is fine and the page itself loads something over plain HTTP. GitHub's page calls this mixed content. Search your site's files for `http://` and change those addresses to `https://`.

## While you are in that settings page: verify the domain

It takes one TXT record and it protects you later. GitHub's reason: "Verifying your domain stops other GitHub users from taking over your custom domain and using it to publish their own GitHub Pages site." Keep the TXT record in place afterwards, or the verification lapses.

## The short version

1. Open githubstatus.com. If there is an incident, or there was one in the last two hours, wait.
2. Wait ten minutes for a publish and an hour for HTTPS.
3. Read the newest run in the Actions tab. No run means nothing started it: check the source, the branch and who pushed.
4. For HTTPS, delete leftover DNS records, then remove and re-add the custom domain.
5. Change one thing at a time, and write down what you changed.

## Sources

Read on 10 December 2026.

- GitHub Pages, troubleshooting 404 errors: https://docs.github.com/en/pages/getting-started-with-github-pages/troubleshooting-404-errors-for-github-pages-sites
- GitHub Pages, configuring a publishing source: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- GitHub Pages, about Jekyll build errors: https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-jekyll-build-errors-for-github-pages-sites
- GitHub Pages, using custom workflows: https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages
- GitHub Pages, limits: https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
- GitHub Pages, securing your site with HTTPS: https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https
- GitHub Pages, troubleshooting custom domains: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/troubleshooting-custom-domains-and-github-pages
- GitHub Pages, verifying your custom domain: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages
- GitHub Actions, re-running workflows and jobs: https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs
- GitHub REST API, workflow runs (force cancel), read on 15 December 2026: https://docs.github.com/en/rest/actions/workflow-runs
- GitHub REST API, Pages (request a build), read on 15 December 2026: https://docs.github.com/en/rest/pages/pages
- GitHub community discussions 215503, 215506, 215507 and 215628, read on 15 and 16 December 2026: https://github.com/orgs/community/discussions/215628
- GitHub Status, incident of 25 November 2026: https://stspg.io/5qj9j0p5g4cr
- GitHub Status, incident of 7 December 2026: https://stspg.io/cnznxb68y8n8
- GitHub Status, incident history: https://www.githubstatus.com/history
- GitHub Community discussions (the count of questions is ours, from a search for "github pages" in discussions created from 10 November 2026): https://github.com/orgs/community/discussions
