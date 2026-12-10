---
title: "Porting a Swift blockchain SDK to a sibling chain: three constants and one missing byte"
date: 2026-11-16 14:00:00
tags: [swift, codable, blockchain, retrospective]
categories:
---
In February 2021 I needed a Swift client for the [VIZ blockchain](https://github.com/VIZ-Blockchain) and could not find one. There was a good one for a sibling chain: `swift-hive`, which descends from Johan Nordberg's 2018 `swift-steem`. VIZ shares that family's transaction format, so I forked it. The result is [viz-swift-lib](https://github.com/VIZ-Blockchain/viz-swift-lib). The port took two commits. The bug that followed took a day and came down to one byte per optional field. <!-- more -->

## The port: 39 files, mostly names

The commit is called "Update for VIZ": 39 files, 607 lines added, 805 removed. Most of that is the rename from `Steem` to `VIZ` in type names and tests. The parts that change behaviour are small.

**Chain ID.** Every signature covers the chain ID followed by the serialized transaction, so a transaction signed for one chain is invalid on another. It is one constant:

~~~swift
fileprivate let mainNetId = Data(hexEncoded: "2040effda178d4fffff5eab7a915d4019879f5205cc5392e4bcced2b6edda0cd")
~~~

**Asset symbols.** `STEEM` and `SBD` became `VIZ`. With the second token gone, the `Price` type that converted between the two went too.

**Address prefix.** Public keys are printed with a chain prefix, so `STM…` became `VIZ…`.

**Operations.** This is where the chains really differ. VIZ has no internal market, so limit orders and price feeds were deleted. It has things the parent chain does not: awards, invites, paid subscriptions, account sales. I added fifteen new operation IDs and implemented one of them properly, `Award`, because that was what I needed. The rest decoded to `Operation.Unknown()`.

That last choice was right for week one and it stayed too long. Decoding an unknown operation without crashing is what lets a client read arbitrary blocks. But "decodes to Unknown" looks like support in a diff. More than two dozen operation IDs still decode that way today. The difference is that since 2026 a test pins exactly which ones.

The same day I submitted the package to the [Swift Package Index](https://github.com/SwiftPackageIndex/PackageList/pull/952).

## The bug: optionals that never said they were optional

A month in, I wrote an integration test for `account_update`, the operation that changes an account's keys. The node rejected the transaction.

The operation has three optional authorities. In the chain's binary format an optional is a flag byte, `0` or `1`, followed by the value if the flag is `1`. The library already had exactly that:

~~~swift
extension Optional: VIZEncodable where Wrapped: VIZEncodable {
    public func binaryEncode(to encoder: VIZEncoder) throws {
        if let value = self {
            encoder.data.append(1)
            try encoder.encode(value)
        } else {
            encoder.data.append(0)
        }
    }
}
~~~

It was never called for these fields. The struct used synthesized `Encodable`, and for an optional property the compiler generates `encodeIfPresent`. With `nil` it calls nothing. With a value it unwraps first and encodes the wrapped value directly. Either way the encoder never sees an `Optional`, so no flag byte is written. A JSON encoder is happy with that, since a missing key is a fine way to say "nil". A positional binary format is not: every field after the first optional is read from the wrong offset.

The fix I shipped makes the flag an ordinary field:

~~~swift
public struct AccountUpdate: OperationType, Equatable {
    public var account: String
    public var masterIsSet: Bool
    public var master: Authority?
    public var activeIsSet: Bool
    public var active: Authority?
    public var regularIsSet: Bool
    public var regular: Authority?
    public var memoKey: PublicKey
    public var jsonMetadata: String
    …
}
~~~

The initializer sets each flag from `master != nil` and so on, so callers never touch them.

The git history shows how I got there, in five commits on 30 March 2021: a failing test, a flag for `master`, flags for the other two, and then a commit called "Update parameters order". At first the flags were declared *after* their values. Synthesized `Encodable` writes properties in declaration order, so the bytes were all present and in the wrong sequence. In a binary `Codable` format, property order is the wire format. Reordering a struct for readability is a protocol change.

It is not the prettiest fix. A manual `encode(to:)` would keep the flags out of the public type. But it is obvious at the call site, it has been correct for five years, and it is pinned by tests.

## A test that can only pass once

The final commit that day changes the test's assertion. Changing an account's master key is rate limited by the chain, so after one successful run the next one fails with `CHAIN_MASTER_UPDATE_LIMIT`. The test now treats that error as a pass: it proves the node parsed the transaction and got as far as business rules, which is what the test is about.

An integration test against a live chain measures the chain's state as well as your code. That is part of why CI now runs unit tests only, and why the binary encoding is covered by fixtures that need no network.

## Three years later: deleting the crypto

The fork came with a vendored `secp256k1` target. In February 2024 I replaced it with a Swift package dependency. That one commit removes 7,964 lines and adds 226. The same week the repository got its first GitHub Actions test run, three years after the fork.

Vendored cryptography in a library that signs transfers is code nobody reviews and nobody updates. It was the largest change I made to the library by line count and the one I am most sure about.

## What I would repeat

Forking was the right call. The serializer, key handling and JSON-RPC client were written by someone who knew the format well, and the port was two commits. Everything I had to fix afterwards sat where the two chains differ, which is where a fork gives you no help.

What I would change is the order. Tests for the binary encoding of every operation should have come in 2021, not five years later. When the chain [renamed witnesses to validators](/post/Renaming-a-public-Swift-API-without-breaking-anyone/) in 2026, those tests are what made a rename across the whole public API a calm change.
