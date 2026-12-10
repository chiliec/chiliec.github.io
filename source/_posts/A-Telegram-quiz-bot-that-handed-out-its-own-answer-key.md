---
title: A Telegram quiz bot that handed out its own answer key
date: 2026-10-03 08:30:00
tags: [telegram, typescript, blockchain, security, grammy]
categories:
---
viz-quiz-bot is a Telegram bot where people answer quiz questions and earn VIZ tokens. In June a handful of accounts answered the whole question bank at machine speed and drained about 360 VIZ from the reward pool, because Telegram's quiz polls tell the voter which option was correct. I fixed it in two steps: caps in the reward path first, then a rebuild that stops sending the answer to the client at all. <!-- more -->

## How the bot pays

Users answer questions, build a streak multiplier and collect points. The bot is TypeScript on grammY with MongoDB. The base reward is `(100 + 100/10 × multiplier) × difficulty`. With no inviter the split is 60/40 between solver and author. With an inviter it is 40/40/20.

Points are not tokens, but withdrawals pay a balance-proportional share of the on-chain VIZ pool. So inflated points turn into real tokens. That link is why this was more than a leaderboard problem.

## How the grinding showed up

The first sign was not the balances. It was notifications. Authors of quizzes were getting a message for every answer, because the author gets 40% of each reward and each payout sent a Telegram message. A few authors got flooded.

Looking at the data, a small group of accounts, three at first and later five or more, were answering at a steady pace of one answer per 3 seconds with 100% accuracy. The bank had about 310 questions. A scripted client can read the correct option from a quiz poll, so one account can map the key and the rest follow it. By 2026-06-18, two main grinders had pulled roughly 120 VIZ each from the pool, around 360 VIZ in total by my notes. Their balances had climbed to about 1M points each under an uncapped multiplier.

The commit message I wrote for the first fix says it plainly:

> Correctness can't be trusted as proof-of-work (the client always knows the answer), so bound extraction with caps instead.

## Defense one: caps (deployed 2026-06-20)

Commit `b274352` added three limits in the reward path:

~~~ts
export const MAX_MULTIPLIER = 10
export const MIN_ANSWER_INTERVAL_MS = 3000
export const EARN_WINDOW_MS = 60 * 60 * 1000
export const EARN_WINDOW_CAP = 60
~~~

The multiplier stops growing at 10, and old over-cap multipliers get clamped from then on. Answers closer than 3 seconds pay nothing. After 60 rewarded answers in an hour, the rest pay nothing. An over-limit answer is consumed, so it is not served again, but it pays nothing and sends no notifications. That alone stopped the author spam, since there was nothing left to notify about.

This is a bound, not a cure. It caps how fast anyone can extract, and honest players hardly notice it. But a client that knows every answer is still the wrong foundation, and I did not want to rely on rate limits alone.

## Defense two: no answer key on the client (deployed 2026-06-24)

The real fix was to stop using polls. A quiz is now an ordinary message with inline buttons. The button data carries only the quiz id and the option index, like `ans:<quizId>:<i>`. Which option is correct stays on the server.

When a button is tapped, `answerCallback` checks three things before anything is paid:

~~~ts
// must be the user's currently-served question
if (!user.quizId || user.quizId.toString() !== quizIdStr || ...) { ... return }

// authoritative expiry check (survives restarts; timer is UX-only)
if (!user.quizExpiresAt || new Date() > user.quizExpiresAt) { ... }
~~~

A tap for a quiz that is not the one currently served does nothing, so a repeated tap cannot pay twice. Expiry lives in the database as `quizExpiresAt`, not only in an in-memory timer, so a restart does not reopen anything. The state is cleared in a `finally`, so an error in the award code cannot leave a question open. When an answer is rate-limited, the message does not say whether it was right.

This took twelve commits on a feature branch, planned as eight TDD tasks. I also added a constraint on quiz creation so multi-correct questions are rejected. The old poll handler was deleted, not left in place.

## The regression I shipped

After the deploy a user told me /reset showed "no unanswered quizzes" while quizzes existed. My new filter in `sendQuiz` skipped anything whose `correctAnswerIndices.length` was not 1. But quizzes come from a MongoDB `aggregate()`, which returns raw documents with no Mongoose defaults. Older documents had no such field, so they were dropped silently.

The fix was to invert the check. Skip only quizzes confirmed to have more than one correct answer, and let the rest through, since `findQuizById` applies the defaults when the answer is validated. Commit message: "Restore multi-correct guard: skip length>1, pass legacy docs without field". That was the second deploy in a day, and the container pull also needed buildx provenance turned off.

## One related change

The author notification spam had a second cause besides grinding: one message per answer is too noisy even for honest traffic. On 2026-06-24 I replaced those messages with a daily digest. Income accumulates on the user document and a background task sends one message per user after 24 hours.

## What I would do differently

I would not have started with the poll. Using Telegram's quiz poll was convenient and it hid a basic fact: the voter learns the answer. If a reward depends on a correct answer, the correct answer should not leave the server.

I would also test against the real data shape. The 115 passing tests did not catch the missing-field case, because test fixtures went through Mongoose and always had defaults. A test that inserts a raw legacy document would have caught it before the deploy.

And I would add monitoring from day one. I found the grind through annoyed authors, not through a dashboard.
