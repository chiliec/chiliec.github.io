---
title: Deduplicating rental listings by phone number in an event-sourced Telegram parser
date: 2026-10-06 10:00:00
tags: [event-sourcing, deduplication, telegram, mongodb, typescript]
categories:
---
I built a Telegram monitor that turns rental ads from channels into structured listings and pings users whose saved searches match. The same villa shows up in several channels, reposted every few days, so the first real problem was not parsing. It was deciding that two posts are one listing. The shipped answer is 20 lines: one normalized phone number and a 30-day window. This post is about why that is enough to ship, what it gets wrong, and what the event-sourced layout buys me when I change it. <!-- more -->

## What a duplicate looks like

A landlord or an agent posts a listing. Then they post it again a week later, with a new first line or a different photo order. Then the same agent posts it in a second channel. The text is rarely identical. Price formatting changes, the emoji change, a bedroom count moves from "2BR" to "2 bedrooms".

What stays the same is the contact. People can rewrite a text, but they keep the number. So the first dedup key is the phone.

The extractor is deterministic, no LLM. That was a deliberate choice. The phone extractor is one regex:

~~~ts
const PHONE_RE = /(?:\+|00)\s*([\d][\d\s().-]{6,20}\d)/g;

export function extractPhone(text: string): string | null {
  // ...
  const digits = m[1].replace(/[^\d]/g, '');
  if (digits.length >= 8 && digits.length <= 15) return `+${digits}`;
}
~~~

It needs a country code, either `+` or `00`. `+62 812-3456-7890` and `0062 812 3456 7890` both become `+6281234567890`. A local number like `0812 3456 7890` returns `null` on purpose. Without a country code I cannot tell whether two such numbers are the same, so I do not guess. The post is still ingested. It just never merges.

## The resolver

The whole dedup step:

~~~ts
const since = new Date(now.getTime() - this.windowDays * 86400000);
const found = await ListingModel.findOne({
  phoneNormalized: phone,
  lastSeenAt: { $gte: since },
  status: { $in: ['active', 'stale', 'rented'] },
}).select({ _id: 1 }).lean();
~~~

Three rules sit in that query.

- **Same normalized phone.** The only feature.
- **`lastSeenAt` within 30 days.** Phone numbers get reassigned and agents change employers. An old listing should not swallow a new one forever.
- **Status excludes `merged`.** A merged listing points at its survivor, so it is not a valid target.

On a match, the new post is appended to the listing's `sourcePostIds` and the listing is not rewritten. A test checks that the canonical fields from the first post survive. Without a match, a new listing is created.

## False merges against missed duplicates

These two errors are not equal, and the choice of key follows from that.

A missed duplicate means a user gets two notifications for one villa. Annoying, and cheap. A false merge means a different property is folded into an existing listing, and a user may never see it. That one is silent and costs real money.

Phone matching leans to the cheap error. A reposted ad with no country code is missed. An ad posted from a second number is missed. I accept both.

The false merge it can still produce is an agent with several properties and one number. Two different villas, one phone, one listing. The 30-day window only limits the damage, it does not remove it. I have no measured rate for either error, because I never labeled production data. I cannot give you a precision number, and I will not make one up.

The design notes list the next signals in order: phone, then perceptual photo hash, then address tuple, then text similarity. The config has `FUZZY_DEDUP_ENABLED`, default `false`. The photo worker and the fuzzy reconciler are in the spec. They are not in the code. Only the phone tier ever shipped.

## Why event sourcing helped

Every ingested message is stored as an immutable `SourcePost` with the raw text, photos, sender, and times. A `Listing` is a materialized view built from those posts. Each post records the `extractorVersion` that parsed it, and the collection has an index on that field.

The point is that a rule change should be a replay, not a migration. If I tighten the phone regex or widen the window, I can re-run the extractor over stored posts and rebuild the listings. The raw text is never lost, so I never have to trust an old parse.

Here I have to be exact. The design spec has a replayer and a `/rebuild listings` command. Neither exists in the repo. What exists is the part that makes them possible: immutable posts, a version stamp on each, and listings that only reference posts by id. I did not get to use the replay in anger. That is the honest state.

What did pay off is the ordering problem. Backfilling a chat archive means older posts arrive after newer ones. A listing keeps a `(firstSeenAt, lastSeenAt)` bracket over every post folded into it. My first version read the listing, compared dates, and wrote back. Concurrent matches could lose updates, and an older post could not pull `firstSeenAt` backward. The fix on 2026-04-27 was two atomic operators:

~~~ts
await ListingModel.updateOne(
  { _id: input.matchedListing._id },
  {
    $addToSet: { sourcePostIds: input.sourcePost._id },
    $max: { lastSeenAt: input.sourcePost.postedAt },
    $min: { firstSeenAt: input.sourcePost.postedAt },
  },
);
~~~

`$addToSet` also makes a repeated event harmless. Applying the same post twice changes nothing. That property is what you want from any pipeline you plan to replay.

## The test that rotted

The merge test posted two messages dated 2026-04-26 and expected one listing. On 2026-06-30 it started failing with two. Nothing in the code had changed. The wall clock had moved past the 30-day window, so the first listing no longer counted as recent.

The fix was to anchor `postedAt` to now. A time-window rule needs a test that moves with the clock. I wrote the window, and I still wrote a fixture that ignored it.

## Where it stands

The notes put the suite at 305 tests when the notification work finished, and 371 after the edge-case sweep. I could not re-run it here, so treat those as the notes' numbers. The project is dormant, and the last dedup-related change was that test fix.

If I came back to it, I would label a few hundred real merges by hand before building the photo-hash tier. Without a measured false-merge rate, a second signal would be one more guess stacked on the first.
