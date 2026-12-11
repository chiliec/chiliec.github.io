---
title: "Two size calculations in Tarantool: a bloom filter that shrank to 64 bytes and a base64 buffer that was never exact"
date: 2026-11-03 20:35:00
tags: [c, tarantool, open-source, integer-overflow]
categories:
---
[Tarantool](https://github.com/tarantool/tarantool) is an in-memory database written in C. In October I had two fixes merged into it, and both are about a function that answers "how many bytes do I need?" One answered with a number that wrapped around. The other had been a little too big in one mode and a little too small in another since at least 2023. Neither fix changes more than about a dozen lines of source. <!-- more -->

## A bloom filter sized by a 32-bit product

A bloom filter needs a number of bits that depends on how many values it will hold and how many hash functions it uses. Tarantool computed it in one line:

~~~c
uint64_t bit_count = ceil(number_of_values * hash_count / log(2));
~~~

The result is 64-bit and the division is floating point, so it looks safe. But C evaluates `number_of_values * hash_count` first, and it does so in the type of the operands. `number_of_values` is `uint32_t`. `hash_count` is `uint16_t`, which is promoted to a 32-bit integer. The product is computed in 32 bits, wraps if it does not fit, and only then is converted to a double for the division.

The widening on the left side of the `=` comes too late. By then the high bits are gone.

A maintainer [filed the issue](https://github.com/tarantool/tarantool/issues/13558) and suggested how to test it. [The fix](https://github.com/tarantool/tarantool/pull/13559) is a cast on one operand, so that the multiplication itself is 64-bit:

~~~c
uint64_t bit_count = ceil((uint64_t)number_of_values * hash_count /
			  log(2));
~~~

## What the wrap looks like

At a false positive rate of 0.05 the filter uses five hashes per value. A 32-bit integer holds up to 4,294,967,295. Divide that by five and you get the largest value count whose product still fits: 858,993,459.

For exactly that many values the filter is sized correctly at 774,541,056 bytes. Add one more value and the product is 4,294,967,300, which wraps to 4. Four divided by ln 2 is under six bits. The filter comes out at 64 bytes.

A bloom filter that is far too small does not crash and does not return wrong answers. It says "maybe present" for nearly everything, which is always a permitted answer. The database then does the disk reads the filter was supposed to save. It is a performance bug with no error anywhere.

## A test that does not hardcode the answer

The test does not check for a particular size. It checks a property: adding one value must not make the filter smaller.

~~~c
uint32_t count = UINT32_MAX / 5;
struct bloom before, after;
bloom_create(&before, count, 0.05);
bloom_create(&after, count + 1, 0.05);
size_t before_size = bloom_data_size(&before);
size_t after_size = bloom_data_size(&after);
ok(after_size >= before_size,
   "filter size does not decrease (%zu -> %zu bytes)",
   before_size, after_size);
~~~

Without the cast it prints `774541056 -> 64 bytes`. With it, `774541056 -> 774541056 bytes`.

The pull request was merged the morning after I opened it, and the project's bot opened backports to the 3.8 and 3.9 release branches.

## A base64 buffer size that was approximately right

The second fix closed [an issue from June 2023](https://github.com/tarantool/tarantool/issues/8813). `base64_encode_bufsize()` tells a caller how large a buffer to allocate before encoding. It was wrong in both directions, depending on options.

The old calculation:

~~~c
int base64_len = bin_len * 4 / 3;
if ((options & BASE64_NOWRAP) == 0) {
	/* Account '\n' symbols. */
	base64_len += ((base64_len + BASE64_CHARS_PER_LINE - 1)/
		       BASE64_CHARS_PER_LINE);
} else if (bin_len % 3 != 0) {
	base64_len++;
}
if ((options & BASE64_NOPAD) == 0)
	base64_len += 4;
return base64_len;
~~~

In the default mode it rounds the character count down, then rounds the line count up, then adds four for padding whether or not padding is needed. The result is always enough, with a few bytes to spare.

Without padding there is no spare. For one input byte it returned 2. The encoder writes two characters and, if there is room, a terminating NUL. There was no room. For three input bytes it returned 5, the encoder wrote four characters, and there was room for the NUL. So whether the output was a terminated C string depended on the length of the input.

As far as I could see, nothing in the codebase broke because of this. Callers use the returned length and do not rely on the terminator. It was a trap waiting for the first caller who did.

## Making it exact

Base64 is simple enough that the size can be computed exactly:

~~~c
int base64_len;
if ((options & BASE64_NOPAD) == 0)
	base64_len = (bin_len + 2) / 3 * 4;
else
	base64_len = (bin_len * 4 + 2) / 3;
if ((options & BASE64_NOWRAP) == 0)
	base64_len += bin_len / (BASE64_CHARS_PER_LINE / 4 * 3);
return base64_len + 1;
~~~

With padding, every started group of three bytes becomes four characters. Without it, the count is four thirds of the input rounded up. A line is 72 characters, which is 54 input bytes, so there is one newline per 54 bytes. Plus one for the terminator, always.

[The same change](https://github.com/tarantool/tarantool/pull/13226) also adjusts the encoder's tail so that the no-padding case reaches the code that writes the NUL instead of returning early. Now every mode terminates its output when the buffer has room, and the buffer size guarantees it does.

## Testing every length

"Exact" is a claim about every input length, so the test tries every length. For 0 to 200 bytes and all four combinations of the two options, it allocates what the function says, encodes, and checks two things: the encoder used exactly one byte less than the buffer, and that last byte is NUL.

~~~c
if (rc + 1 != buflen || buf[rc] != '\0')
	mismatches++;
~~~

Before the change all four option combinations reported mismatches. After it, none do, and the 30 tests that were already there still pass.

The reviewer noticed a side effect I had not. An existing test scans a whole allocated buffer for a forbidden character. With the old over-estimate, the scan read bytes past the encoded data that had never been written. Memory checkers complained about that. With an exact size there are no such bytes.

He also made small adjustments to satisfy the project's style checker before merging. I had built and run the unit test standalone and said in the description that I had not run the full build. The change was backported to two release branches.

## The pattern

Both functions compute a size, and both had tests. The tests checked that encoding works and that the filter finds what was put in it. They did not check the size function at its edges.

For any function that returns a size, three checks cover most of what goes wrong:

1. **Where does each multiplication happen?** Look at the types of the operands, not the type of the variable the result is stored in.
2. **Is the result monotonic?** More input should never need less space. That one property catches every wraparound.
3. **Is it exact, or only sufficient?** If the comment says "enough", find out by how much, and whether any mode has zero slack.

The second is the cheapest test I know for size arithmetic. It needs no expected values at all.
