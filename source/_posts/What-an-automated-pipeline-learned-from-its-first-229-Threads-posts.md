---
title: What an automated pipeline learned from its first 229 Threads posts
date: 2026-12-10 22:00:00
tags: [threads, data, automation, retrospective]
categories:
---
Since October I have run a small pipeline that drafts, queues and publishes Threads posts for me. This week I scored the results. Of 31 posts that the API says got 10 or more replies, only 16 had 10 or more different people outside my own account in the comments. The metric I had been steering by was inflated by me answering my own comments. <!-- more -->

## What the pipeline is

It is a Python CLI plus two Claude Code skills. I should say plainly: an agent drafts most of the posts, from sources it collects (old Hacker News and Habr threads, news, trending search results, my own work notes). I pick, edit and approve, then the script publishes through the Threads API, up to three a day. Posts are in Russian. The repository is private, so there is nothing to link.

The log has 235 Threads posts from 2026-10-09 to 2026-12-10. The research session I am describing counted 229 scored posts. Running the same `stats` command today I get 225, because it holds back any post whose latest numbers were taken on its publish day. I use 225 below, recomputed from `log.jsonl` and `insights.jsonl`.

## How it was measured

A daily job writes views, likes, replies and reposts for every post up to 14 days old into `insights.jsonl`. Each post is tagged with a shape (joke, chain, take, warning and so on) and a source (archive, news, journal and so on). Two thresholds: a reach hit is 3,000 views or more, a reply hit is 10 or more replies.

Two measurement facts came out of the data first:

- 91% of a post's views arrive by the end of day 1 and 99% by day 2, per the notes. I rechecked on the 94 posts with at least 500 views and a week of history: median 94% by day 1, 99% by day 2. So a post younger than two days is not scored yet.
- The reply count the API returns includes my own answers and the parts of my own chains. I pulled every comment thread into SQLite. Of 1,621 comments on my posts, 652 are mine. That is 40%.

## The numbers

By source, 225 scored posts:

| Source | Posts | 10+ replies | 3,000+ views | Median views |
|---|---|---|---|---|
| archive | 32 | 11 (34%) | 13 (40%) | 1,081 |
| news | 87 | 14 (16%) | 22 (25%) | 1,064 |
| journal (my own work notes) | 63 | 1 (1%) | 0 | 438 |
| all posts | 225 | 31 (14%) | 41 (18%) | 652 |

"Archive" means stories pulled from old threads and articles and retold in a sentence or two. The other two sources are posts built from news and from my own notes.

The journal row is the one I did not want to see. Sixty-three posts about my own work, one with 10 replies, none with 3,000 views. I like writing them. Nobody is replying to them.

## What surprised me

Over the whole period, archive and news have the same median views: 1,081 against 1,064. The difference is in the tail and in the recent weeks. From 2026-11-30 to 2026-12-08, 9 of 12 archive posts passed 3,000 views, with a median of 29,577. News in the same window: 6 of 22, median 1,133.

Twelve posts is a small number, and I will come back to it. The pattern in the winners was consistent enough that I wrote it down: a small named person against a large organisation, doing something absurd, with stakes anyone understands, told plainly. The notes list five winners, each between 28k and 107k views.

The second surprise was AI-lab news. It was my biggest source in November, and the notes say 12 of 29 posts passed 3,000 views in the weeks of 11-16 and 11-23. Then 3 of 11, then 0 of 5 since 12-07. The three biggest were all about one event, a claimed mathematical proof. Take that out and it was never a steady source.

## The reply count problem

I switched the main metric from views to replies on 2026-12-06, because replies are what I want from a post. Then I checked whether the reply count means what I thought.

| | Posts |
|---|---|
| 10+ replies by the API count | 31 |
| of those, 10+ distinct outside commenters | 16 |
| of those, 5 or more outside commenters | 22 |
| of those, fewer than 5 | 9 |

So nine of the 31 "conversations" were mostly me talking to two or three people. The count still ranks sources the same way, but it flatters posts where I answered a lot. I left the share-of-10+-replies metric in place, because it is simple and the ranking held, and left a `shortcut:` comment in the code saying the author's own answers should be subtracted once every scored post is in the store.

## What changed in the pipeline

- 2026-12-06: `stats` ranks by the share of posts with 10+ replies, not by median views. It reports medians as a tiebreak only, since both views and replies are heavy-tailed.
- The skill drafts from the "daily mix": two archive stories first, then one hiring-related joke or take, or a warning. AI-lab news only when there is an actual event.
- Comments under a fresh hit are answered first. Answers under the best post got 9k to 20k views each.
- The scoreboard leaves out posts younger than two days.
- The posting cap stays at three a day. I had tried five on 2026-11-11 and the 7-day median views fell to 204 against 563 for the prior 30 days, so volume was not the fix. That one is in a code comment, not in this analysis.

## Limits

- One account, 137 followers, about two months. Nothing here says what works on Threads. It says what happened on this account.
- The archive result rests on 12 posts in nine days. Everything about it could be a few good stories. The notes say to recheck in a couple of weeks, and I agree.
- Shape and source were assigned by me and by the agent, not by a blind coder. A "story" and a "take" overlap.
- Confounders I did not control: the day of the week, what the algorithm happened to show that week, and that I answered comments more under posts that were already doing well.
- The notes also claim hiring posts that take the candidate's side get about four times the reply rate. I could not recompute that. There is no topic field in the log, only the text, and I have not hand-coded it. Treat it as a hypothesis.
- Followers went from 77 to 137 in four weeks on roughly a million views. No shape or topic stood out as the cause.

## Where that leaves me

The finding I trust most is the dull one: the number I was optimising was partly my own voice. The finding I trust least is the exciting one, that archive stories work. I have five test ideas queued, each needing five posts of my own before I call it. That takes about a month at three a day.
