---
title: "83 pull requests in twelve years, then 298 in one"
date: 2026-12-10 20:30:00
tags: [open-source, career, data, retrospective]
categories:
---
My CV links to a GitHub search: every merged pull request I have authored in repositories I have no stake in. It shows about 380. I had never looked at how that number is spread over time, so I counted. From 2014 to 2025 there are 83. In 2026 there are 298, and 147 of those were opened in one month. The same count, split by language, also says something my CV does not: for most of the years I was employed as an iOS developer, Swift was not what I contributed in public. <!-- more -->

## The count

The search excludes my own account and every organisation I have worked in or run, so what is left is other people's projects. By the year each pull request was opened:

| Year | Merged PRs | Mostly |
|---|---|---|
| 2014 | 4 | |
| 2015 | 25 | PHP |
| 2016 | 6 | mixed |
| 2017 | 6 | Go |
| 2018 | 13 | Scala, PHP |
| 2019 | 8 | Swift |
| 2020 | 9 | TypeScript |
| 2021 | 4 | mixed |
| 2022 | 0 | |
| 2023 | 3 | mixed |
| 2024 | 2 | docs |
| 2025 | 3 | PHP |
| 2026 | 298 | Go, TypeScript, Python, Rust |

Two things in that table surprised me. The first is the shape. The second is the right-hand column.

## Eleven years of an iOS developer who contributed PHP

I have been paid to write iOS apps since February 2015. Of the 79 pull requests from 2015 through 2025, the languages of the repositories were:

| Language | PRs |
|---|---|
| PHP | 31 |
| Swift, Objective-C | 12 |
| TypeScript, JavaScript | 9 |
| Go | 5 |
| CSS | 6 |
| Scala | 4 |
| everything else, and docs | 12 |

PHP is first by a wide margin, and almost all of it is one year. In 2015, my first year as an iOS developer, 22 of my 25 merged pull requests were PHP, and 17 of those went to LiveStreet, a Russian blogging engine written in PHP. I had a new job title and was still fixing validators and RSS feeds in the language I already knew.

The Swift is there, and it is thin: about one pull request a year. A compatibility update in 2015, [a Swift 3 migration](/post/Migrating-strangers-apps-across-Swift-versions/) in 2016, a small text fix in a Bitcoin wallet in 2017, a licence file in 2018. Only 2019 looks like an iOS developer's year, with five.

In between are the side interests: Go in 2017, [a Scala bot](/post/Porting-a-GitLab-merge-bot-from-API-v3-to-v4/) in 2018, TypeScript for [Telegram bots](/post/A-Telegram-dice-bot-that-pays-from-a-blockchain/) in 2020.

The reason is not mysterious. For those eleven years my Swift went into client and employer repositories that are private. The public record of a working iOS developer is mostly a record of what they did *besides* work. If you judged my iOS experience by that table you would conclude I had almost none, and you would be looking at the one place it could not show up.

## The year with nothing

2022 has zero. It was my first full year at a US healthcare company, on a large Objective-C codebase. In repositories I do belong to I still merged eleven pull requests that year, so I was writing code. I just did not send any of it to strangers.

Sending a pull request to someone else's project costs more than writing the fix. You read their contribution guide, match their style, write a description for a reviewer who owes you nothing, and then wait. I do not remember deciding to stop. The count shows it more honestly than I would have remembered it.

## 2026

Here is the last row of the first table, by month:

| Month | Merged PRs opened |
|---|---|
| January – July | 5 |
| August | 36 |
| September | 147 |
| October | 58 |
| November | 45 |
| December, so far | 7 |

Two things changed that summer. In July I left my job and started working for myself, so the hours were mine. And I had [a way of working with AI coding agents](/post/How-I-work-with-AI-agents/) that was solid enough to point outward: at other people's bug trackers instead of my own backlog.

I am not going to pretend the second one is a detail. 147 merged pull requests in a month is about five a day, in projects I had mostly never opened before. I did not type all of that, and nobody could. What I did for each one was choose the issue, decide whether the fix was right, read every line before it was sent, and answer the review myself.

The before and after differ in more than volume:

| | 2015–2025 | 2026 |
|---|---|---|
| Merged PRs | 79 | 297 |
| Repositories | 42 | 170 |
| Repositories with exactly one PR | 27 | 113 |
| Repository languages | 14 | 21 |
| Median stars of the repositories | 34 | 1,871 |
| Repositories with 1,000+ stars | 8 | 107 |

For eleven years I contributed to small projects I already used, in languages I already knew. In 2026 the median project is fifty times larger, and the top four languages are Go (74), TypeScript (63), Python (59) and Rust (44). I had never had a Rust pull request merged before this year. Swift, my actual profession, is 10 of the 297.

That last number is the one I keep looking at. The tool did not make me a more productive Swift contributor. It removed the cost of the things that had kept me out of other ecosystems: reading an unfamiliar codebase, learning a project's conventions, getting a build running in a toolchain I do not use. Those were always most of the price of a first contribution. The judgement about whether a fix is correct transferred across languages better than I expected. The typing was never the hard part.

## What I do not want to claim

A merged pull request is a low bar. It means a maintainer agreed a change was correct and wanted it. Many of the 298 are small: a missing null check, a wrong type, an off-by-one in a parser. A few are not. The count says nothing about which.

113 of the 170 repositories got exactly one pull request from me. That is a drive-by. It is useful to the project, and it is not the same as the four years of occasional patches I sent to [one calendar library](https://github.com/kvyatkovskys/KVKCalendar), where I knew the code and the maintainer knew me. I have more of the first kind now and no more of the second.

And September is not a pace. It fell to 58 and then 45. I think the sustainable number is somewhere below that, and I would like more of it to be repeat visits.

## Why I counted

I started this series of retrospectives to fill a ten-year gap in this blog. The gap has the same cause as the table: the work that paid me was private, and what stayed public was the PHP I did out of habit, the bots I wrote for fun, and one Swift patch a year.

The honest summary of twelve years is that I was a consistent, minor open-source contributor in whatever language I happened to be curious about, and an iOS developer the whole time in places you cannot see. Then in one year the first half of that sentence changed by a factor of forty. I do not yet know what that does to a career. I know it is the largest change in how I work since I left PHP, and it would have been strange to write eight posts about the past and not one about that.

*Counts are from GitHub search on 10 December 2026. The language breakdowns use each repository's primary language as GitHub reports it today and cover 376 of the pull requests; totals can differ by one or two from the yearly table.*
