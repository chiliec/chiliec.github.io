---
title: "Six upstream fixes in nine days: what the merged pull requests had in common"
date: 2026-12-08 12:00:00
tags: [open-source, c, typescript, python, accessibility]
categories:
---
Between 29 November and 7 December I had 14 pull requests merged into projects I do not maintain, out of [380+ overall](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Achiliec+-user%3Achiliec+-org%3Aviz-cx+-org%3ANxtGnSft+-org%3AAxveer+-org%3AAxveer-East+-org%3AVIZ-Blockchain+-org%3Acube-worlds+-user%3AMaxmarok+-org%3ASymplastLLC&type=pullrequests). This post looks at six of them: c-ares, libzip, typeshed, reka-ui, wealthfolio and local-deep-research. Four languages, six review cultures, and the fastest merge took 72 minutes. The diffs have little in common. The pull requests have a lot. <!-- more -->

## The six

| Project | Fix | Diff | Open to merge |
|---|---|---|---|
| [c-ares](https://github.com/c-ares/c-ares/pull/1435) | Server probes no longer resend a DNS UPDATE to a second server | +58 −0 | 1 h 12 min |
| [libzip](https://github.com/nih-at/libzip/pull/692) | Changing the compression method of an encrypted entry no longer fails on close | +11 −1 | 7 h 51 min |
| [typeshed](https://github.com/python/typeshed/pull/16922) | vobject stubs updated to 0.9.10 | +30 −7 | 12 h 45 min |
| [wealthfolio](https://github.com/wealthfolio/wealthfolio/pull/2861) | A saved CSV import template keeps fields set to Ignore | +13 −2 | 16 h 12 min |
| [local-deep-research](https://github.com/LearningCircuit/local-deep-research/pull/10377) | A failed PDF fetch reports the real reason | +65 −14 | 2 d 7 h |
| [reka-ui](https://github.com/unovue/reka-ui/pull/3453) | Month picker cells get an accessible name that contains the visible text | +136 −5 | 4 d 10 h |

## Every fix started from an issue someone else had written

None of the six was a bug I found. Each pull request closes an existing issue, and in the two fastest cases the issue already named the fix. The c-ares issue was filed by a maintainer and said which function should return early. The typeshed one was filed by a bot: the daily stub tests had started failing because vobject 0.9.10 had moved `VERSION`, replaced a constant with a function and added a module.

That is the cheapest review a maintainer can do. They already agree the bug exists and often already agree on the direction. What is left is checking that the patch does what the issue says.

## Each one has a test that fails without the patch

The c-ares change is four lines:

~~~c
if (ares_dns_record_get_opcode(query->query) != ARES_OPCODE_QUERY) {
  return;
}
~~~

When a DNS server fails, c-ares later probes it by resending a copy of whatever request comes next. For a lookup that is harmless. For an UPDATE it means the change can be applied on two servers. The other 54 lines of the diff are a mock-server test: fail server 0, wait out the retry delay, send an UPDATE, and expect server 0 to receive nothing. On main it receives the UPDATE. The maintainer's whole review was one sentence: "this matches the fix proposed in #1430 and the test fails without it."

The libzip fix is one condition on one line. `zip_stat_index()` dropped the compressed size whenever an entry's compression method had been changed, even when the caller asked for the original data with `ZIP_FL_UNCHANGED`. The decryption layer needs that size, so `zip_close()` failed with "Operation not supported". The regression test recompresses an AES-256 entry and compares the output byte for byte with a fixture.

A failing-then-passing test turns "I think this fixes it" into something a reviewer can check in one CI run.

## Say what you ran, and what you did not

Every description ends with the exact suites I ran and their counts. Two of them also say what did not pass or was not built:

- c-ares: one unrelated test, `FamilyV4ServiceName`, fails on my machine on main as well, because the host has no `/etc/services`.
- libzip: all 214 ctest cases pass, and the CMocka unit tests were not built.

Leaving those lines out would have made the descriptions look cleaner. It would also have left the maintainer to discover the gap, and to wonder what else was missing.

## The review that improved the fix

The reka-ui bug was a WCAG 2.5.3 mismatch: a month cell shows "Jan" while its `aria-label` says "January 2026", so the accessible name does not contain the visible text. My first patch formatted the label with a short month and a year.

The maintainer pointed out that this is not the same string in every locale. In German the cell shows "Mär" and the combined format gives "März 1980". Czech and Vietnamese break in the same way. My second version built the label from the exact string the cell renders plus the year, with a German test that failed on the first version.

That fixed German and broke Japanese, which neither of us had covered: joining month and year by hand puts the month first in every language, so the label read "3月 1980年" instead of "1980年3月". The maintainer pushed the final commit himself. It starts from the locale's own wording and swaps in the visible month only when the wording does not already contain it.

So the design that shipped is the maintainer's, not mine. I count that as the process working. The issue got fixed properly, in five locales with tests, and it took four days because it needed them.

The local-deep-research review went differently but ended the same way. Required tests failed on a merge with an older main, I was asked to rebase, I did, and I reported the new head and the counts. The two smaller review notes became a follow-up issue on their side.

## What I would repeat

1. Start from an open issue, ideally one where a maintainer has already agreed on the direction.
2. Write the test first and confirm it fails on main.
3. Keep the diff to the fix. Five of the six are under 70 added lines including tests.
4. List what you ran and what you could not.
5. When the review finds a hole, fix that hole and add the test for it. If the maintainer finishes the job, let them.
