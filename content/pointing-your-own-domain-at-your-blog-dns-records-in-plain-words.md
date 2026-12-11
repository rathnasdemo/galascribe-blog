---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a262b5-a36f-785e-8f7e-c97508a1aa48
kind: article
title: 'Pointing your own domain at your blog: the DNS records, in plain words'
description: Registrar, DNS host and blog host; A, AAAA and CNAME; www or no www; HTTPS, waiting times, email records and the five usual mistakes. For any blog host.
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- webdev
- beginners
- tutorial
- dns
- domains
- help
- publishing
status: published
createdAt: '2026-12-11T01:26:40.000Z'
publishedAt: '2026-12-11T01:26:40.000Z'
slug: pointing-your-own-domain-at-your-blog-dns-records-in-plain-words
redirects: []
extensions: {}
summary: 'A guide for writers on any blog host: who the registrar, DNS host and blog host are, what A, AAAA and CNAME records do, why a CNAME cannot sit on the bare domain, how HTTPS follows DNS, how long changes take, which email records to copy before a move, and the five most common mistakes with their symptoms.'
faq:
- question: Do I need AAAA records for my blog's domain?
  answer: Only if your blog host publishes them. GitHub Pages says AAAA records can be added for IPv6 and recommends keeping A records alongside them. Copy exactly the set your host lists, and delete AAAA records left over from an old host.
- question: Why can't I put a CNAME on example.com itself?
  answer: A name that has a CNAME may hold no other data (RFC 2181, section 10.1), and the bare domain must also hold its NS and SOA records. Hosts offer ALIAS or ANAME records, CNAME flattening, or fixed A records instead.
- question: How long does a DNS change take?
  answer: It depends on the TTL of the old record and on the host. GitHub Pages says up to 24 hours, Squarespace 24 to 48 hours, and WordPress.com up to 72 hours after a name server change.
- question: Will changing my blog's DNS records break my email?
  answer: Not if the MX, SPF, DKIM and DMARC records stay in place. Email breaks when those records are deleted or are not copied during a move to a new DNS host or registrar.
---

You bought a domain, such as example.com. You have a blog on some host. You want readers to type your domain and land on the blog. This guide works for any host. Where hosts differ, it says which host does what, as a fact you can check on that host's own help page.

## The three parties

Three companies can be involved. Often one company plays two roles.

- **Registrar.** The shop where you bought the name and where you renew it. You change the name servers here.
- **DNS host.** The service that holds the list of records for your domain. By default this is your registrar. You can move it to another service. You add, edit and delete records here.
- **Blog host.** The service that runs your blog. It tells you which records to create. It does not create them for you, unless you hand it control of your DNS.

Most changes in this guide happen at the DNS host. If you are not sure who that is, look at your domain's name servers in your registrar's account. The company named there is your DNS host.

WordPress.com describes two routes. You can connect a domain by editing records, or by changing the name servers so that WordPress.com holds your DNS. In both cases you keep renewing at the registrar.

## A, AAAA and CNAME

A record maps a name to something.

- **A** points a name to an IPv4 address.
- **AAAA** points a name to an IPv6 address (RFC 3596).
- **CNAME** says "this name is an alias of that other name". The visitor follows the alias to wherever the target name points.

The **apex** (also called the root or naked domain) is example.com itself. Many DNS panels show it as the symbol @. **www** is a subdomain: www.example.com.

A CNAME cannot sit at the apex. A name with a CNAME may have no other data (RFC 2181, section 10.1), and the apex must also carry records such as NS and SOA. Hosts and DNS providers work around this in three ways:

1. **ALIAS or ANAME records.** The DNS host looks up the target for you and answers with addresses. GitHub Pages lists ALIAS and ANAME as options for an apex.
2. **CNAME flattening.** Cloudflare's DNS documentation says this lets you use a CNAME at the apex.
3. **Fixed A records.** Your host gives you addresses, and you enter them. GitHub Pages documents this route.

## Do you need AAAA records?

Only if your host asks for them. GitHub Pages says you can add AAAA records for IPv6 support, and that if you do, it highly recommends keeping A records alongside them. So the answer to "should I duplicate every A record with an AAAA?" is: copy exactly the set your host publishes, and no more.

One trap runs the other way. A leftover AAAA record from an old host can send IPv6 visitors to the old server while IPv4 visitors see the new one. WordPress.com tells people leaving it to restore the default records and to delete any AAAA records for the root domain themselves.

## www or no www

Pick one as your main address. Make the other redirect to it. Readers and search engines then see one address.

Some hosts do the redirect for you when both names point at them. GitHub Pages does: if your custom domain is www.example.com and both names are set up, it creates the redirect between them. If your host does not offer this, use a redirect service at your DNS host or registrar.

## HTTPS and certificates

The padlock needs a certificate. Your blog host usually obtains it. A certificate authority such as Let's Encrypt must first confirm that you control the name, and one way it does so is by checking that the name already points at the host (Let's Encrypt, challenge types). That check cannot pass until your records are right and visible to the world.

So HTTPS can lag behind your DNS change. GitHub says a site can take up to an hour to become available over HTTPS.

