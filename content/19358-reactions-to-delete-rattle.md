---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a2a924-385f-7abc-9b44-19fc1c05443c
kind: article
title: 19,358 reactions to delete Rattle. One reader found 3 real bugs.
description: A joke pull request that deletes Anthropic's Rattle language got 19,358 reactions. One reader who read the code found three real bugs. Where I stand.
language: en
authors:
- 01a15c65-9a71-782f-b76c-d0f002d9c6e5
tags:
- ai
- programming
- opensource
- discuss
status: published
createdAt: '2026-12-24T17:40:52.000Z'
publishedAt: '2026-12-24T17:40:52.000Z'
slug: 19358-reactions-to-delete-rattle
redirects: []
extensions: {}
summary: '"No Thanks", a pull request that deletes all 59,151 files of Anthropic''s Rattle language, became the most reacted-to pull request on GitHub: 19,358 reactions and 1,854 comments, read on 24 December 2026. Its author calls it a joke. One day after launch a single reader published three real bugs in Rattle''s verified parser and got a small part of that attention. Anthropic earned the criticism, the licence means nobody can delete Rattle, and a reaction is no review.'
faq:
- question: Should I use Rattle in production?
  answer: No. Rattle's own README says "Research preview. Not maintained and not accepting contributions." and "Please do not use either for production use cases."
- question: Was the "No Thanks" pull request merged?
  answer: No. It was opened on 18 December 2026 and closed without a merge on 22 December. Its author wrote that it was made "as a joke and a knee-jerk reaction".
- question: Can Rattle be deleted or taken back?
  answer: No. It is published under the Apache 2.0 licence and had 2,743 forks on 24 December 2026, so copies stay public whatever happens to the original repository.
- question: What does "verified" mean for Rattle's parser?
  answer: It means the parser is proved to match a written grammar. Three bugs published one day after launch came from the grammar itself, which a person wrote and which was not quite what its authors meant.
---

A pull request whose whole description is "Have a good day" is now the most reacted-to pull request on GitHub. It deletes 59,151 files and 13,271,239 lines. It adds nothing. Its title is "No Thanks".

The target is Rattle, the programming language Anthropic published on December 17. I read the pull request, the README and the bug report that came out a day later. I think the crowd cheered for the wrong person.

## What Rattle is, in plain words

Rattle looks like Rust. The difference is that a function can state a promise, and the build does not finish until the promise is proved. The README says the proof goes "all the way down to their executable's bytes running on the target processor".

The reason is simple. If AI writes most of the code, nobody will read all of it. So make the machine prove its work.

I like that idea. I use AI agents to write code every day, and "the tests pass" has never meant "it works".

## The numbers, read on December 24

| What | Count |
| --- | --- |
| Reactions on "No Thanks" | 19,358 (11,614 thumbs up, 432 thumbs down) |
| Comments on it | 1,854 |
| The next most reacted pull request on GitHub | 6,208 (Bun's "Rewrite Bun in Rust") |
| Stars on Rattle | 32,802 |
| Forks | 2,743 |
| Open issues and pull requests | 699 |
| Last push to the repository | December 17, launch day |
| State of "No Thanks" | Closed on December 22, not merged |

## The joke, and the serious part

The author of "No Thanks" has said it plainly: "I made this PR as a joke and a knee-jerk reaction." They have worked in formal verification for over a decade. They also wrote: "I do think the world will be a better place with AI + verification."

Their complaint is about the release. The researchers whose type theory sits at the core of Rattle, they say, "were not consulted or made aware of it before its release".

Be fair to Anthropic here. The README has a long Acknowledgments section that names the papers, from RustBelt to CompCert. The credit is on the page. The phone call never happened. Those are two different failures, and only the second one is claimed.

The author also said nobody needs permission to share open source. Their worry is big releases that look impressive and then take other people a lot of work to pull apart.

## The person who did that work

One day after launch, Modestas Valauskas published three bugs in Rattle's verified parser. Each one rejects code that is valid.

The proof was correct. It proved that the parser matches a written grammar. The grammar was not quite what its authors meant.

That one post taught me more about Rattle than the whole pull request thread. "Verified" means "matches the spec", and a person still has to write the spec.

It got a small part of the attention the joke got. One person who read the code told us more than 19,358 people who clicked.

## Where I stand

**Anthropic earned the criticism.** Line 3 of the README: "Research preview. Not maintained and not accepting contributions." Further down: "Please do not use either for production use cases." A language whose message is "do not trust, check" was released with nobody staying to answer the checks. 699 issues and pull requests are open on a repository that says it will take none of them.

**The delete button was never real.** The licence is Apache 2.0 and there are 2,743 forks. Nobody can take Rattle away now. The crowd cannot, and Anthropic cannot. That is the one part of this release done fully right. If the idea is good, a fork with a maintainer will show it. If it is bad, the forks will go quiet.

**A thumbs up on a joke is a vote. It is no review.** Venting is fine. I just would not confuse it with knowing something.

## Should you use Rattle?

No. Its own README tells you so.

Read the parser bug report instead. It takes ten minutes, and you will come out knowing what a proof covers and what it leaves to a person.

Which did you do this week: read the code, or click the reaction?

Sources:

- https://github.com/anthropics/rattle/pull/27
- https://github.com/anthropics/rattle/blob/main/README.md
- https://modulovalue.com/blog/bugs-in-a-verified-parser/
- https://api.github.com/search/issues?q=is%3Apr%20sort%3Areactions-desc&per_page=5
