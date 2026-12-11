---
title: "Fuzzing an H.264 decoder in Go: an out-of-memory, a panic and a hang"
date: 2026-10-13 20:45:00
tags: [go, fuzzing, video, security, open-source]
categories:
---
[hi264](https://github.com/Eyevinn/hi264) is a pure Go H.264 decoder from Eyevinn. A video decoder reads files that come from somewhere else, so every field in the stream is input an attacker can choose. I pointed Go's built-in fuzzer at the decode path and it found three ways to take the process down: an allocation sized by the file, an index into a slice that was not there, and a loop with no exit. Two pull requests fixed them. The maintainer also caught a wrong number in my first one. <!-- more -->

## The harness

Go has had fuzzing in the standard toolchain since 1.18. The harness is a test function that takes bytes:

~~~go
func FuzzDecodeNALUs(f *testing.F) {
    // Seed with every golden .264 stream.
    ...
    f.Fuzz(func(t *testing.T, data []byte) {
        defer func() {
            if r := recover(); r != nil {
                t.Fatalf("panic on decode: %v", r)
            }
        }()
        nalus := avc.ExtractNalusFromByteStream(data)
        dec := New()
        _, _ = dec.DecodeNALUs(nalus)
        dec2 := New()
        _, _ = dec2.DecodeIDRFrames(nalus)
    })
}
~~~

Two choices matter here. The seeds are the project's own golden streams, real valid H.264. A fuzzer that starts from random bytes spends its time being rejected by the first header check. One that starts from valid streams and flips bits gets deep into the decoder. And the harness ignores errors. A malformed stream is supposed to produce an error. The only failures are a panic, a crash or a hang.

## One: the file decides how much memory to allocate

The picture width and height are stored in the stream's parameter set. The decoder turned them into a macroblock count and allocated one record per macroblock:

~~~go
totalMBs := mbWidth * mbHeight
...
MBs: make([]MBData, totalMBs),
~~~

A stream that claims to be 100000×100000 pixels asks for about 39 million macroblock records. The process dies with `runtime: out of memory`. No real picture data has to follow. The headers are enough.

The standard already bounds this. Every H.264 level has a maximum frame size in macroblocks, and the largest one in the table is 139264. The fix rejects anything above it before allocating:

~~~go
if mbWidth <= 0 || mbHeight <= 0 || mbWidth*mbHeight > maxFrameSizeInMbs {
    return nil, fmt.Errorf("frame size %dx%d mbs exceeds maximum %d",
        mbWidth, mbHeight, maxFrameSizeInMbs)
}
~~~

The check sits in one place, before both entropy-decoding paths, so it covers both.

## Two: predicting from a neighbour that does not exist

Intra prediction fills a 16×16 block from the pixels above it or to its left. A block on the top edge has nothing above. The DC mode handled that. The vertical, horizontal and plane modes did not:

~~~go
case Intra16x16Vertical:
    for y := range 16 {
        for x := range 16 {
            pred[y][x] = top[x]
        }
    }
~~~

A valid encoder never picks vertical prediction for a block in the top row. A malformed stream can, `top` is nil, and the decoder panics with `index out of range [0] with length 0`.

The fix makes `Predict16x16` return an error when a mode needs a neighbour it does not have. Its caller already returned errors, so the new one travels up without further changes.

## The review

The pull request sat for five weeks. When the maintainer came back he apologised for the delay, accepted both fixes, and corrected my comment. I had written that 139264 was the maximum frame size of level 5.2. It is the maximum for levels 6 to 6.2. Level 5.2 allows 36864.

The constant was right and the sentence explaining it was wrong. That matters in a codec. The next person to read the comment would check it against the table in the standard, find a mismatch, and have to work out which of the two to trust. I fixed the comment and the change was merged.

## Three: the loop that never ends

The fuzzer had found one more problem, and I left it out of the first pull request on purpose. Some inputs made the decoder run forever. I described it at the bottom of the description and, on the day the first change was merged, filed it as its own issue with a way to reproduce it.

The cause is in CABAC, the arithmetic coder H.264 uses. One value, `mb_qp_delta`, is stored in unary: a run of ones ended by a zero. The decoder counted ones in a loop until it saw the zero.

When a truncated slice runs out of data, the arithmetic decoder does not stop. It keeps returning the most probable symbol for the current context. If that symbol is a one, the terminating zero never arrives.

The standard limits `mb_qp_delta` to a small range, which for 8-bit video means the unary code can be at most 52 bins long. A longer run can only come from a broken stream:

~~~go
val++
if val > maxVal {
    return 0, fmt.Errorf("mb_qp_delta: unary code longer than %d bins", maxVal)
}
~~~

`maxVal` is 52 for 8-bit video and grows by 6 for each extra bit of depth.

## Testing a hang

A test for an infinite loop cannot just call the function, because the failure mode is that it never returns. The test generates a small valid CABAC frame with the project's own encoder, then decodes every prefix of it, each in a goroutine with a five-second timeout:

~~~go
for n := 1; n < len(idr); n++ {
    done := make(chan struct{})
    go func() {
        defer close(done)
        defer func() { _ = recover() }()
        _, _ = New().DecodeNALUs([][]byte{sps, pps, idr[:n]})
    }()
    select {
    case <-done:
    case <-time.After(5 * time.Second):
        t.Fatalf("decoding the IDR slice truncated to %d of %d bytes hung", n, len(idr))
    }
}
~~~

The choice of frame took some care. The encoder builds a test picture from a small grid of colours. Two smaller grids I tried do not hang at any truncation length, so a test built on them would pass with or without the fix. The grid I used hangs at 14 of 64 bytes on the old code. I wrote that reasoning into the pull request, because a regression test that cannot fail is worse than none.

The second change was merged the day after I opened it.

## What I would repeat

1. **Seed the fuzzer with valid inputs.** The project's golden files were already in the repository.
2. **Treat every length and count in the input as hostile.** If the format's specification gives an upper bound, enforce it before allocating or looping.
3. **Split by failure, not by discovery.** The fuzzer found three bugs in one session. Two had obvious fixes and went together. The third needed care around how the arithmetic decoder reads past the end, so it went separately.
4. **Check that the regression test fails first.** For the hang, the obvious small input did not reproduce it.
5. **Get the citation right.** A comment that quotes a standard is a claim someone will verify.

The first pull request ended with a line saying it was prepared with an AI coding assistant and that I had verified the fixes and tests locally. The maintainer's review dealt with the code and the level table, which is what a review should deal with.
