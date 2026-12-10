---
title: Typing an untyped blockchain SDK with one registry instead of codegen
date: 2026-09-29 14:15:00
tags: [typescript, api-design, npm]
categories:
---
`viz-js-lib` has no types and takes positional, callback-style arguments. When I wrapped it as `@viz-cx/core` in May 2026, I considered generating types from it. I wrote them by hand instead, as one 67-entry `OperationMap` interface, and every other type in the package is derived from that single file. <!-- more -->

## What I was wrapping

The design notes from the first session put the problem in one line: the library is untyped CommonJS, uses positional arguments, and has no named-argument API. A call looks like `broadcast.transfer(wif, from, to, amount, memo, cb)`. Swap two string arguments and nothing complains. The node does, later, or it accepts the transaction and does something you did not mean.

I laid out three options: a thin wrapper, code generation, and a curated facade. I picked the facade.

## Why not codegen

There was nothing good to generate from. The library has no schema file to read. The field order lives in JavaScript serializer definitions, and the types of the fields (asset, authority, optional public key) live there too. A generator would have to parse that code, and the output would still need hand-written parts: which assets are VIZ and which are SHARES, which account field the client fills in for you.

The operation set is also small and changes slowly. A hard fork adds a few operations. Hand-writing 67 entries is a smaller risk than maintaining a generator for them.

## One registry

The registry commit is from 2026-05-02: `feat: add operation registry as single source of truth`. Each operation is a named-field object type:

~~~ts
export interface OperationMap {
  transfer: {
    from: AccountName;
    to: AccountName;
    amount: AssetInput<'VIZ'>;
    memo?: string;
  };
  withdraw_vesting: {
    account: AccountName;
    vestingShares: AssetInput<'SHARES'>;
  };
  // ...
}

export type OperationName = keyof OperationMap;
export type OperationParams<T extends OperationName> = OperationMap[T];
~~~

Fields are camelCase in TypeScript and snake_case on the wire. One recursive function converts at the serialize boundary, `deepConvertKeys` in `tx.ts`, and nowhere else.

The typed transaction builder uses `OperationParams<T>`, so the generic `tx().op(name, params)` is checked per operation name. The convenience methods are one-liners over `op`. The first `TxBuilder` I wrote never called the library's positional `broadcast.*` functions. It built named operation objects and only used `viz-js-lib` to sign. The positional problem went away because the wire format is named fields anyway.

## Deriving the client from the registry

The client method types come from a 43-line commit the same day, `feat: derive curated method types from operation registry`:

~~~ts
export type CuratedMethod<Op extends OperationName, Implicit extends keyof OperationMap[Op]> =
  (args: Omit<OperationMap[Op], Implicit>) => Promise<TransactionResult>;

transfer:        CuratedMethod<'transfer',        'from'>;
withdrawVesting: CuratedMethod<'withdraw_vesting', 'account'>;
~~~

The second parameter names the field the client already knows, the account you created it with. It disappears from the argument type. A client without an account and key does not get write methods at all, because `createClient()` is overloaded to return a read-only type.

## What the types catch

The type tests in `test/types/` assert failures with `expectError`. A few of them:

~~~ts
// Symbol mismatch caught
expectError(writer.transfer({ to: bob, amount: shares('1.000000') }));
// `from` is implicit, must NOT be supplied to curated method
expectError(writer.transfer({ from: alice, to: bob, amount: '1.000 VIZ' }));
// the reader client has no write methods
expectError(reader.transfer({ to: bob, amount: '1.000 VIZ' }));
~~~

Sending SHARES where VIZ is expected is the kind of mistake a positional string API lets through. Branded `AccountName`, `PublicKey` and `Wif` types stop you passing a WIF where an account goes. The same idea shows up in `set_agent_permission`, whose `operations` field is `ReadonlyArray<OperationName>`. A typo in an operation name does not compile.

## What the types did not catch

Types only describe what I believe about the node. Three fixes show where that breaks.

The README for 0.2.0 documented `withdrawVesting({ amount })`. The registry says `vestingShares`. The pre-publish review caught it (`0e6b139`), by reading, not by compiling. In the same commit, `keys.verify()` turned out to crash at runtime because the library wanted a `PublicKey` object, not a string. The wrapper's types were right and the untyped library underneath was not what I assumed.

On 2026-06-02, `fix(transport)` found that `broadcast()` sent `refBlockNum` in camelCase while the signature covered the snake_case shape. The node read both TaPoS fields as 0 and rejected every write. Lenient public nodes still returned an optimistic block number, so the failure was silent. The types were fine and the object was wrongly shaped.

On 2026-08-13 the node renamed `witness` to `validator` in read responses. My types still declared the old names. The fix kept the old fields as `@deprecated` aliases. The registry made the write side easy to change in one place. The read shapes were separate hand-written types, and they lagged.

## Dropping the library the types wrap

On 2026-06-30 I removed `viz-js-lib` from the runtime. I had one structure describing every operation, so I added an `OP_SCHEMA` table with the field order and type of each one, transcribed from the library's serializer, and a serializer that walks it. The library stayed as a test oracle: tests serialize the same samples through both and compare bytes. The `fix(serializer)` commit after that shows what the oracle is for. Sets must be sorted before encoding, and `custom_sequence` is `uint64`, not `int64`. Both came from byte mismatches, not from reading code.

## What I would do differently

I would have generated the oracle comparison from the start, not the types. The tests that pay off are the byte-for-byte ones, and they cover every operation. The hand-written registry is fine. But read shapes (`DynamicGlobalProperties`, `Block`) are a second set of hand-written types with no oracle, and they were the ones that went stale. Today `OperationMap` and `OP_SCHEMA` are two places to edit per operation, and nothing checks that their field names agree. I would add that check.
