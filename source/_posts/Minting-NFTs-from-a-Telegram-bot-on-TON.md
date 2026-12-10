---
title: "Minting NFTs from a Telegram bot on TON: four commits about one database flag"
date: 2026-12-10 20:00:00
tags: [ton, blockchain, telegram, typescript, retrospective]
categories:
---
In February 2024 I started [Cube Worlds](https://github.com/cube-worlds/cube_worlds), a Telegram bot that turns a user's avatar into an NFT on the TON blockchain. A person joins a queue, an admin approves an image, and the bot mints the token to that person's wallet. The mint itself worked within the first week. Getting the bot to *know* whether a mint had happened took another two months, and the history of that is four commits moving one line up and down. <!-- more -->

The repository has 424 commits from 2024. This post is about a handful of them.

## The mint is one message

On TON you do not call a contract and get a result back. A wallet sends a message, and whatever happens next happens asynchronously. To mint, the bot's wallet sends an internal message to the NFT collection contract, with a body laid out the way the collection expects:

~~~typescript
private createMintBody(parameters: NFTMintParameters): Cell {
  const body = beginCell();
  body.storeUint(1, 32);                         // op: mint
  body.storeUint(parameters.queryId || 0, 64);
  body.storeUint(parameters.itemIndex, 64);
  body.storeCoins(parameters.amount);

  const nftItemContent = beginCell();
  nftItemContent.storeAddress(parameters.itemOwnerAddress);

  const uriContent = beginCell();
  uriContent.storeBuffer(Buffer.from(parameters.commonContentUrl));
  nftItemContent.storeRef(uriContent.endCell());

  body.storeRef(nftItemContent.endCell());
  return body.endCell();
}
~~~

`sendTransfer` returns as soon as the API has accepted the message. That says nothing about whether it was included in a block. The usual way to find out is the wallet's sequence number: every outgoing message from a wallet carries a `seqno`, the wallet accepts only the next one, and increments it when it does. So you remember the seqno you sent with and poll until the wallet reports one higher.

Around that sits the bot's own state: a `minted` boolean on each user. The whole problem is when to set it.

## Commit one: flag first, send second

The first version set `minted = true`, saved the user, and then sent the transaction. If the send threw, the database said the person had an NFT and the chain disagreed. On 21 March I swapped the two lines. The commit is called "Save minted status after success deploy".

## Commit two: the wait that could not fail

That was still wrong, because "deploy succeeded" only meant the message had been submitted. The wait looked like this:

~~~typescript
export async function waitSeqno(seqno: number, wallet: OpenedWallet) {
  for (let attempt = 0; attempt < 10; attempt++) {
    await sleep(2000);
    const seqnoAfter = await wallet.contract.getSeqno();
    if (seqnoAfter === seqno + 1) break;
  }
}
~~~

Ten tries, two seconds apart. If the seqno had not moved after twenty seconds, the loop ended and the function returned normally. Its caller could not tell "confirmed" from "gave up".

On 16 April the function learned to fail:

~~~typescript
    if (seqnoAfter === seqno + 1) {
      return;
    }
  }
  throw new Error("Seqno wait failed");
~~~

and the flag moved again, to after the wait. Now `minted` meant the chain had accepted the message.

A function named `wait…` that returns the same way on success and on timeout is a bug I have written in more than one language. A loop with `break` and nothing after it should be read as a warning.

## Commit three: the admin's double click

Setting the flag last opens the opposite hole. The mint is triggered by an admin pressing a button, and confirmation could now take most of a minute. During that time the user is not marked as minted, so a second press passes the "Already minted for this user!" guard and starts a second mint. I have no note saying that this is what I hit, but it is what the next change closes.

On 23 April the flag went back to the top, before anything is sent, and the mint moved into a background promise that reports to the admin when it finishes. The flag had changed its meaning. It no longer said "this person has an NFT". It said "a mint for this person has been started, do not start another".

That is a lock, and it would have been clearer as its own field. One boolean was doing two jobs, "in progress" and "done", and each of the first three commits fixed one job by breaking the other.

## Commit four: retry with the same seqno

Three days later came the piece that made flag-first safe:

~~~typescript
const wallet = await openWallet(config.MNEMONICS.split(" "));
const seqno = await wallet.contract.getSeqno();
const maxAttempts = 5;
let attemptsCount = 0;
while (attemptsCount < maxAttempts) {
  await this.deploy(wallet, seqno, parameters);
  try {
    await waitSeqno(seqno, wallet);
    break;
  } catch (error) {
    attemptsCount += 1;
    logger.error(`Attempt ${attemptsCount} failed: ${error}`);
  }
}
~~~

The seqno is read once, outside the loop, and every attempt reuses it. That detail is the whole design. If the first message was only slow and lands while the second is in flight, the wallet has already moved to `seqno + 1` and rejects the duplicate. Five attempts can produce at most one mint. The retry is idempotent because the chain's own replay protection makes it so, not because of anything clever in my code.

If I had re-read the seqno inside the loop, each retry would have been a fresh, valid transaction, and a slow network would have minted the same avatar several times.

## A bug that was not in the code

One commit from April adds a "stop list" of wallet addresses. Users were asked for a TON address to receive their NFT, and some pasted the deposit address of an exchange or of a custodial wallet. Those addresses are shared by all of a service's customers. An NFT sent there lands in the service's wallet, not the user's.

There is no way to detect this from the address format. The list is a hard-coded set of known addresses, checked as part of validating the address a user submits. It is crude, and it is one of the highest-value few lines in the project, because the alternative was minting to an address the user would never control and telling them it had succeeded.

## What I would keep

The retry with a fixed seqno, unchanged.

What I would do differently is model the states honestly from the first day: queued, minting, minted, failed, each as a stored value, with the transition to "minted" made only by something that has seen the result on chain. I got to roughly that behaviour through four commits and one overloaded boolean. Any system where "I sent it" and "it happened" are separated by a network needs both facts stored, and a blockchain is the most literal case of that I have worked with.
