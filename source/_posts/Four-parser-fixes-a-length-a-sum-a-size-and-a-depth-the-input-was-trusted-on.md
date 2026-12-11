---
title: "Four parser fixes: a length, a sum, a size and a depth the input was trusted on"
date: 2026-11-06 19:10:00
tags: [go, rust, security, fuzzing, parsing, open-source]
categories:
---
A binary format describes itself. A PDF stream says how long it is, a font says where its tables start, a protobuf message says that another message is nested inside it. In September and October I fixed four parsers in three libraries, two in Go and one in Rust, that took such a statement from the input and acted on it before checking it against anything. Each could be crashed by a file of a few hundred bytes. <!-- more -->

This is the same family as the [H.264 decoder bugs](/post/Fuzzing-an-H-264-decoder-in-Go-an-out-of-memory-a-panic-and-a-hang/) I wrote about earlier, where the first of three bugs was an allocation sized by the file.

## A length: nine gigabytes for a 485-byte PDF

[gxpdf](https://github.com/coregx/gxpdf) is a PDF library for Go. A PDF stream object carries a `/Length` entry, and the parser used it like this:

~~~go
length := dict.GetInteger("Length")
content := make([]byte, length)
n, err := io.ReadFull(reader, content)
~~~

The buffer is sized before a single byte of the stream is read. A 485-byte file whose stream declares `/Length 9000000000` ends the process:

~~~
runtime: out of memory: cannot allocate 9000976384-byte block
fatal error: out of memory
~~~

In Go this is not a panic that a caller can recover from. The process is gone.

[The fix](https://github.com/coregx/gxpdf/pull/92) lets the data decide the size of the buffer and uses the declared length only as an upper bound:

~~~go
content, err := io.ReadAll(io.LimitReader(reader, length))
if err != nil {
    return nil, fmt.Errorf("failed to read stream content: %w", err)
}
if int64(len(content)) != length {
    return nil, fmt.Errorf("expected %d bytes, got %d", length, len(content))
}
~~~

`io.ReadAll` grows its buffer as bytes arrive. A stream that claims nine gigabytes and holds 214 bytes now costs 214 bytes and returns `expected 9000000000 bytes, got 214`. A valid stream reads exactly as before.

The review made this change three times as large and a good deal better. The maintainer found the same two lines in two more places, both in the cross-reference stream code, and one of them runs when a PDF that uses a cross-reference stream (PDF 1.5 and later) is opened. So my fix had closed the path that needs a page to be read and left open the one that needs only `Open`.

The second round was about my tests, and both findings were fair:

- My fuzz target called `ExtractTextFromPage(0)`. Pages are numbered from 1, so the fuzzer never reached a content stream. It also wrapped the call in `recover()`, which hides exactly the panics a fuzzer is for.
- My regression tests checked the error message. On the old code they failed, but for a weak reason. The operating system hands out a nine-gigabyte buffer lazily, so in a single test the old code could get its allocation, fail to fill it, and return a different error. The test noticed the wording, not the memory.

The tests now measure what they are about:

~~~go
func assertSmallAlloc(t *testing.T, fn func()) {
    t.Helper()
    var before, after runtime.MemStats
    runtime.GC()
    runtime.ReadMemStats(&before)
    fn()
    runtime.ReadMemStats(&after)
    if grew := after.TotalAlloc - before.TotalAlloc; grew > 64<<20 {
        t.Fatalf("allocated %d bytes for a tiny stream", grew)
    }
}
~~~

Against the old parser each of the three tests fails with `allocated 9000004520 bytes for a tiny stream`. Before merging, the maintainer ran the old and new parser over 810 PDFs from several projects' test data and compared errors, page counts and text. They were identical. From opening to merge this took 46 days.

## A sum: the check that wrapped

The same library reads TrueType fonts embedded in a PDF. Each table in a font has an offset and a length, both 32-bit and both from the file. The bounds check was there:

~~~go
if table.Offset+table.Length > uint32(len(data)) {
    return fmt.Errorf("table offset/length out of bounds")
}
table.Data = data[table.Offset : table.Offset+table.Length]
~~~

The addition is done in `uint32`. With `Offset = 0xFFFFFFFF` and `Length = 2` the sum wraps to 1, which is less than the length of any real file, and the check passes. The slice expression on the next line then panics:

~~~
panic: runtime error: slice bounds out of range [4294967295:1]
~~~

[The fix](https://github.com/coregx/gxpdf/pull/93) compares without adding:

~~~go
dataLen := uint32(len(data))
if table.Offset > dataLen || table.Length > dataLen-table.Offset {
    return fmt.Errorf("table offset/length out of bounds")
}
~~~

The subtraction runs only after the first comparison has shown that `Offset` is not larger than `dataLen`, so it cannot go below zero. This is the standard way to write the check, and it is one line longer than the wrong way. The code even had a linter suppression on that line, with a comment that the file size is typically under 2 GB. The file size was never the problem. The two numbers read from the file were.

## A size: eight bytes that were assumed

[gopacket](https://github.com/gopacket/gopacket) decodes network packets, and USB captures are one of its link types. The decoder for a USB setup packet began:

~~~go
func (m *USBRequestBlockSetup) DecodeFromBytes(data []byte, df gopacket.DecodeFeedback) error {
    m.RequestType = data[0]
    m.Request = USBRequestBlockSetupRequest(data[1])
    m.Value = binary.LittleEndian.Uint16(data[2:4])
~~~

A setup packet is eight bytes, so the code reads eight bytes. Nothing says the capture contains them. I found this one by fuzzing the layer decoders.

Here the format does not declare a length at all. The trust is in the fixed layout. The other USB decoders in the same file start with a length check, such as `if len(data) < 40` in the main USB decoder. This one had been missed.

[The fix](https://github.com/gopacket/gopacket/pull/169) is the same guard the neighbours have:

~~~go
if len(data) < 8 {
    df.SetTruncated()
    return errors.New("USBRequestBlockSetup < 8 bytes")
}
~~~

gopacket's higher-level parser recovers from panics in decoders and turns them into errors, which softens this. A caller that uses the decoder directly gets the panic. Four lines of fix, and it was merged a month later.

## A depth: 100,000 messages inside each other

[micropb](https://github.com/YuhanLiin/micropb) is a protobuf library for embedded Rust. A protobuf message may contain a field of its own type, as trees and expression nodes do. On the wire each level is a tag, a length and the inner message. The generated decoder handled a nested message by calling the decoder for it, which is one stack frame per level:

~~~
decoding 100000 nested levels via decode_len_delimited, 394453 bytes

thread 'main' has overflowed its stack
fatal runtime error: stack overflow, aborting
~~~

A 400 KB input ends the process on a desktop with an 8 MB stack, and an embedded target with a small stack needs far less. A stack overflow is an abort. There is nothing to catch.

I filed it as an issue with the reproduction and asked how the limit should be configured. The maintainer answered with the design: a depth counter in the decoder, a public limit that defaults to 100, the same as prost, a wrapper function the generated code calls for every message field, and a reset of the counter on error. [The pull request](https://github.com/YuhanLiin/micropb/pull/46) implements that:

~~~rust
if self.depth >= self.nesting_limit {
    self.depth = 0;
    return Err(DecodeError::NestingLimit);
}
self.depth += 1;
let res = msg.decode_len_delimited(self);
match res {
    Ok(()) => self.depth -= 1,
    Err(_) => self.depth = 0,
}
res
~~~

A hundred levels decode, a hundred and one return `NestingLimit`, and the 100,000-level input that used to abort returns the same error.

The review changed how the check is switched off. The first plan was a `no-nesting-limit` feature for users who want no overhead. The maintainer then asked to turn it around: Cargo features are meant to be additive, so the check became a `nesting-limit` feature that is on by default. That had a side effect I only found by trying to test it. The crate lists itself as a dev-dependency, with default features, so in tests the limit was always on and `cargo test --no-default-features` could never run the code without it. The dev-dependency now lists its features explicitly.

## The same sentence four times

| Parser | What the input said | What happened | Fix |
|---|---|---|---|
| gxpdf streams | "I am 9 GB long" | out of memory | read what is there, then compare |
| gxpdf fonts | "my table is at 4 GB, length 2" | slice panic | compare without adding |
| gopacket USB | nothing, 8 bytes assumed | index panic | check the length first |
| micropb | "another message inside" ×100,000 | stack overflow | count the depth |

None of these needed a clever input. In each case the parser had a number from the file and a resource of its own, memory or a slice or the stack, and spent the resource before comparing the number with what was really there.

When I read a parser now, I look for three things. A `make` or `Vec::with_capacity` whose size comes from the input. Arithmetic on two input values inside a bounds check. And recursion whose depth the input controls. Then I write the test that the review on the first of these taught me to write: one that measures the resource, not the error message.
