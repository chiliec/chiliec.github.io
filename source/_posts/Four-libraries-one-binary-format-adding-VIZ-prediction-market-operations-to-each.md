---
title: "Four libraries, one binary format: adding VIZ prediction-market operations to each"
date: 2026-11-10 21:20:00
tags: [blockchain, typescript, swift, serialization, retrospective]
categories:
---
The VIZ blockchain's HF14 hardfork adds 23 prediction-market operations that a client can broadcast. Four client libraries have to serialize them byte for byte: TypeScript, Swift, Python and JavaScript. Two of those were already done upstream, so I wrote them twice, on 2026-10-10 and 2026-10-11. A shared set of 23 hex vectors caught one wrong assumption I had written into the Swift plan. <!-- more -->

## Is it live?

The node source sets the mainnet activation time for HF14 to 2026-08-28 00:00 UTC. Later docs in the same repository call that date "already in the past". I did not query a mainnet node for this post, so read "live" as "scheduled in the code and treated as past by the docs". The libraries do not depend on it. They only build bytes.

## Four libraries, three starting points

The Python library ([viz-python-lib](https://github.com/VIZ-Blockchain/viz-python-lib)) got the 23 serializers in August, with a test file of byte-exact expected hex. Its header says:

~~~python
# Do not "fix" a failing hex without re-checking the node
# struct — a mismatch means a real consensus divergence.
~~~

The JavaScript library ([viz-js-lib](https://github.com/VIZ-Blockchain/viz-js-lib)) had them in upstream 0.18.2 on 2026-09-28. My own checkout was a stale fork at 0.12.7, so I did not touch it. I used 0.18.2 as a reference implementation.

That left [@viz-cx/core](https://github.com/viz-cx/ts-core) (TypeScript) and [viz-swift-lib](https://github.com/VIZ-Blockchain/viz-swift-lib). I opened both PRs on 2026-10-09 and merged them on 2026-10-11 ([ts-core #19](https://github.com/viz-cx/ts-core/pull/19), [viz-swift-lib #4](https://github.com/VIZ-Blockchain/viz-swift-lib/pull/4)).

The test file in the Python repo is the center of this. I copied its 23 `(name, input, hex)` tuples into a JSON fixture for TypeScript and into XCTest cases for Swift. The tests have no network, no node and no signing. Each one serializes an operation and compares hex.

## Where the languages disagreed

**Integer widths.** `pm_place_bet` has a `side` field that the node declares as a signed 8-bit integer, and `-1` is its default. The Swift struct has `Int8` and `Int16` and the compiler does the work. TypeScript has only `number`, so I added an `int8` field type that writes `value & 0xff`. A first version let `200` through silently. A follow-up commit in the same PR is called "int8 range check", and a test asserts that `-1` becomes `ff` and `200` throws. `outcome_index` is `int16` in most operations and `uint8` in one virtual operation, so I could not copy a width from the neighbouring field.

**Fixed-size hashes.** `pm_commit_bet` carries a SHA-256 commitment. On the wire it is 32 raw bytes. In JSON it is 64 hex characters. A new `sha256` field type in TypeScript decodes the hex and throws on anything that is not 64 characters. In Swift the field is `Data`, and the doc comment says "32 bytes". The node validates, and I did not add a check there.

**Defaults.** This one is not a wire bug, but it is a disagreement. I gave `PmLeverageOpen.outcomeIndex` the same default as `pm_place_bet`, which is `-1`. The node declares it as `int16_t outcome_index = 0`, because leverage is binary-only. The fix commit says "-1 is the pm_place_bet/pm_reveal_bet default and was over-generalized". A default changes the bytes when the caller does not pass a value, so it belongs to the format.

**Field order.** It showed up in the JavaScript and Python libraries rather than in mine. On 2026-08-21 both got a commit that moves four committee and dispute vote caps out of the base hardfork 9 chain-properties struct and to the end of the new HF14 one. The JS source comment says it plainly: "the field order IS the wire format here." The hardfork 9 layout was already live and had to stay as it was.

## What the vector caught

Optional fields are a flag byte, `0` or `1`, and then the value. `pm_oracle_update` has seven of them. I knew this was a trap, because I had hit it in Swift in 2021 and [written about it](/post/Porting-a-Swift-blockchain-SDK-to-a-sibling-chain/). The library already had an `Optional` extension that writes the flag. My plan for the Swift PR said:

~~~text
PmOracleUpdate optionals are plain `T?` — `Optional: VIZEncodable`
already emits the flag byte.
~~~

That is the same assumption I made five years earlier. Synthesized `Encodable` calls `encodeIfPresent` for optional properties, so the extension never runs. The merged code has an explicit encoder instead:

~~~swift
// Synthesized Codable uses encodeIfPresent, which drops the optional flag byte;
// write the fields explicitly so `nil` → 0x00 and `value` → 0x01 + value.
public func binaryEncode(to encoder: VIZEncoder) throws {
    try encoder.encode(owner)
    try encoder.encode(insuranceDelta)
    ...
}
~~~

The `pm_oracle_update` vector is a good test of this. `insurance_delta` and `fixed_fee` are set, `fee_percent` and the three string fields are null, and `auto_accept` is `false`. The expected hex ends in `…000000010000`. That is three null flags, then `01 00` for a present `false`, then the empty extensions byte. Dropping the flags shifts everything after the first optional, as it did in 2021.

I did not keep the failing run, so the git history shows only the fix and the plan's wrong line. The session notes say the same.

## Release mechanics

Swift is a tag and a GitHub release. Merging PR #4 at 04:42 UTC on 2026-10-11 was followed by release 0.2.0 at 04:43. The leverage default fix went in before that merge. TypeScript uses changesets. Merging a PR with a changeset makes a bot open a "Version Packages" PR. Merging that publishes `@viz-cx/core` 0.8.0, which npm lists at 04:46 UTC the same day. For the library user the whole point is that they get a typed `pmPlaceBet` and the bytes are right. I did not add typed wrappers for the 39 read methods. The Swift client only routes `prediction_market_api` calls by name.

## What I would do differently

The 23 vectors came from the Python repo, which came from a PHP library, which was checked against the node's C++ struct definitions. That is a chain of copies. If the first one was wrong, all four libraries would agree and still be wrong. I would add a test in the node repository that emits the hex, so the vectors have one owner.

I would also write the optional-field rule into the Swift library's own contributing notes instead of relying on my memory. I forgot it once, and the only reason I did not ship it is that the vectors did not.
