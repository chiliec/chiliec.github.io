---
title: "Two decimal bugs in apd: an aliased Floor and a rounding mode that was ignored"
date: 2026-10-27 21:00:00
tags: [go, numerics, open-source, testing]
categories:
---
[apd](https://github.com/cockroachdb/apd) is the arbitrary-precision decimal library behind CockroachDB's `DECIMAL` type. On 22 October two of my fixes were merged into it within half an hour of each other. In one, `Floor(-0.01)` returned `-0`. In the other, rounding `0.002` up to one decimal place returned `0.0`. Each was wrong for a narrow band of small numbers and right everywhere else, and in each the existing tests stopped one digit short of the bug. <!-- more -->

## Floor that depended on where you put the result

apd follows the calling style of Go's `math/big`: the destination is an argument, and it may be the same variable as the operand.

~~~go
x := apd.New(-1, -2) // -0.01
ctx.Floor(x, x)      // x should now be -1
~~~

Floor of −0.01 is −1. With a separate destination the library returned −1. With `x` as both operand and destination it returned −0. `Ceil` had the mirror problem: 0.01 gave 0 instead of 1.

Both functions are built on `Modf`, which splits a decimal into an integer part and a fractional part. `Floor` then looks at the fractional part: if the number is negative and the fraction is not zero, subtract one.

The bug was the order of operations inside `Modf`. It wrote the sign and exponent of the integer part first, and read the operand afterwards. When the integer part and the operand are the same variable, the first step destroys what the second step needs. For numbers below one with leading zeros after the decimal point, a branch set the integer part to zero outright before the fraction had been read. The fraction then came from a zero, so it was zero, so `Floor` saw nothing to subtract.

[The fix](https://github.com/cockroachdb/apd/pull/155) only reorders. Every read of the operand now happens before any write to an output. The arithmetic is unchanged.

## One digit away

The existing tests for `Floor` and `Ceil` already ran in the aliased form. Their inputs included −0.1, 0.1, −0.9 and 0.9, and all passed.

The branch with the early write is taken when there are leading zeros after the point. 0.1 has none. 0.01 has one. I added −0.01 and 0.01 to the tables, and changed the `Modf` test so that every existing case also runs with the integer part aliased to the input and with the fractional part aliased to the input. On master, 29 subtests failed.

That is the pattern for testing any API where outputs may alias inputs: do not write new cases, rerun every existing case in each aliased arrangement. The inputs someone already thought were interesting are the right ones.

## A rounding mode that was skipped

The second bug had been open since 2024:

~~~go
ctx := apd.Context{Precision: 100, Rounding: apd.RoundCeiling, ...}
var d apd.Decimal
d.SetString("0.002")
ctx.Quantize(&d, &d, -1)
// got "0.0", want "0.1"
~~~

`Quantize` rounds a number to a given number of decimal places using the context's rounding mode. Ceiling means towards positive infinity, so 0.002 at one decimal place is 0.1. The same call with 1.002 correctly returned 1.1.

The difference is a fast path. When the number is so small that none of its digits reach the target position, the code set the result to zero and returned. That is correct for round-half-up and round-half-even, the modes most people use, because a value that small is far below one half. It is wrong for the modes that do not look at the size of the discarded part at all: ceiling, floor and round-up send any non-zero remainder in their direction.

[My fix](https://github.com/cockroachdb/apd/pull/152) asked the rounding mode whether to add one, the way the normal path does, and a table test covered each mode with positive and negative inputs.

## What the reviewer added

Both pull requests waited a few weeks, and both were approved by the same maintainer with a commit of his own on top. His reviews were better than my descriptions.

For the aliasing fix he traced all three branches of `Modf` for both aliased arrangements. Then he wrote the contract into the documentation: the integer or the fractional output may be the operand itself, and the two outputs must not be the same variable. He also corrected an old comment in the function that said "d < 0" where it meant the absolute value is below one.

For the rounding fix he checked the results against Python's `decimal` module for all eight rounding modes, including signed zeros, and against PostgreSQL's `numeric` for the cases it can express. Everything matched.

He also simplified my code. I had compared the discarded digits with one half before asking the rounding mode. He pointed out that in this branch the discarded value is always below one half, so the comparison always gives the same answer, and passed that answer directly:

~~~go
// The coefficient has fewer digits than diff, so the discarded value is
// below a tenth of a unit in the last place and always less than one half.
// Only sign- or zero-driven rounders (ceiling, floor, up, 05up) can round up.
if c.Rounding.ShouldAddOne(&d.Coeff, d.Negative, -1) {
    d.Coeff.SetInt64(1)
}
~~~

And he corrected my title. I had called it "sub-ULP", meaning smaller than one unit in the last place. The branch fires for values below a tenth of that unit. 0.05 quantized to one decimal place never went through it and had always rounded correctly.

## A cross-check is worth more than a test table

My test table for rounding encoded what I believed the answers were. Where my belief and the code agreed, the test passed. That is weaker than it sounds: a table written by the person who wrote the fix shares that person's misunderstandings.

Comparing against Python and PostgreSQL is a different kind of evidence. They are independent implementations of the same specification, written by other people, used for years. Agreement with them on every rounding mode and both signs says the behaviour is correct, not just consistent with itself.

I could have done that comparison myself before opening the pull request. It is a ten-line script. I now do it for numeric fixes whenever a reference implementation exists.

## What the two bugs share

**Both were fast paths.** An early exit for small numbers, written for the common case, skipped a step that some callers depended on. In one it skipped reading before writing. In the other it skipped the rounding mode.

**Both were invisible with ordinary inputs.** 0.1 worked. 0.05 worked. The failing inputs were one decimal place smaller.

**Both fixes are a few lines and neither changes the arithmetic.** One reorders statements. The other replaces "set to zero" with "ask the rounding mode".

**Neither would have been found by reading.** An early return for tiny values looks like a sensible optimisation, and `integ.Set` before the computation looks like initialisation. They were found by people who tried a small number and looked at the answer.
