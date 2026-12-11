---
title: "What 114 closed pull requests had in common"
date: 2026-12-11 22:40:00
tags: [open-source, data, code-review, agents, ai]
categories:
---
Since July I have opened 556 pull requests to open-source projects I do not own, most of them through [an agent pipeline](/case-study/). Maintainers merged 299. They closed 114 without merging, and 143 are still open. I have written a lot about the merged ones. This post is about the 114. I read the closing comment on every one of them and sorted them by reason. The sorting is my own reading of those comments. Only 11 were closed because the code was wrong. <!-- more -->

The case study on this site reports smaller numbers, 87 closed out of 455, because it leaves out projects whose rules restrict AI-assisted contributions. I include them here. Leaving them out of a post about rejections would remove the most instructive ones.

## The count

| Why it was closed | PRs |
|---|---|
| Someone else fixed it first, or it was already fixed | 44 |
| Closed, but the work landed another way | 22 |
| No explanation | 13 |
| Process or scope | 12 |
| The fix was wrong or incomplete | 11 |
| Because it was AI | 7 |
| My own mistake, closed by me | 5 |

## 44: somebody was already there

The largest group is duplicates, in a few forms.

Another contributor's pull request for the same issue was already open. The maintainer closed mine with a link to theirs.

The maintainer fixed it in parallel. One wrote "fxd" with a commit link. Another explained that the fix had landed in last night's build and added: "Next time, I would recommend first posting on the Github issue."

A rewrite made the problem go away. One Go library closed four of my pull requests on the same day, each with the same note: the decoder had been rewritten in the new release and the bug no longer existed.

And once the duplicate was my own. I opened two pull requests for the same issue in the same repository on the same day.

An issue with no assignee and no "I'm working on this" comment looked unclaimed to me. It was not. The claim was somewhere else: a linked pull request, a branch, a maintainer's habit of fixing reports within the day. 36 of these 44 were opened before the end of September.

## 22: closed is not always rejected

In 22 cases the pull request was closed and the change went in anyway.

One database project carries outside commits into its own pull request, runs its validation there, and closes the original: "Your original commits and authorship are preserved in the replacement PR." That happened five times. Another project merges into an internal repository first, and a bot closes the public pull request when the change syncs back. Others cherry-picked the commit into a release branch, or built a larger fix on top of mine and kept me as author or co-author of the part I wrote.

GitHub shows all of these as closed. I count them as closed too, because the merge rate in the case study is what GitHub reports and I do not want to adjust it by hand in my favour.

## 11: the fix was wrong

These are the ones I learned from.

- I moved an internal branch out of `refs/heads/` to fix a push error. The branch was there on purpose, so that it shows up in the remote's web UI.
- I made a SQL engine reject aggregates nested in aggregates. MySQL allows `MAX(ANY_VALUE(...))`, so my fix was stricter than the database it emulates.
- I made email login case-insensitive. A commenter showed that two old accounts whose emails differ only by case would now collide, and one owner would be locked out.
- I fixed minified error class names and dropped a sentence from the error message while doing it.
- I disabled ignore rules when copying a project, which fixed the report and would also have copied every `target/` directory.
- I added a transaction example that looked right and could not be signed. The maintainer ran it on a device emulator. I had not.

Every one of these had a test that failed before and passed after. The test showed that the reported symptom was gone. It could not show that the behaviour was right for cases the issue did not mention, because knowing those cases means knowing why the code was written the way it was. A maintainer knows that. A newcomer with a green test does not.

## 12: process and scope

Two pull requests to projects of the same company got the same answer: propose the solution in the issue first, and wait for a maintainer to ask for a pull request. One project requires an issue to be reserved for you. One wanted its template and a different target branch. One replied with nothing but a link to `CONTRIBUTING.md`.

All of it was written down. The pipeline's gate now reads a project's contribution rules before any work starts, and five of these twelve are from after that change, so the gate has not closed this gap.

A few were plain scope. "We've decided to tackle some other work first." "I'd rather do this myself." A new dependency nobody wanted.

## 7: because it was AI

Seven were closed for being AI-assisted, and the maintainers said so:

> CLOSED due to LLM usage while it's clearly not needed

> I'm not interested in LLM contributions.

> Please redirect your LLM slop elsewhere

> I'm only able to spend time reviewing PRs by people who are engaged in the codebase beyond a single AI-created PR.

> We can't trust the output of an LLM. Can you explain to me how did you generate this list please?

All seven were opened before 30 September. Since the gate started reading contribution rules and skipping projects that restrict AI, none of the 26 closures has given AI as the reason. Several of the fixes were for real crashes. That does not change the answer. Whether to spend review time on a stranger's machine-assisted patch is the maintainer's decision.

## 13: no explanation, and 5 of my own

Thirteen were closed without a word from a person, four of them by an automation account. I do not know why.

Five I closed myself: a branch opened against a stale base, a duplicate of someone's pull request that I noticed late, a branch whose history I broke so that the pull request could not be reopened.

## The 143 that are still open

Half of the open pull requests are more than 84 days old, and 97 are older than 60 days. 71 have no comment and no review of any kind.

In [the time-to-merge data](/post/Time-to-merge-for-247-pull-requests-in-149-repositories/), 8% of merges came after more than a month, so some of these will still land. Most of the ones from August will not. An unanswered pull request is not free for the project either. It sits in the list that the maintainer sees every day.

## Before and after

On 30 September the pipeline got a strict gate in front of it. The split looks like this:

| Opened | PRs | Merged | Closed | Open | Closed, of those decided |
|---|---|---|---|---|---|
| Before 30 Sep | 364 | 185 | 88 | 91 | 32% |
| From 30 Sep | 192 | 114 | 26 | 52 | 19% |

Duplicates went from 36 to 8. Closures for AI went from 7 to 0. Wrong fixes went from 8 to 3, which is roughly in proportion to the volume, so the gate did not make the code better. It made the choice of what to work on better.

## What they had in common

Eleven of 114 were closed because of the code. Most of the rest were closed because of something I could have known before writing any: that someone was already working on it, how the project takes contributions, or whether it wants this kind of contribution at all.

None of that is in the diff. It is in the issue thread, the list of open pull requests, the contributing guide and the maintainer's last ten closing comments. The agent can write the patch in fifteen minutes. The reading that should come before it is slower, and it is where most of these 114 were lost.
