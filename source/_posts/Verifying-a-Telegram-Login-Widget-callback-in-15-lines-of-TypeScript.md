---
title: Verifying a Telegram Login Widget callback in 15 lines of TypeScript
date: 2026-11-23 22:35:00
tags: [telegram, authentication, nextjs, typescript, security]
categories:
---
bikebike is a scooter-rental directory for Bali: owners list bikes, renters search by dates and area and contact the owner. There are no passwords. Owners sign in with the Telegram Login Widget, and the whole trust decision sits in one function of about 15 lines: recompute an HMAC, compare it in constant time, check that `auth_date` is fresh. This post walks through that function, the test that pins it, and the two choices I would revisit. <!-- more -->

## Why Telegram only

Owners already live in Telegram. They answer renters there. A second account system would be one more thing for them to forget, and one more thing for me to store hashes for. The spec says it in one line: "Telegram Login Widget only. Renters need no account."

The widget is an iframe button. When the user confirms, Telegram redirects the browser to my callback with the user's data in the query string: `id`, `first_name`, `username`, `photo_url`, `auth_date` and `hash`. Nothing else proves who sent it. The `hash` is the only evidence, so the callback has to check it itself.

## The check

Telegram documents the algorithm. Take every field except `hash`, sort the keys, join as `key=value` lines. Key an HMAC-SHA256 with `SHA256(bot_token)`. Compare the hex to `hash`.

~~~ts
export function verifyTelegramLogin(params: Record<string, string>, botToken: string, now = Date.now()): TelegramUser | null {
  const { hash, ...rest } = params;
  if (!hash || !rest.id || !rest.first_name || !rest.auth_date) return null;
  const check = Object.keys(rest).sort().map((k) => `${k}=${rest[k]}`).join("\n");
  const secret = createHash("sha256").update(botToken).digest();
  const expected = createHmac("sha256", secret).update(check).digest("hex");
  if (expected.length !== hash.length || !timingSafeEqual(Buffer.from(expected), Buffer.from(hash))) return null;
  const age = Math.floor(now / 1000) - Number(rest.auth_date);
  if (!Number.isFinite(age) || age < 0 || age > MAX_AGE_S) return null;
  return { id: BigInt(rest.id), first_name: rest.first_name, /* ... */ };
}
~~~

A few details that are easy to get wrong.

- **The key is the SHA-256 of the token, not the token.** Using the raw token gives a hash that never matches.
- **Every field is signed, not just the ones I use.** I pass the whole query string in and let the function split off `hash`. If I picked fields by name, an extra field Telegram adds later would silently break the check. This way it stays in the signed string.
- **`timingSafeEqual` throws on buffers of different length.** So the length comparison comes first. A wrong-length `hash` returns `null` instead of a 500.
- **Every failure returns `null`, nothing throws.** The route turns `null` into a redirect to `/host?error=auth`. One failure path, no message that tells an attacker which step failed.

## Freshness

A valid hash proves Telegram signed this payload at some moment. It does not prove that moment was recent. Without an `auth_date` check, a URL that leaked into a log, a browser history or a screenshot would log you in forever.

The check is three conditions: the number parses, it is not in the future, and it is not older than 24 hours.

~~~ts
const MAX_AGE_S = 24 * 60 * 60;
const age = Math.floor(now / 1000) - Number(rest.auth_date);
if (!Number.isFinite(age) || age < 0 || age > MAX_AGE_S) return null;
~~~

`now` is a parameter with a default. That is the only reason the freshness test is deterministic. I do not mock the clock, I pass a number.

## The test

Four cases. The test signs payloads with the same algorithm, using a fake token, so it can build both good and bad input:

~~~ts
it("rejects a tampered field", () => {
  const signed = sign(base);
  expect(verifyTelegramLogin({ ...signed, username: "evil" }, TOKEN, NOW)).toBeNull();
});
it("rejects a payload older than 24 hours", () => {
  const stale = { ...base, auth_date: String(Math.floor(NOW / 1000) - 90_000) };
  expect(verifyTelegramLogin(sign(stale), TOKEN, NOW)).toBeNull();
});
~~~

The stale case is signed correctly on purpose. If it were not, the test would pass because of the hash and tell me nothing about `auth_date`. The other two cases are a valid payload and a missing hash.

## What happens after

The route is short. On success it upserts the user by `telegramId` (a `BigInt` in the schema) and writes the user's id into an `iron-session` cookie: `httpOnly`, `sameSite: "lax"`, `secure` in production, 30-day TTL. The cookie is sealed and the session code refuses to start if `SESSION_SECRET` is shorter than 32 characters.

The widget cannot call back to `localhost`, so there is a dev-only route that signs in a fake user. In production it returns 404:

~~~ts
if (process.env.NODE_ENV === "production") return new NextResponse(null, { status: 404 });
~~~

## What I would do differently

First, the process. This code did not go through the usual path. The project is built by one implementer agent per task with an independent review after each. The task that wrote this auth code stopped when the API hit its monthly spend limit. In the repo, the verifier, its test, the route and the session helper are untracked files. The last commit, on 2026-10-23, is the catalog and date helpers. So this code has no review and no commit message to quote. I describe it as written, not as shipped.

Second, 24 hours is the number from my spec, not a number I measured. The redirect happens seconds after the click. A window of a few minutes would do the same job with less room for a leaked URL to be replayed. I would also want the test suite to include a future-dated `auth_date`, since the code handles it but no test covers it.

Third, the date-range search and the area list in the same spec are still unwritten. The spec describes them, the schema has the tables, and `overlaps()` is the one piece in code. I will write about them when there is a query to show, not before.

I do not have traffic or user numbers for bikebike, and I am not going to guess. The honest state: a schema, helpers with tests, and an auth path that is correct on paper and not yet reviewed.
