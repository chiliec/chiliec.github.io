---
title: What counts as a big bet on Polymarket
date: 2026-09-26 15:50:00
tags: [typescript, polymarket, telegram, api-design]
categories:
---
I wrote a small Telegram bot that watches Polymarket and posts to a private channel when a "big bet" lands. The hard part was not the bot. It was defining the event. Polymarket's public Gamma API has no per-trade feed, only a cumulative volume number per market, so a "big bet" in my code is a volume jump between two one-minute polls that also moved the price, and that still held a minute later. <!-- more -->

This is not betting advice. It is about turning a vague idea into a predicate you can unit test.

## The feed

Polybet is about 640 lines of TypeScript. Every 60 seconds it pulls the top 1000 active markets by 24h volume from `gamma-api.polymarket.com/markets`. No auth is needed. Two fields matter: `outcomePrices` and `volume`. The first is a JSON-encoded string inside JSON, so it needs a defensive parse:

~~~typescript
export function parseArray(v: string | string[] | undefined): string[] {
  if (Array.isArray(v)) return v.map(String);
  if (typeof v === 'string') {
    try {
      const parsed = JSON.parse(v);
      return Array.isArray(parsed) ? parsed.map(String) : [];
    } catch {
      return [];
    }
  }
  return [];
}
~~~

The README is upfront about the limit: volume is cumulative, so the bot cannot tell one $40k bet from several small trades in the same minute. A per-trade size would need the CLOB trades endpoint. I did not build that. I wrote down the limit and moved on.

## The predicate

Four gates, all env vars, with these deployed values:

~~~yaml
MIN_FAVORITE_PRICE: "0.99"
MIN_VOLUME_USD: "100000"
BIG_BET_USD: "5000"
MIN_PRICE_MOVE: "0.005"
~~~

Gate one is the market itself: the favorite outcome is at 99% or higher, and total volume is at least $100k. I care about near-certain markets, where a longshot's odds wobbling is the interesting thing. The $100k floor keeps out thin markets where any trade moves the price. The notes do not record why I picked those exact numbers, so I will not pretend there was a derivation. A session note from the first day says about 312 live markets passed them.

Gate two is the event. Volume rose by at least $5,000 since the last poll, and the favorite's price moved by at least 0.5 points. Both are required. Volume alone is a lot of trades at the same price, which is just a busy market. A price move alone is a quote change with no money behind it.

The decision is a pure function. It takes the market, the previous snapshot, the config and `now`, and does no I/O:

~~~typescript
if (volumeJump >= cfg.bigBetUsd && Math.abs(priceMove) >= cfg.minPriceMove && cooledDown) {
  // arm it; the next poll confirms persistence before we alert
}
~~~

It also refuses to compare in three cases: first sight of a market, a snapshot older than five minutes (the process was down), and a flipped favorite. Each of those re-baselines silently. A delta against a stale baseline is not a bet, it is a restart artifact.

## False positives I could name

On June 21 I wrote a spec after reading the first alerts. It names two classes of noise.

**Clocks, not bets.** Sports games, hourly crypto candles, weather dailies and tweet-count markets reach 99% because time is running out. The "big bet" is just the outcome materializing. These are excluded in two ways. Sports carry `feeType === 'sports_fees_v2'` on the markets payload, which costs nothing. Everything else needs the event's tags from a second endpoint, matched against `EXCLUDE_TAGS=sports,recurring,tweet markets`. Tweet-count markets are not tagged `Recurring`, so they got their own entry. I confirmed that against live data before writing the code.

The tag lookup is async, so it cannot live in the pure function. The loop only pays for it on markets that already pass gate one, and the decision is cached per event slug for six hours:

~~~typescript
const excluded = isCandidate(m, config) ? await checker.isExcluded(m) : false;
~~~

If the tag fetch fails, the market is not excluded. I chose fail-open on purpose: one stray alert costs less than silently missing a real one. In the first live cycle, 115 of 163 candidates were excluded.

**Blips.** The spec's guess was that a thin book moves for a few seconds and arbitrageurs snap it back. That is a hypothesis. I did not measure it. What I did was add persistence. Commit `5275ffe`, "detect: two-phase arm/confirm persistence + excluded gate", stores a `pending` record with the pre-move price and volume. On the next poll the alert fires only if the price is still at least 0.5 points from the pre-move price. If it snapped back, the record is dropped. The alert then reports the sustained move and the volume across both polls. It costs about a minute of latency, and I changed the wording from "since last check" to "still holding" to match.

## Dedup

Three layers, because a channel post cannot be unsent:

- A 30-minute per-market cooldown, consumed only after Telegram accepts the message. A failed send does not eat the cooldown.
- A cap of 20 alerts per cycle and a 1.1 second gap between sends.
- A Kamal `pre-app-boot` hook that stops the old container before the new one boots. The bot is send-only, so two overlapping containers would post every alert twice. The cost is 10 to 30 seconds of downtime, which is harmless, because the detector re-baselines.

The fence earned its keep during testing. A transient registry error on the first deploy happened before the hook ran, and a test container with a zero cooldown kept polling. About two extra test alerts leaked into the channel.

## What I would do differently

I never handled market makers, and nothing in the code detects them. A maker adding size on both sides looks like volume to a cumulative counter. The honest fix is the trades endpoint: per-trade size, taker side, one number per bet instead of a delta. The persistence check only filters blips, not volume that is not directional.

I also have no precision number. The notes show the filters working in the first live cycle, but I never labeled alerts as good or bad, so the thresholds are unmeasured. And the pure-function design paid off: the test suite grew to 79 cases during this change, and every gate has a boundary test.

Next time I would log every armed-and-discarded candidate, so the thresholds could be tuned from data instead of from a guess.
