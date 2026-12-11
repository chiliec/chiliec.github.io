---
title: "Parsed without an error, and wrong: six fixes in five libraries"
date: 2026-11-25 20:10:00
tags: [go, rust, parsing, open-source]
categories:
---
A parser that rejects good input gets a bug report the same day. A parser that accepts bad input and returns a plausible value can stay that way for years, because nothing fails. Between August and November six of my fixes for the second kind were merged into five libraries: a trading client, two NEAR amount crates, a jq implementation and an Hjson decoder. In each one the input was malformed or unusual, the call succeeded, and the value that came back was wrong. <!-- more -->

## A price that parsed to zero

[go-hyperliquid](https://github.com/sonirico/go-hyperliquid) is a Go client for the Hyperliquid exchange. The API sends prices and sizes as strings, and the client had one helper to convert them:

~~~go
func parseFloat(s string) float64 {
    f, _ := strconv.ParseFloat(s, 64)
    return f
}
~~~

The error is discarded, so any string that is not a number becomes `0.0`. For a value that is only displayed, that is a reasonable default. Two callers did more than display it.

`SlippagePrice` computes the limit for a market order from the current mid price. A mid price that failed to parse became zero, and the limit was computed from zero. `MarketClose` read the size of the open position the same way, so an unparseable size became a close order for nothing.

I never saw the API return a malformed number. The point of [the fix](https://github.com/sonirico/go-hyperliquid/pull/172) is that if it ever does, the caller should hear about it before an order is built. Both functions already returned an `error`, so the change was a second helper that returns one too, used at those two call sites:

~~~go
price, err = parseFloatStrict(midPriceStr)
if err != nil {
    return 0, fmt.Errorf("invalid mid price %q for coin %s: %w", midPriceStr, name, err)
}
~~~

The original `parseFloat` stays for the display path. The test asserts both halves: the strict version rejects `""`, `"abc"`, `"1.2.3"` and `" "`, and the old version returns zero for each of them. It was merged 36 minutes after I opened it.

## A plus sign in the fraction

[near-token-rs](https://github.com/near/near-token-rs) and [near-gas-rs](https://github.com/near/near-gas-rs) parse human-readable amounts such as `1.5 NEAR`. They share a function, `parse_decimal_number`, which splits the string at the dot and parses each half as an unsigned integer.

Rust's integer parsing accepts a leading `+`. That is documented and usually harmless. Here it meant this:

~~~text
"+5"    -> 5
"1.+5"  -> 1.05
~~~

The second line is the interesting one. The fractional part is the string `+5`. It parses to 5, and its length is two characters, so it is placed as a two-digit fraction: five hundredths. A typo in an amount did not fail. It produced a different amount.

The fix is a check before either half is parsed:

~~~rust
if whole.starts_with(['+', '-']) || fractional.starts_with(['+', '-']) {
    return Err(DecimalNumberParsingError::InvalidNumber(s.to_owned()));
}
~~~

The minus sign was already rejected by the unsigned parse. Including it in the guard keeps one error for both. The same patch went to both crates ([token](https://github.com/near/near-token-rs/pull/28), [gas](https://github.com/near/near-gas-rs/pull/38)). The maintainer confirmed that `1.+5 NEAR` was accepted as `1.05 NEAR` and merged both within two hours.

## An index that was folded away

[gojq](https://github.com/itchyny/gojq) is a Go implementation of jq. In jq, indexing a number is an error: `1[0]` fails with "expected an array". In gojq this did not:

~~~text
$ gojq -n '-1[0]'
-1
$ gojq -n '1 - -1[0]'
2
~~~

The parser reads `-1[0]` as minus applied to `1[0]`. The compiler has an optimisation for minus applied to a number literal: it folds the two into a negative constant at compile time. To decide whether the operand is a literal, it asked the term for its type. The type was "number". The `[0]` is stored separately, as a suffix on the term, and the check did not look at suffixes. So the index was dropped and the expression became the constant −1.

A second helper had the same gap, which made `.[1[0]]` index with 1.

[The fix](https://github.com/itchyny/gojq/pull/312) is one condition in each helper:

~~~go
func (e *Term) toNumber() any {
    if e.Type == TermTypeNumber && len(e.SuffixList) == 0 {
        return toNumber(e.Number)
    }
    return nil
}
~~~

With suffixes present the helpers return nil, the fold does not happen, and the expression goes through normal evaluation, where the existing error is raised.

## A number with nothing after the point

[Hjson](https://hjson.github.io/) is a configuration format with unquoted strings. A value that looks like a number is a number, and anything else is a string. So the grammar for numbers decides the type of every bare value.

By that grammar `1.` is not a number: a fraction needs at least one digit. It should decode as the string `"1."`. In [hjson-go](https://github.com/hjson/hjson-go) the result depended on the destination. Decoding into a plain map returned "Internal error". Decoding into an `OrderedMap` returned the number 1.

The number parser had consumed the dot without requiring a digit after it. The exponent part already had that check, and a test named `TestExponentNeedsDigits`. [The fix](https://github.com/hjson/hjson-go/pull/96) adds the matching check for the fraction and a `TestFractionNeedsDigits` beside it. Now `1.`, `1.e2` and `-1.` are strings for both destinations.

The maintainer merged it with a note about a consequence I had not listed. The encoder uses the same number test to decide whether a string needs quotes. After the fix it writes the string `"1."` without quotes, and an older version of the library reading that file would hit the old bug. He judged the risk acceptable. It is a good example of how a parser fix in a format with unquoted values is also an encoder change.

## Two escapes that are one character

The same library decoded `\uXXXX` escapes one at a time. That is correct for most characters. Characters outside the Basic Multilingual Plane, which includes every emoji, are written by JSON encoders as two escapes, a surrogate pair:

~~~text
"\ud83d\ude00"   →   😀
~~~

Each half alone is not a valid character. Decoded separately, each became U+FFFD, the replacement character. A file written by a JSON encoder and read by hjson-go lost its emoji and gained two `�` in place of each, with no error.

[The fix](https://github.com/hjson/hjson-go/pull/84) looks ahead: if a `\u` escape is a high surrogate and the next six bytes are a `\u` escape for a low surrogate, the two are combined into one character. That matches what Go's `encoding/json` does.

My tests also pinned the behaviour for a lone surrogate, which I left as U+FFFD because `encoding/json` does that too. The maintainer moved the tests into the shared asset files that all Hjson implementations use, and removed the lone-surrogate cases. His reason: that output is not really desired, and could be considered a bug. He also pointed out that `encoding/json` version 2 rejects such input, and that he did not want to make that breaking change in Hjson. So the behaviour stays, but no test promises it. I had been about to turn an accident into a contract.

## What the six have in common

**The standard library was more lenient than the format.** `strconv.ParseFloat` with the error dropped, Rust's `parse` accepting `+`, a rune conversion that takes any 16-bit value. Each is fine in isolation. The format built on top was stricter, and nobody wrote the difference down as a check.

**The wrong value was plausible.** Zero is a number. 1.05 is an amount. −1 is a result. `�` is a character. None of them looks like a failure in a log or a test that only checks "no error".

**A neighbour already had the check.** The exponent rejected a missing digit and the fraction did not. The unsigned parse rejected `-` and accepted `+`. One caller needed strictness and shared a helper with one that did not. In each case the fix was to make the lenient path as strict as the one next to it.

**The tests that found them assert a rejection.** Every project had tests for valid input. The cases that mattered were inputs that should fail, and the assertion that they do. I wrote about the allocation side of the same habit in [four parser fixes](/post/Four-parser-fixes-a-length-a-sum-a-size-and-a-depth-the-input-was-trusted-on/). This is the value side: for every parser, write down three strings that must not parse, and check that they do not.
