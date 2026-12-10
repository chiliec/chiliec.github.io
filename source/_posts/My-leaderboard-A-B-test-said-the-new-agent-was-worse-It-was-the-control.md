---
title: My leaderboard A/B test said the new agent was worse. It was the control.
date: 2026-10-18 10:00:00
tags: [kaggle, evaluation, statistics, python, agents]
categories:
---
In August, during a Kaggle farming-simulation competition, my measurement tool gave me the wrong sign on the same kind of comparison again and again. A new agent read -0.867pp against the old one. Read over the same time window, it was +0.561pp. The agent was fine. The control had a hot streak from a field that no longer existed. <!-- more -->

This post is about how I measured, not what I played. The competition had a prize pool and a rating that kept moving, so I am not writing about the strategy itself.

## The setup

The game is a two-player farming simulation. Each episode splits a pot of coins, and the rating only counts win or loss. My metric was my share of the pot. I tracked the median share, not the mean.

That choice came from a retraction. After 108 leaderboard episodes I found the share distribution was a tight cluster plus two or three blowouts (+29pp, +33pp). The blowouts moved the mean by 1.6pp and counted as one win each. From the commit message:

```text
All three shipped tapes agree on the median (49.80/49.59/49.81)
and disagree on the mean (51.49/53.20/50.47).
```

I had already reported a positive verdict on three small changes. I retracted it: `Correct the pot-share metric to the median; retract the E1/E2/E3 verdict`. The changes had not been measured as zero. They had not been measured at all.

## How little the leaderboard can resolve

The same commit has the numbers that shaped everything after. 20 of 29 losses were inside -0.9pp, and 8 were inside -0.3pp. The edge I was chasing was about +0.5pp at the median.

The same day I bootstrapped the median over 88 real episodes. With 50 episodes per arm, the instrument resolves 0.62pp, not 0.5pp. A fix worth +0.209pp would need about 300 episodes per arm.

There was a second constraint. Only the two newest submissions accrue new episodes. A third submission silences the oldest. At 5-8 episodes an hour, my sample size was capped by how often I submitted, not by the clock. So I wrote this in the commit:

```text
Submit nothing; both live arms reach n~300 in ~2 days.
```

Holding the slot was the experiment. I added `tools/lb_ab.py`, which prints the delta, a permutation p-value and the resolution table, so a difference cannot be read without its power.

## The miss that was the instrument

Later, a new submission read negative against the previous one (56.1% win rate, cumulative -0.867pp). I took it as the first miss in a series of wins and moved on.

Then I looked at when the control's episodes happened. The control had been live before the experiment started. Its cumulative number kept all those earlier episodes, played against opponents that had since changed. I filtered the control to episodes that finished after the experiment's first episode:

```python
exp_start = min(r["end_time"] for r in exp_rows)
ctl_win = [r["share"] for r in ctl_rows if r["end_time"] >= exp_start]
```

On that window the sign flipped: +0.561pp (p=0.194, control n=20). The control itself was 6 wins and 14 losses, 30%, over the same hours. The field got harder for both arms at once. The commit title says it plainly: `the miss was the instrument`.

I made the tool print both reads side by side and wrote "trust the windowed one" into the project notes.

## It kept happening

Later, the same thing happened in the other direction. One arm read:

- cumulative: -0.526pp, p=0.380
- windowed: +2.988pp, p=0.020, 67.0% win rate at n=97

The notes call it the fourth swap in a row where the windowed and cumulative reads disagreed in sign. By then I had a rule: never confirm anything at n<100, because early reads measure how new an opponent finds you, not how good you are. I also stopped treating a falling win rate as decay. Half of my own losses were against copies of my own agent, which is variance, not a sign of a worse agent.

## Other things the numbers taught me

- **A ceiling I could price.** I priced each idea in coins against the CDF of my loss margins. A private gain of about 2,000 coins would flip 4 losses and about 7,000 would flip all of them. Several ideas died because their ceiling was below the instrument's resolution. I wrote those down in a closed-doors table with dates.
- **The environment moves under you.** The game engine was upgraded mid-competition, from 1.32.3 to 1.32.6. Everything I had measured locally before that date became old-engine. I era-stamped every note after that.
- **Reproducibility is free if you ask.** The replay JSON contains the episode seed, so a live game can be re-simulated byte for byte. That made counterfactual checks cheap, and the checks said several of my ideas gained nothing.

## What I would do differently

I would build the concurrent-window read on day one. The cumulative number was convenient and it was wrong in sign for four comparisons. Any A/B setup where the control is older than the experiment has this bug, and I knew that in principle.

I would have used the median from the start. I lost a day of reasoning to a mean that three blowouts had moved.

And I would write the resolution of each instrument next to every verdict, not in a separate spec. "Positive at n=28" and "resolved at n=300" are different sentences, and I mixed them up once already.

I am not including how the competition finished. My notes stop in mid-August, and I only write down what I can show.