If it stays stuck after that, two things are worth checking on GitHub Pages, both from its own help pages. Leftover records: GitHub says additional A, AAAA, ALIAS or ANAME records on the bare domain "may prevent the HTTPS certificate from generating", so delete old ones that still point at a former host. And the trigger: after you update existing DNS settings, GitHub says "you may need to remove and re-add your custom domain" in the repository's Pages settings to start the HTTPS process again.

**CAA records** list which certificate authorities may issue for your domain. If you have some, an authority that is not listed is refused. GitHub states that if you use CAA records, at least one must name letsencrypt.org. Check your DNS panel for CAA records you forgot about.

## How long changes take

Every record has a TTL, a time to live in seconds. It tells resolvers how long they may reuse an answer before asking again (RFC 1034). Until the old answer expires, some visitors see the old site and others see the new one.

Hosts quote different waits:

- GitHub Pages: DNS changes can take up to 24 hours.
- Squarespace: 24 to 48 hours.
- WordPress.com: up to 72 hours after a name server change.

A common practice is to lower the TTL on the records you will change a day or two before the move, and to raise it again afterwards.

To see what the world sees, run these in a terminal:

```
dig example.com +noall +answer -t A
dig www.example.com +noall +answer -t CNAME
nslookup example.com
```

GitHub's own page uses dig this way. Windows has no dig, and GitHub points to the PowerShell command `Resolve-DnsName` instead. A web DNS checker that asks from several places works too.

## Moving a domain versus changing its records

These are two different jobs.

- **Changing records** happens at your DNS host. The domain stays where it is. This is all most bloggers need.
- **Transferring the domain** moves the registration to a new registrar. Your records do not always come along. Check the new registrar's record list before you switch name servers.

Email breaks when records go missing. Before any move, copy every one of these:

- **MX** records, which say where your mail is delivered.
- **SPF**, a TXT record that lists the servers allowed to send as you (RFC 7208).
- **DKIM** records, usually TXT or CNAME, which carry your signing keys.
- **DMARC**, a TXT record at _dmarc.example.com.

Squarespace warns in its own steps not to delete MX records while connecting a domain. Pointing a blog at a new host changes only the blog's records. The email records stay as they are.

## The five most common mistakes

1. **An A record and a CNAME on the same name.** A CNAME may not share a name with other records. Symptom: the panel refuses to save, or the old address keeps answering. Delete one.
2. **A leftover parking record.** Your registrar added a record that points at a "coming soon" page. Symptom: some visitors see the parking page. Remove the old A and AAAA records before adding the new ones.
3. **A proxy switched on before the certificate exists.** A proxied record puts another service between the reader and your blog host, and the name no longer points straight at the host. Symptom: certificate errors or a stuck HTTPS setting. If your host's help page says so, switch the proxy off until the certificate has been issued.
4. **"Too many redirects".** Your blog redirects to HTTPS, and a proxy in front of it keeps asking over plain HTTP. Cloudflare documents this for its Flexible encryption mode. Symptom: the browser gives up with a redirect loop. Change the mode as Cloudflare's page describes, or remove one of the redirects.
5. **The old host still answering.** Records changed but you still see the old site. Symptom: you and your friends see different pages. Check for a forgotten AAAA record or a second DNS host still named at the registrar. Then wait out the TTL.

## Checklist

Before:

- Find out who your registrar, DNS host and blog host are.
- Add the domain inside your blog host's settings first. GitHub warns that skipping this can let someone else claim a subdomain.
- Export or screenshot every existing record, especially MX, SPF, DKIM and DMARC.
- Check for CAA records.

Change:

- Remove old A, AAAA and parking records on the names you are changing.
- Add the records your host lists, exactly as written.
- Set the redirect between www and the apex.

After:

- Run dig on the apex and on www.
- Open both in a private browser window.
- Wait for the certificate, then test https:// on both names.
- Send a test email in and out.

## Sources

Read on 10 December 2026.

- RFC 1034, Domain names, concepts and facilities: https://www.rfc-editor.org/rfc/rfc1034
- RFC 2181, Clarifications to the DNS specification, section 10.1: https://www.rfc-editor.org/rfc/rfc2181
- RFC 3596, DNS extensions to support IP version 6: https://www.rfc-editor.org/rfc/rfc3596
- RFC 7208, Sender Policy Framework: https://www.rfc-editor.org/rfc/rfc7208
- RFC 8659, Certification Authority Authorization: https://www.rfc-editor.org/rfc/rfc8659
- Let's Encrypt, challenge types: https://letsencrypt.org/docs/challenge-types/
- GitHub Pages, managing a custom domain: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
- GitHub Pages, troubleshooting custom domains: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/troubleshooting-custom-domains-and-github-pages
- GitHub Pages, securing your site with HTTPS: https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https
- WordPress.com, connect an existing domain: https://wordpress.com/support/domains/connect-existing-domain/
- Squarespace, connecting a third-party domain: https://support.squarespace.com/hc/en-us/articles/205812378-Connecting-a-third-party-domain-to-your-Squarespace-site
- Cloudflare, CNAME flattening: https://developers.cloudflare.com/dns/cname-flattening/
- Cloudflare, ERR_TOO_MANY_REDIRECTS: https://developers.cloudflare.com/ssl/troubleshooting/too-many-redirects/
