---
title: "Federation that served every page and reached nothing: adding ActivityPub to viz.cx"
date: 2026-12-06 10:00:00
tags: [activitypub, fediverse, nextjs, fedify, retrospective]
categories:
---
In September I added ActivityPub to [viz.cx](https://github.com/viz-cx/viz.cx), a social site on the VIZ blockchain, so that posts can be followed from Mastodon and friends. The first version of the wiring compiled, typechecked and rendered every page correctly. It also made federation completely unreachable. The cause was one word: which export Next.js 16 picks when a file has two. <!-- more -->

## The setup

I used [Fedify](https://fedify.dev) for the protocol parts: HTTP signatures, WebFinger, the inbox and the delivery queue. The mapping from site data to ActivityPub objects is mine and lives in `lib/ap-objects.ts`. A post becomes an `Article`, a comment becomes a `Note` that replies to something, an account becomes a `Person`:

~~~ts
export function articleOf(ctx: UriCtx, post: Post): Article {
  return new Article({
    id: ctx.getObjectUri(Article, { id: post.id }),
    attribution: ctx.getActorUri(post.author),
    to: PUBLIC_COLLECTION,
    cc: ctx.getFollowersUri(post.author),
    name: post.title,
    content: renderBlocks(post.blocks),
    mediaType: 'text/html',
    published: at(post.createdAt),
    url: pageUrl(postPath(post)),
  })
}
~~~

The builders take a narrow `UriCtx` instead of a full federation context, so tests can pass a plain object. In Next 16 the file that intercepts requests is `proxy.ts`, and that is where requests for actors, inboxes and WebFinger have to be caught.

## The bug

The existing `proxy.ts` already exported a function called `proxy` that did the site's own work: host redirects, the `/en` rewrite, the CSP nonce. I added the Fedify wrapper as the default export:

~~~ts
export function proxy(req: NextRequest) { /* redirects, rewrite, CSP */ }

export default fedifyWith(federation)((request: Request) => proxy(request as NextRequest))
~~~

Next 16 accepts one proxy function per file, either the default export or one named `proxy`. When both exist, the named one wins. So every request went to my old function, never to Fedify. The commit message that fixed it says it plainly:

> Next 16 takes one proxy per file and prefers the export named `proxy` over the default, so exporting both left federation completely unreachable while every page still rendered.

Nothing failed. The site worked. A request for `/ap/users/babin` just got the app's HTML instead of an actor document. If I had only looked at the site in a browser I would have shipped that.

The fix renames the old function to `appProxy`, and the wrapped one becomes the `proxy` export:

~~~ts
export function proxy(req: NextRequest): Promise<Response> {
  if (WELL_KNOWN.test(req.nextUrl.pathname)) return fedFetch(req) as Promise<Response>
  return fedified(req) as Promise<Response>
}
~~~

The test that pins it is short, and its comment says what it is for: "Exporting appProxy under that name compiles, typechecks and serves every page correctly while silently never reaching Fedify — this is the only thing that catches it." It sends `/.well-known/nodeinfo` through `proxy` and asserts that the response is not the `/en` rewrite.

## The second half of the same commit

`fedifyWith` decides whether to handle a request by looking at its `Accept` or `Content-Type` header. That is fine for actor fetches, which ask for `application/activity+json`. WebFinger is different. RFC 7033 says a client should send `application/jrd+json`, and "should" means a prober sending `*/*` is allowed. Such a prober would get the HTML app back and fail to discover the account. So `/.well-known/webfinger` and `host-meta` go to Fedify on the path alone. That is the `WELL_KNOWN` check above.

This went into the same commit as the export fix, so I cannot say a real client ever failed on it.

## Smaller things the tests caught

**Two database clients.** The app's Postgres client renames columns to camelCase. `@fedify/postgres` reads `ordering_key` straight off result rows, so with the shared client it would get `undefined` and ordered delivery would break without an error. The fix was a second, untransformed pool, and `tests/ap-schema.test.ts` pins it:

~~~ts
const [raw] = await fedifySql<Record<string, unknown>[]>`select 1 as ordering_key`
expect(Object.keys(raw)).toEqual(['ordering_key'])
const [camel] = await sql<Record<string, unknown>[]>`select 1 as ordering_key`
expect(Object.keys(camel)).toEqual(['orderingKey'])
~~~

**A deadlock in `create table if not exists`.** At 22:25 the same evening I wrote a third test file that called `ensureSchema()`, and Postgres killed one of the runs with "deadlock detected". `if not exists` is idempotent against an earlier creation, not a concurrent one. Several replicas booting together would hit the same thing. The fix runs the DDL inside a transaction holding `pg_advisory_xact_lock`. In the same commit: signing for shared-inbox fetches used `ADMIN_ACCOUNTS[0]` blindly, so if that account had never logged in, the fetches went out unsigned and instances with authorized fetch refused them, with nothing logged on my side.

**CI came last.** The Postgres service in the workflow arrived at 23:04, after the commit that fixed the proxy. Until then the proxy test reached the database through Fedify and passed only because my local container happened to be running. In November I gated the WebFinger test on `DATABASE_URL` for the same reason.

## What a real server found

In November I added a `following` collection and an `outbox` to actors. The commit message says why: Threads fetched our actor fine, then answered our signed lookup of a Threads account with 500 and 404. The actor had neither. The ActivityPub spec makes `outbox` a MUST. I wrote in the commit that the cause was "unverified until the live retry". My session notes from 21 November record a post from a Threads account stored in `ap_remote_posts`, published 20 November.

## What I would do differently

The actor document should have been checked against the spec field by field on day one. Everything else in this story, the wrong export, the missing header match, the camelCase client, the deadlock, failed quietly. The export bug in particular does not look like a bug from anywhere except a request with an `Accept` header.

I would also write the "does a federation request reach Fedify" test before touching `proxy.ts`. It is a few lines, and it is the only check that would have caught this.
