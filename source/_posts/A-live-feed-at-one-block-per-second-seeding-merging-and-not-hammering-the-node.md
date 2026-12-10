---
title: "A live feed at one block per second: seeding, merging and not hammering the node"
date: 2026-12-06 20:50:00
tags: [blockchain, viz, websocket, react, retrospective]
categories:
---
When the VIZ chain went from 3-second to 1-second blocks in November 2026, the live feed on [explorer.viz.cx](https://github.com/viz-cx/explorer.viz.cx) had three problems at once: it polled too slowly, it started empty on every page load, and the same op could show up twice. Fixing it was one commit, and most of it was deciding what not to build. <!-- more -->

## The setup

The explorer has a FastAPI backend and a Next.js frontend. The live feed is a WebSocket, `/ws/ops`, fed by a small poller in `api/parser/live_stream.py`. The poller does not subscribe to anything. It asks for the head block number, fetches every block it has not emitted yet, flattens the transactions into ops and publishes them to an in-memory pubsub. The WebSocket handlers read from that.

Why head blocks and not the database parser? The archival parser only indexes irreversible blocks, about 12 blocks behind. A feed that is 12 seconds late is not live. Reading the head is fast, but those blocks can still be reversed, and virtual ops do not exist yet. The docstring says so, and it means the feed shows real transactions only.

Each op gets an id of block number plus a fraction: block 12, second op, is `12.00002`. That detail matters later.

## Polling, not subscription

With 3-second blocks the poller ran every 1.5 seconds. The design note for the change listed the alternatives. One was pushing head-block events over the socket instead of polling. I put it out of scope. The poller already exists, it is one process, and the cost is easy to compute. Going from 1.5s to 0.5s takes it from about 0.67 to about 2 head-number calls per second against the RPC node. I wrote "Accepted" in the note and moved on.

The constants in `live_stream.py` after the change:

~~~python
# VIZ produces a block every 1s; polling a little faster keeps tail latency low
# without meaningfully more load.
POLL_INTERVAL = float(os.getenv("LIVE_POLL_INTERVAL", "0.5"))
MAX_CATCHUP = int(os.getenv("LIVE_MAX_CATCHUP", "60"))
~~~

Polling at half the block interval means a block waits at most half a second before the poller sees it. The tutorial page that documents the stream now says 0.5 to 1.5 seconds from signing to delivery. That is derived from the constants. I have not measured it.

## Missed blocks

The poller keeps `last_emitted` and always walks forward from it:

~~~python
start = max(last_emitted + 1, head - MAX_CATCHUP + 1)
for block_num in range(start, head + 1):
    block = get_block(block_num)
    ...
    last_emitted = block_num
~~~

If one RPC call is slow, the next cycle fetches every block it skipped. A slow cycle does not lose blocks. The cap exists for a different case, a long stall. Without a cap, subscribers would get a backlog of old ops all at once and call it live. I raised it from 20 to 60 blocks. At 3-second blocks, 20 meant about a minute of replay. At 1-second blocks the same 20 would have been 20 seconds, so 60 keeps the original window. On boot it starts at the current head and never replays history.

Past the cap, blocks are skipped on purpose. That is the trade: a live feed is allowed to forget.

## Starting empty

The second problem was the page itself. A fresh visitor saw "Quiet on-chain" until the next transaction landed. On a quiet chain that can be a while.

The fix is a seed. The pubsub module keeps the last 30 published ops in a deque, and a new endpoint returns them newest first:

~~~python
RECENT_OPS = 30
_recent: deque[dict[str, Any]] = deque(maxlen=RECENT_OPS)
~~~

~~~python
@router.get("/ops/recent")
def recent_ops() -> list[dict[str, Any]]:
    """... Empty right after an API restart."""
    return [_serialize(op) for op in pubsub.recent_ops()]
~~~

It is in memory on purpose. A database table would survive restarts, but it would also be a write on every op for a list that is stale in a minute. The cost is that it is empty after a deploy until the chain produces something. The pubsub docstring also says subscribers only see ops from their own worker process, so this only works with a single worker. That is how it runs.

## Duplicates

Now the client has two sources: the seed over HTTP and the socket. They overlap. An op that lands between the fetch and the socket opening can arrive on both. So the merge is keyed on `op_id`:

~~~ts
export function mergeOps(a: FeedOp[], b: FeedOp[]): FeedOp[] {
  const seen = new Set<string>();
  return [...a, ...b]
    .filter((op) => {
      if (op.op_id == null) return true;
      const k = String(op.op_id);
      if (seen.has(k)) return false;
      seen.add(k);
      return true;
    })
    .sort((x, y) => Number(y.op_id ?? 0) - Number(x.op_id ?? 0))
    .slice(0, MAX_ROWS);
}
~~~

Sorting by `Number(op_id)` works because block number plus fraction is monotonic. It also means arrival order does not matter, so a late seed cannot push older rows above newer ones. Two tests pin it: one merges overlapping lists and expects `["12.00002", "12.00001", "11.00001"]`, one checks the cap at 50 rows.

## Persistence across navigation

Going from the feed to another page and back used to remount the component with an empty list. A module-level variable now holds the last 30 rows:

~~~ts
let lastOps: FeedOp[] = [];
const [ops, setOps] = useState<FeedOp[]>(lastOps);
~~~

Coming back paints those rows immediately, and the seed fills in whatever landed while away. A full reload loses the variable, and the seed covers that. I did not use localStorage. The data is public, a minute old at best, and the server already has a fresher copy.

## Rendering cost

At one block per second, rendering per message would re-render the list every second or more. The socket handler only pushes into a ref buffer, and a 400 ms timer flushes it into state in one `setState`. Hovering pauses the flush, so rows do not move under the cursor. An older bug here is worth noting: I snapshot and clear the buffer before calling `setOps`, because React batches the updater and by then the buffer was already empty. Every frame was being dropped.

The head-block ticker and the home page stats poll every second now, and skip the call when `document.hidden` is true. The comment in the commit says why: do not load the public node from background tabs.

## What I would do differently

I did not watch it in a browser. The notes say it plainly: the 1-second ticker and the restore on page return were not verified on the live site, only tested locally and by calling `/ops/recent` after the deploy.

There is also a gap I left. After the socket reconnects, nothing refetches the seed. Ops that landed during the outage are lost unless they are still in the last 30. At one block per second a 30-op window may be a few seconds on a busy chain. Calling `/ops/recent` on every reconnect, merged through the same `mergeOps`, would close it for a few lines.

In August the feed was broken in a worse way. A client library bump (`@viz-cx/api` 0.1.5) fixed a case where every message arrived with `opType` undefined, so the feed said "Quiet on-chain" forever. A test that feeds a real wire message through the whole path would have caught it before a user did.
