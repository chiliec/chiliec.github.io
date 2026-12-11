---
title: "252 comes back as 251: rounding down twice in node-canvas"
date: 2026-11-15 19:35:00
tags: [cpp, javascript, canvas, numerics, open-source]
categories:
---
[node-canvas](https://github.com/Automattic/node-canvas) implements the browser Canvas API for Node.js on top of the Cairo graphics library. An issue from 2021 reported that writing a semi-transparent pixel and reading it straight back gave different colour values: `[252, 252, 252, 252]` went in and `[251, 251, 251, 252]` came out. [The fix](https://github.com/Automattic/node-canvas/pull/2622) replaced four lines of floating-point arithmetic with three lines of integer arithmetic. <!-- more -->

## Premultiplied alpha

The Canvas API gives you pixels as four separate numbers: red, green, blue and alpha, each from 0 to 255. Cairo stores them differently. Each colour channel is multiplied by the alpha first:

~~~text
stored = colour × alpha / 255
~~~

This is called premultiplied alpha, and graphics libraries use it because it makes blending cheaper and more correct. The cost is paid at the boundary. `putImageData` has to multiply on the way in, and `getImageData` has to divide on the way out.

Neither step is exact. The stored value is an integer, so the multiplication rounds. For our pixel:

~~~text
252 × 252 / 255 = 249.02  →  stored as 249
~~~

Going back:

~~~text
249 × 255 / 252 = 251.96
~~~

The true answer was 252 and the arithmetic lands at 251.96. Close enough that rounding to the nearest integer recovers it.

## Truncating instead of rounding

The code did not round to the nearest integer:

~~~cpp
float alphaR = (float)255 / a;
dst[bx + 0] = (int)((float)r * alphaR);
dst[bx + 1] = (int)((float)g * alphaR);
dst[bx + 2] = (int)((float)b * alphaR);
~~~

A cast from `float` to `int` in C++ drops the fraction. 251.96 becomes 251.

The stored value had already been rounded down on the way in. Dividing it back gives a result that is usually slightly below the original. Truncating pushes it down again. Two roundings in the same direction, and the second one turns a near miss into an off-by-one for most inputs.

## The fix was already in the codebase

node-canvas has a second place where it converts premultiplied pixels back: PNG export. That code used integer arithmetic with rounding:

~~~cpp
(c * 255 + a / 2) / a
~~~

Adding half the divisor before an integer division rounds to nearest instead of down. I used the same formula in `getImageData`:

~~~cpp
dst[bx + 0] = (r * 255 + a / 2) / a;
dst[bx + 1] = (g * 255 + a / 2) / a;
dst[bx + 2] = (b * 255 + a / 2) / a;
~~~

For the example: (249 × 255 + 126) / 252 = 63621 / 252 = 252.

Besides fixing the result, this makes the two paths agree. Before, saving a canvas to PNG and reading its pixels with `getImageData` could give different colours for the same pixel. Fully opaque and fully transparent pixels take an existing fast path and are not affected.

## Measuring instead of arguing

"Rounding is better than truncating" sounds obviously true, and a reviewer can still reasonably ask whether it makes any pixel worse. The input space is small enough to answer that completely.

There are 256 colour values and 254 alpha values that are neither 0 nor 255. That is 65,024 combinations. I ran every one through premultiply and un-premultiply, with the old formula and with the new one, and counted how many came back exactly:

| | Exact round-trips out of 65,024 |
|---|---|
| Truncating (before) | 1,450 |
| Rounding (after) | 17,369 |

And no combination gets further from its original value than it was before.

The second number is the interesting one. Twelve times better, and still only about a quarter. The rest is not a bug.

## The part that cannot be fixed

At alpha 2, the stored colour is `colour × 2 / 255`. That can only be 0, 1 or 2. All 256 colour values are squeezed into three. Whatever formula converts them back, it can produce at most three different results.

The lower the alpha, the fewer distinct colours survive. This is information destroyed by the premultiplied format itself, before `getImageData` is ever called. The regression test includes a case that shows it:

~~~js
ctx.putImageData(createImageData(new Uint8ClampedArray([255, 128, 1, 2]), 1), 0, 0)
assert.deepEqual(Array.from(ctx.getImageData(0, 0, 1, 1).data), [255, 128, 0, 2])
~~~

Red 255 and green 128 come back intact. Blue 1 comes back as 0, because 1 × 2 / 255 stores as zero and nothing can recover it. The test asserts the lossy result on purpose. It documents what the function can promise.

Browsers have the same limitation. The Canvas specification warns that pixels written with `putImageData` may come back from `getImageData` with different values, for this reason.

I put that distinction in the pull request: the change fixes the avoidable error and not the unavoidable one. A description that only said "fixes round-trip" would have invited the question of why three quarters of pixels still do not round-trip.

## Why integers

The old code used `float`, which is the natural thing to reach for when a formula has a division in it. Here it was the less precise choice, and not because of the truncation alone. The whole computation is about 8-bit integers. `r * 255` fits easily in an `int`. Integer division with a rounding term gives the exactly rounded result with no intermediate representation error, and it is the same on every platform.

When inputs and outputs are small integers, I now try integer arithmetic first and only go to floating point if the integers do not fit.

## Fifty-four days

The issue was opened in November 2021. My pull request was opened on 20 September and merged on 13 November, with a one-line review: "Great, thank you."

Nothing happened in between and nothing needed to. The description contained the cause, the formula and where it came from, the exhaustive count, and the test command with its output before and after. When the maintainer had time to look, everything needed for the decision was on one screen.

## Summary

- A lossy conversion in each direction is normal. Check that the two do not lose in the same direction.
- `(int)` on a float truncates. For a rounded integer division, `(n + d / 2) / d` needs no float at all.
- If the input space is 65,024 values, test all of them and report the count.
- Say what the fix does not fix, and why that part is not fixable.
