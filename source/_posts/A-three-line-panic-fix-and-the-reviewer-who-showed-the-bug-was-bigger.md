---
title: "A three-line panic fix, and the reviewer who showed the bug was bigger"
date: 2026-09-27 20:10:00
tags: [rust, regex, open-source, code-review]
categories:
---
In September I had two pull requests merged into [fancy-regex](https://github.com/fancy-regex/fancy-regex), the Rust regex crate that adds backreferences and lookaround on top of the `regex` crate. The first one stopped a panic with three lines. Then the person who had reported the panic showed that my fix left the real bug in place, and the maintainer fixed that part himself. This post is about the difference between the two fixes. <!-- more -->

## The panic

The [issue](https://github.com/fancy-regex/fancy-regex/issues/275) was short. This pattern compiles, and then `capture_names()` panics with `index out of bounds`:

~~~rust
let re = Regex::new("(?<n>a){0}").unwrap();
let names: Vec<_> = re.capture_names().collect(); // panic
~~~

`{0}` means "repeat zero times". It is a strange thing to write by hand, but it is legal, and a generated pattern can contain it.

`capture_names()` builds a vector with one slot per capture group and then writes each name into its slot:

~~~rust
names.resize(self.captures_len(), None);
for (name, &i) in self.named_groups.iter() {
    names[i] = Some(name.as_str());
}
~~~

The two numbers come from different places. `named_groups` is filled by the parser, which saw the group and gave it index 1. `captures_len()` comes from the compiled regex, and a group inside `{0}` is dropped during compilation. So the vector has one slot, the map says index 1, and the write goes out of bounds.

## My fix: do not write past the end

[The pull request](https://github.com/fancy-regex/fancy-regex/pull/279) replaced the indexing with a checked write:

~~~rust
if let Some(slot) = names.get_mut(i) {
    *slot = Some(name.as_str());
}
~~~

My reasoning was that `Captures::name()` already worked this way. It looks the index up with `.get()` and returns `None` for a group that is not there. A regression test covered `(?<n>a){0}` and `(?<n>a){0,0}`, it panicked without the change and passed with it, and the full suite stayed green.

All of that was true. It was also a fix for the symptom.

## The reviewer's report

David MacIver, who had filed the issue, replied that the panic was gone but the bug was bigger. He attached a report from a testing agent he had running against the repository. The key example:

~~~text
(a){0}(?<g1>b) on "b"
  capture_names [None, None]
  groups        [Some(0..1), None, Some(0..1)]
  name("g1")    Some(0..1)
~~~

The match has three groups. `name("g1")` finds the third one. `capture_names()` returns two entries and never mentions `g1`.

He also showed that the mismatch existed before my change, in the released version, on a pattern that does not panic at all:

~~~text
(?<n>a){0}(b)
capture_names [None, Some("n")]
groups        [Some(0..1), None, Some(0..1)]
~~~

Two names for three groups. Anyone who zips `capture_names()` with the captures of a match gets the names attached to the wrong groups, silently.

So the contract that was broken is "entry `i` of `capture_names()` describes group `i`". The panic was the one case where breaking it was loud. My guard turned the loud case into a quiet one.

## The maintainer's fix

Keith Hall, the maintainer, asked whether it would be simpler to stop dropping the groups in the first place. Two days after my pull request was merged he merged [his own follow-up](https://github.com/fancy-regex/fancy-regex/pull/284). Its description names the root cause: the constructor in `regex-syntax` simplifies `(x){0,0}` to an empty expression, and the capture groups inside disappear with it. His change keeps a slot for each of those groups, so they exist and simply never match, which is how the `regex` crate itself behaves.

Mine went in as the guard against the crash. His went in as the fix for the count. The order was right: mine was small and safe to merge on its own, and his needed a design decision that was his to make.

## The second pull request

The same function had another problem, tracked in an [older issue](https://github.com/fancy-regex/fancy-regex/issues/177) the maintainer had written himself. The parser stored names in a map from name to one index. Declare the same name twice and the second group overwrote the first:

~~~text
(?<a>x)(?<b>y)(?<a>z)
capture_names [None, None, Some("b"), Some("a")]
~~~

Group 1 is named `a` and is reported as unnamed.

[My change](https://github.com/fancy-regex/fancy-regex/pull/288) made the map hold a list of indexes per name, in declaration order. `capture_names()` labels every one of them. A backreference by name still resolves to the last group with that name, so matching behaviour does not change.

The review asked for one change. In my first version a subroutine call by name, `\g<a>`, also resolved to the last group. The maintainer pointed at a TODO in the parser that said the opposite: when several groups share a name, a subroutine call should not resolve at all, and the analyzer should report it. He was right, and it meant the left-recursion check could go on looking at one group per call. I updated the pull request, and it was merged a day and six hours after I opened it.

## What I took from it

**A guard and a fix are different things.** `get_mut` instead of `[]` is correct Rust and it stops the crash. It does not make the function return the right answer. If a value can be out of range, the useful question is why the two sides disagree, not how to survive the disagreement.

**State the contract before touching the code.** If I had written down "one entry per group, in group order" first, I would have tested it with a zero-repeated group followed by a second group, and I would have found the reviewer's case myself.

**"It matches how the neighbouring code behaves" is a weak argument.** `Captures::name()` tolerated the stale index, so I made `capture_names()` tolerate it too. Both were tolerating the same underlying mistake.

**Read the TODOs near the code you change.** The maintainer had already decided how ambiguous subroutine calls should behave and had left a note in the parser. My first version ignored the note.

**Small pull requests leave room for the maintainer's better one.** The guard took twelve days from opening to merge and the discussion under it produced the real fix. I count that as a good outcome for a three-line diff.
