---
title: "Time to merge for 247 pull requests in 149 repositories"
date: 2026-12-11 21:30:00
tags: [open-source, data, code-review, agents]
categories:
---
Since July, maintainers of 149 open-source projects have merged 247 pull requests from [my agent pipeline](/case-study/). The fastest was merged five minutes after I opened it. The slowest took 73 days. I pulled the timestamps for all of them from the GitHub API to see what the wait looks like and whether anything about a pull request predicts it. Project size does not. Having been merged in that project before does. <!-- more -->

## The distribution

Half of the pull requests were merged within 2.2 days. The mean is 7.4 days, more than three times the median, because of a long tail.

| Time to merge | PRs | Cumulative |
|---|---|---|
| under 1 hour | 10 | 4% |
| 1 to 6 hours | 32 | 17% |
| 6 to 24 hours | 49 | 37% |
| 1 to 3 days | 44 | 55% |
| 3 to 7 days | 46 | 73% |
| 7 to 14 days | 20 | 81% |
| 14 to 30 days | 27 | 92% |
| over 30 days | 19 | 100% |

So about a third are merged within a day, more than half of the rest within the week, and one in five takes more than two weeks. If I had given up on pull requests after 14 days, I would have given up on 46 that were later merged.

The five-minute merge was a set of licence headers. The next fastest, at seven minutes, was a two-line type fix in [typeshed](https://github.com/python/typeshed/pull/16380). The slowest was a fix to a `--limit` flag that waited 73 days.

## What did not predict the wait

**Stars.** I expected large projects to be slow. The rank correlation between a repository's star count and the time to merge is 0.02, which is nothing.

| Stars | PRs | Median | Over 14 days |
|---|---|---|---|
| under 100 | 34 | 1.3 d | 21% |
| 100 to 1k | 43 | 2.9 d | 26% |
| 1k to 5k | 76 | 1.8 d | 21% |
| 5k to 10k | 60 | 2.6 d | 15% |
| 10k and up | 34 | 1.8 d | 9% |

The medians go up and down with no pattern. The one thing that does change is the tail: in projects above 10,000 stars only 9% of merges took more than two weeks, against 21 to 26% below 5,000. A large project usually has several people who can merge. A small one has one person, and when that person is busy, everything waits.

**Language.** The medians for the four main languages are within a day and a half of each other: Python 1.7 days, TypeScript 2.0, Rust 2.2, Go 3.1. Go has the longest tail, with 23% over two weeks, and I do not have an explanation for that.

**Day of the week.** Pull requests opened on a weekend had a median of 2.6 days against 1.8 for weekdays. The difference is under a day, which is about what you would expect if nobody is there on Saturday.

## What predicted it a little: size

The rank correlation with lines changed is 0.10, which is weak. But the two ends are different.

| Lines changed | PRs | Median | Within 24 h |
|---|---|---|---|
| 10 or fewer | 23 | 1.3 d | 48% |
| 11 to 50 | 93 | 1.5 d | 44% |
| 51 to 150 | 91 | 2.0 d | 36% |
| 151 to 400 | 31 | 3.6 d | 13% |
| over 400 | 9 | 4.9 d | 22% |

Up to 150 lines, size barely matters. Above 150, a same-day merge becomes rare: 6 of 40. A pull request that touches a single file had a median of 0.7 days, and more than half of those were merged within a day.

The lines counted here include tests. The median pull request in this set changes 55 lines in 3 files, and a typical one is a small fix with a test that is larger than the fix.

## What predicted it most: a previous merge

In 48 repositories I have more than one merged pull request. In those, I compared the first one with the second.

| | Median | Within 24 h |
|---|---|---|
| First merged PR in the repository | 3.1 d | 15 of 48 |
| Second merged PR in the same repository | 1.1 d | 24 of 48 |

The second was faster than the first in 33 of the 48. These are the same projects both times, so the difference is not that responsive projects get more pull requests. The first pull request from a stranger has to be read with suspicion. The second comes from someone whose last change worked.

Oddly, how long the first one took says nothing about how long the second will take. The rank correlation between the two is 0.02. A project that took a month over the first pull request may merge the second in an hour.

## The slow ones were waiting, not arguing

It would be natural to think a pull request that takes a month had a long review. Mostly it did not. Of the 19 that took more than 30 days:

- the median size was 44 lines, smaller than the overall median
- the median number of comments was one
- ten had one comment or none, and five were merged with no review recorded at all

They sat in a queue, and one day someone got to them. The [node-canvas rounding fix](/post/252-comes-back-as-251-rounding-down-twice-in-node-canvas/) waited 54 days. It is 17 lines, and it has no comments and one review.

Long reviews do exist and they look different. The 26 pull requests with four or more submitted reviews (GitHub counts each batch of review comments, from people and bots alike) had a median of 10.8 days, and only one of them was merged within a day. That is time spent working, and those are the ones I learn the most from.

## What the numbers cannot say

- **Only merged pull requests are here.** The ones that were closed or are still open are a separate question. A project that never answers does not appear in this data at all.
- **Recent ones look faster than they are.** A pull request opened three weeks ago can only be in this table if it was merged within three weeks. The slow ones from November are still open.
- **It is one author and one kind of change.** These are mostly small bug fixes with a test, sent to projects whose rules allow AI-assisted work. A feature or a refactoring would have a different curve.
- **These are correlations.** Small pull requests may be merged faster because they are small, or because the bugs that can be fixed in ten lines are the obvious ones.

## What I take from it

The pipeline never has more than three pull requests open in one repository. That rule looks more sensible to me after seeing this. In a project with one maintainer and a queue, a fourth does not get read sooner. It makes the queue longer.

Silence is not a no. With 19% of merges arriving after two weeks and 8% after a month, an unanswered pull request is most often one that has not been reached yet.

And the first pull request to a project is where the care should go. It is the slow one, and it decides whether there is a second.

The full list of the 247, with links, is at the bottom of the [case study](/case-study/).
