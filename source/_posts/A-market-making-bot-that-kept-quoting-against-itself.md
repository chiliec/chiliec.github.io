---
title: A market-making bot that kept quoting against itself
date: 2026-10-10 10:00:00
tags: [python, asyncio, ton, trading, market-making]
categories:
---
I run a small async Python market-making bot on the xRocket exchange, which is TON-based. It keeps a four-level ladder of limit orders on each side of the book. In June I found that it was improving on its own orders every cycle, and in August I found the same bug a second time, this time in the budget instead of the price. Both times the symptom was the same: the same order re-posted over and over, around 38 placements an hour across the bot. <!-- more -->


This is not trading advice. It is a story about a feedback loop.

## What the bot does

Every 15 seconds, for each pair, the bot reads the top of the book, computes a ladder around it, and reconciles that with what is already resting. A few constants set the shape:

~~~python
MIN_SPREAD = 0.005        # must exceed 2x maker fee
LADDER_LEVELS = 4         # price levels per side
LADDER_BUDGET_PCT = 0.15  # total side budget as fraction of balance
LADDER_STEP_PCT = 0.004   # base spacing between levels
DEVIATION = 0.05          # max drift from the DeFi oracle
~~~

The oracle is a DeFi price from TonAPI or STON.fi. The bot only quotes when the book and the oracle roughly agree. If the drift is above 5% it assumes the oracle is stale and skips the pair.

"Improve the book" means one tick better than the best price. That is where the first bug lived.

## Bug one: the best price was me

The anchor came from the exchange's `pair_by_name` call, which returns `buyPrice` and `sellPrice`. That is the top of the book, and the book includes my own resting orders.

So after I placed a bid, my bid became the best bid. Next cycle the bot saw that bid, improved on it by one tick, and wanted a new order. The `MIN_SPREAD` guard then pushed it back. The result was an oscillation between two ladders. My notes from the investigation show one order re-placed with the same rate and the same amount, again and again.

Every replace puts the order at the back of the queue. An order that is always at the back only fills when the market moves through it, which is the worst fill to get. The symptom I noticed first was that the pair's average resting time was 0.1 hours. Orders were being cancelled long before the market could reach them.

The fix was to compute the external best: the book with my own size subtracted at my own price levels.

~~~python
def _net_best(levels, our_orders, pick_max):
    ours = {}
    for o in our_orders:
        size = float(o.get("mainAmount") or o.get("amount", 0) or 0)
        key = round(o.get("rate", 0), 12)
        ours[key] = ours.get(key, 0.0) + size
    candidates = []
    for lvl in levels:
        rate = float(lvl.get("rate", 0))
        mine = ours.get(round(rate, 12), 0.0)
        if float(lvl.get("value", 0)) - mine > _BOOK_SIZE_EPS:
            candidates.append(rate)
    ...
~~~

If someone else has size at the same price as me, that level stays. If it is only me, the level disappears and the next one becomes the best.

There was a trap in the first version. The spec I wrote read the `amount` field of each order. On the live API that field is always zero. The size is in `mainAmount`. The function passed its tests, because the mocks used `amount`, and it would have subtracted nothing in production. A review caught it before the deploy. The code now reads `mainAmount` first and falls back to `amount` for the mock and paper exchanges.

## Bug two: the budget was me too

The price fix did not stop all of it. On 2026-08-08 I looked at CES and GRM and found 2880 placements in about three days, nearly all identical re-posts. That was also what kept hitting the exchange's intermittent HTTP 500 on `POST /orders`.

It was the same loop, one level up. The bot sizes its ladder from the account balance. The exchange reports the available balance, which excludes funds locked in my own resting orders. The inventory throttle had scaled the budget for these pairs down to near the minimum order size. So:

1. The bot places the outermost buy level.
2. That order locks funds, so the available balance shrinks.
3. Next cycle the budget is below the minimum, so the level is dropped.
4. The reconcile step cancels the order, which frees the funds.
5. Next cycle the budget is back, and the level is placed again.

The commit message has the live numbers for one level: with the funds of its own order added back, the level's size crossed the minimum. Without them, it didn't. A resting order was changing the input that decided whether it should exist.

The fix mirrors the price fix. Add my own holds back into the balance before budgeting:

~~~python
def order_hold(o, side):
    main = o.get("mainAmount")
    if main is None:
        return float(o.get("amount", 0) or 0)
    if side == "BUY":
        return float(main) * float(o.get("rate", 0) or 0)
    return float(main)

ton_bal = toncoin["amount"] + sum(order_hold(o, "BUY") for o in open_buys)
tok_bal = token_bal["amount"] + sum(order_hold(o, "SELL") for o in open_sells)
~~~

A buy locks quote currency, which is rate times size. A sell locks the base token. The budget now does not depend on what is already resting. The ladder can ask for slightly more than is free at that moment, but the cancels that run first release the funds. That is only safe because `LADDER_BUDGET_PCT` is small, and I left a comment saying so.

## Bug three: a float that missed by 2.4e-20

I deployed that fix and watched the logs. GRM re-placed all three buy levels one cycle apart, each shifted by exactly one tick.

The reconcile step has a sticky band. A resting order within the band of its target stays put. A one-tick move of the book should be inside the band. But binary floats say otherwise:

~~~
|0.000588 - 0.000587| == 1.0000000000000243e-06 > 1e-06
~~~

An exact one-tick gap came out a hair over a one-tick band, so the most common move on these books made every outer level miss its target. I widened the band by a relative `1e-9`, the same epsilon the ladder builder already used for tick rounding. The commit message for that one is short and the lesson is old. Never compare floats to a threshold you computed from the same grid.

## Did it work

The first 13 minutes after the deploy looked right. GRM now re-placed only level 0 as the book stepped, and the outer levels stayed put. The old baseline was about 38 placements an hour over 76 hours.

On 2026-08-09 I pulled the container logs after about 11 hours. There were 347 placements in 10.6 hours, around 33 an hour. That sounds like no improvement, but 295 of them were one pair, TONNEL, and 199 of those fell in a single hour. I checked that burst: the sell side was re-quoting every 26 seconds because the pair's best price was flickering on a wide book. That is level 0 tracking the market, which is what it should do. The other four pairs together were around 5 to 6 placements an hour.

I called the fix good enough, not proven. My own note says to keep watching 2 to 4 hours of uninterrupted runs before declaring victory.

## What I'd take from it

A bot that reads the market through an API reads itself too. Every number that comes from the exchange has to be asked: does this include my own orders? I asked it about prices and forgot about balances. The two bugs were the same bug, and the second only showed up because the first was gone.
