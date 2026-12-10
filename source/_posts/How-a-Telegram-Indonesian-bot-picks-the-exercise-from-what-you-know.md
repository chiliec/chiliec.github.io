---
title: How my Indonesian-learning Telegram bot picks the exercise from what you already know
date: 2026-12-02 10:25:00
tags: [telegram, typescript, spaced-repetition, side-project]
categories:
---
Bahasa Buddy, my Telegram bot for learning Indonesian, has five exercise types, and the choice between them is one number per word: mastery, an integer from 0 to 4 computed from two fields in the database. The whole selection logic is about 40 lines of TypeScript, and it has one design decision I like and one shortcut I have already written a warning about. <!-- more -->

The code is in a [public repository](https://github.com/chiliec/indonesian). Everything below is from its history, mostly 10 June 2026, when I replaced the old poll-based quiz with a session engine.

## Where it started

On 1 June the bot was a poll quiz. The first mastery-aware commit, `cb042d4`, passed exactly one bit to the question builder:

~~~typescript
build(card, cards, { isMastered: (prog.get(card.id)?.correct ?? 0) > 0, rng })
~~~

"Mastered" meant "answered correctly at least once". That is enough to switch between two question modes and not enough for anything else. Nine days later I wanted five kinds of exercise, and a boolean does not scale to that.

## One number

This is `masteryOf`, unchanged since its first commit:

~~~typescript
/** 0 unseen · 1 last answer wrong · else lifetime correct count capped at 4. */
export function masteryOf(p?: Pick<QuizProgress, 'seen' | 'correct' | 'lastResult'>): number {
  if (!p || p.seen === 0) return 0;
  if (p.lastResult === 'wrong') return 1;
  return Math.min(4, p.correct);
}
~~~

Unseen is 0. A word you just got wrong drops to 1, whatever your history was. Otherwise it is your lifetime correct count, capped at 4. A wrong answer sends you back down to the easy exercises, which is what I wanted from a flashcard system without keeping any extra state.

## Bands that overlap

Each exercise gets a band of mastery levels where it may appear:

~~~typescript
const BANDS: Record<QuizKind, [number, number]> = {
  choice:  [0, 1],   // listen and pick the meaning
  cloze:   [1, 2],   // fill the blank in a sentence
  builder: [2, 3],   // assemble the sentence from tiles
  type:    [2, 4],   // type the Indonesian word
  speak:   [3, 4],   // say it, a voice message
};
~~~

The bands overlap on purpose. If they were disjoint, every word would hit the same exercise at the same level, and a session would feel like a staircase. With overlap, a word at mastery 2 can come as a cloze, a builder or a typed answer.

Among the eligible kinds, the pick is weighted towards the harder ones: weights 1, 2, 3 and so on, in difficulty order.

~~~typescript
const total = (eligible.length * (eligible.length + 1)) / 2;
let roll = rng() * total;
for (let i = 0; i < eligible.length; i++) {
  roll -= i + 1;
  if (roll < 0) return eligible[i]!;
}
~~~

So at mastery 2 with sentences available, cloze gets 1/6, builder 2/6 and type 3/6. At mastery 1 it is choice 1/3 and cloze 2/3. At mastery 0 only choice is eligible. The `rng` is a parameter, so the test can pin it: `rng: () => 0.99` must give `type` and `rng: () => 0` must give `cloze`.

## A word is not always eligible

Bands say what a word *may* get. What it *can* get depends on the card:

~~~typescript
const supported = (k: QuizKind): boolean => {
  if (k === 'cloze' || k === 'builder') return usableSentences(card, k).length > 0;
  if (k === 'speak') return opts.speakOptIn;
  return true;
};
~~~

Cloze and builder need example sentences, and builder needs a sentence of at most 8 words, since each word becomes a tile. Speak is opt-in in settings. If the filter leaves nothing, the function returns `['choice']`, so a session never fails to build a question. Sentences were optional fields on cards from the start (`c618f26`), and a Claude-driven enrichment script filled them in module by module, so the fallback covers cards that have none yet.

The consequence of the filter is visible in the weights. A user without speaking enabled at mastery 4 gets only `type`. Mastery 4 never goes back to choice, which is the point: once you know a word, picking it from four options is no longer a test.

## Decided at session start

The engine chooses all kinds up front, when the session is created:

~~~typescript
const slots = pickSessionCards(cards, prog, length, rng);
const exercises = slots.map(({ card, role }) => {
  const kind = role === 'intro' ? 'intro' : pickKind(card, masteryOf(prog.get(card.id)), { speakOptIn, rng });
  return buildExercise(card, cards, kind, { rng });
});
~~~

The exercises are stored with the session and the card message is edited in place as you go. This means mastery within a session does not change the next question. Answer a word right and its kind was already fixed. It is a simplification I accepted: the session is a list I can render and resume, not a state machine that recomputes on every tap.

## Bugs the reviews found

The factory went in as `e658c64` and was followed within minutes by fixes. The cloze blanking first used a whitespace-delimited regex, `(^|\s)word(?=\s|$)`. That missed a word followed by a comma or a full stop, so the answer stayed visible in the question. `36cda2d` ("blank punctuated cloze occurrences") switched it to `\b`. A neighbouring commit escaped YAML-sourced text before putting it in HTML prompts. There is still a comment in the code about a trade-off I accepted: distractors can coincide with words still visible in the blanked sentence.

## The shortcut

On 16 November I added due dates with intervals of 1, 3, 7 and 21 days, in `dueAt`. They are keyed on the same lifetime `correct` count. A comment marks the limit:

~~~typescript
/** ... `correct` is a lifetime count, so a lapse costs one retry, not an interval
 *  reset — store a per-card interval if that proves too generous. */
~~~

A word with four correct answers that you then miss is due immediately (`lastResult === 'wrong'` sorts it to 0), but after you get it right again it jumps back to 21 days. A real spaced-repetition scheduler would reset the interval.

## What I would do differently

I would store the interval per card from the beginning. The mastery number is convenient because it needs no extra field, and I used it for two different jobs, picking the exercise and scheduling the review. They want different things: exercise difficulty should fall after a miss, but the review interval should too, and by more. I also would write a test that sweeps mastery 0 to 4 with and without sentences and speak, and prints the distribution. I have the cases reasoned out above, but I derived the fractions by hand.
