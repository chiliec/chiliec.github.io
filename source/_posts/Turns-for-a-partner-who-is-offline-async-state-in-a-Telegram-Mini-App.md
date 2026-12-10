---
title: "Turns for a partner who is offline: async two-player state in a Telegram Mini App"
date: 2026-10-17 08:50:00
tags: [telegram, mini-app, typescript, game-design, sqlite]
categories:
---
Polovinka is a co-op game for two matched people, built as a Telegram bot plus Mini App, and meant to grow into a slow-dating service. It is not released: it runs on my server, but as of my last notes no two real people have played it through. What exists is the first chapter, written in one day (11 October 2026, 21 commits), and the part I want to describe is the one that decides everything else: what the game does when the other player is not there. <!-- more -->

The repository is private, so the code below is trimmed from my own checkout.

## No realtime on purpose

Two people who are matched will not sit in the app at the same time. One plays at lunch, the other at night. So I treated every move as a message that waits. There are no WebSockets and no event log. The server is one Node process with a grammY bot, a Hono JSON API and SQLite. The whole game state of a pair is one JSON column, and all the rules live in one pure function:

~~~typescript
export function apply(s: Journey, a: Action): Result
~~~

It takes the state and an action and returns either a new state or a typed error. A turn is just a field on the state:

~~~typescript
case 'propose': {
  if (s.phase !== 'backpack') return fail('WrongPhase')
  if (s.turn !== a.by || !partner) return fail('NotYourTurn')
  ...
  return succeed({ ...s, backpack: { ...s.backpack, proposals },
    phase: done ? 'reveal' : 'backpack',
    turn: done ? undefined : partner.id })
}
~~~

In the second phase, both players answer three questions at once. There is no turn there. The phase moves on when the second set of answers arrives. Because it is a pure function, the happy path and every error have unit tests with no database and no Telegram. The repo has 43 tests.

## Notifying someone who is not looking

The Mini App is only open while a person looks at it. So the bot is the doorbell. After a successful action the API asks the bot to message the partner, with a button that opens the app:

~~~typescript
const notify: Notify = async (playerId, text) => {
  try {
    await bot.api.sendMessage(playerId, text, { reply_markup: openKb })
  } catch (err) {
    console.error('notify failed', playerId, err)
  }
}
~~~

A failed notification is logged and swallowed. The move is already saved, and a blocked bot must not turn a good move into an error for the player who made it.

Chat messages are a different case. Pinging on every line would be noise when both people are in the app. The client polls every 4 seconds while the page is visible, and each poll records a `last_seen` time. A chat message notifies the partner only if they have not been seen for 30 seconds.

For people who just forget, a sweep runs every 10 minutes and finds journeys where it is someone's turn and nothing has moved for 12 hours. It sends one reminder and stamps `reminded_at`. Any saved move clears that stamp, so the next silence gets its own reminder. One reminder per silence, not one every ten minutes.

## Who is calling

Every API call carries Telegram's `initData` in a header. The server recomputes the signature the way Telegram documents it: an HMAC of the bot token keyed with the string `WebAppData`, then an HMAC of the sorted `key=value` lines using that result. Player identity is whatever the signed payload says. The client never sends a player id of its own, and the server overwrites `by` on every action:

~~~typescript
const action = { ...body, by: user.id, at: now() } as Action
~~~

To play locally with two browser tabs I wrote a tiny `signInitData` that produces the same format, so the real validation code runs in development too.

One commit in the log is about this code: "fix: final review findings (... auth crash ...)". The first version compared the lengths of two strings, then handed `Buffer.from(...)` of each to `timingSafeEqual`. A multi-byte character in a forged hash makes the string length match while the buffer length does not, and `timingSafeEqual` throws on unequal lengths. The fix compares buffer lengths. The same commit contains the other bug that only shows up with async play, which is next.

## The race that was one line

The auth middleware loads the journey and puts it in the request context. The action handler then did `await c.req.json()` and applied the move to the journey it had loaded earlier. Between those two points the partner's request could have saved a move, and mine would be applied to stale state. The fix moved one line to after the `await`:

~~~typescript
const j = db.latestJourneyForPlayer(user.id)!
const r = apply(j, action)
~~~

From there to `saveJourney` there is no `await`, and better-sqlite3 is synchronous, so in a single Node process the read, the rule check and the write cannot interleave with another request. That is why I am comfortable with no locks or versions. It is also a limit: it holds only while there is one process.

## When one player leaves

`leave` is an ordinary action. It works in any phase except `ended`, sets `phase: 'ended'` with `endedReason: 'left'`, and clears the turn. The partner gets a message, "the journey has ended, thanks for the company", and the app shows the end screen. There is no waiting forever for someone who is gone, and nothing is deleted.

The opposite mistake needed a guard. A commit titled "guard invite-join against already-in-journey players in bot.ts" explains it in its body: without it, a player mid-journey could open someone else's invite link and silently join a second journey, "which would orphan their original partner". Now `/start` refuses unless the player's latest journey is `ended` or past the last puzzle.

## What I would do differently

I have not tested any of this with two real people, so I do not know whether 12 hours is a sensible reminder. It is a constant I picked.

Two things are simplifications I would revisit. A player is bound to their latest journey, with no way to hold two. And `leave` is a single tap with no confirmation, which is fine for friends testing a prototype and wrong for strangers matched by a service.

I would also not pretend the turn model is finished. It handles one person offline well. It does not handle both people walking away, and I have no data on how often that happens.
