---
title: An emailed sign-in link that does nothing when you open it
date: 2026-11-24 21:40:00
tags: [oidc, auth, hono, security]
categories:
---
At NextGenSoft I wrote a small OpenID Connect provider for our own apps. It signs people in with Google or with an emailed letter. The part I spent the most time on is the letter: it holds a link and a six-digit code, and opening the link signs nobody in. You have to press a button on the page the link opens. <!-- more -->

## Why build one

Two apps needed sign-in: ww, which already had an email-link-and-code flow with its own rules and a screen built against a mock, and the CRM, which needed the same thing. The design note from 2026-11-07 has a table of decisions. The row for this one reads "Build or buy: Own small Hono service, same stack as ww".

I did not write down a price or feature comparison against hosted providers, so I won't invent one here. What the note does say is the shape: the service only proves an address, by Google or by letter, and hands the proof over as an RS256 ID token. The apps keep their own users, admission rule, roles and sessions. That is why it stayed small. The whole server is about 1,500 lines of TypeScript on Hono 4, Kysely and Postgres, run with Node's `--experimental-strip-types`, no build step.

It was written on 2026-11-07, and the commits on that day are one per plan task. The session notes say I rebuilt that history afterwards at the task boundaries, because the repo had no commits before. Treat the log as an outline, not a diary. It went live on 2026-11-09.

## One letter, two ways in

A sign-in letter carries both a link and a code. The text in it says:

~~~text
Press the button to sign in on this device: <link>
Or type this code on the device that asked for it: <code>
The link and the code last 15 minutes and work once.
~~~

That second line is the cross-device case. You ask for a letter on a laptop, but your mail is on your phone. The link signs in the device that opens it. The code signs in the device that asked. One row in the database backs both, and they share a single use: whichever you use first, the other is dead.

The link has to survive a laptop request and a phone click, so it cannot rely on the browser that asked. It carries no request id. When the phone signs in, the server answers with the app's own login address, and the phone goes there and starts a fresh authorize request. The service already has a session cookie on the phone by then, so that is one click.

## Opening the link does nothing

Mail scanners and link previewers open every link in a letter. If a GET signed you in, a scanner would burn the letter before you saw it. So the link page only reads:

~~~js
/** A letter's link. Opening it only reads it — mail scanners open every link —
 *  and the person's press signs in. */
async function fromLink(token) {
  link = await api('/link/read', { method: 'POST', body: { token } });
  ...
  if (link.status === 'valid') return useLink(token, link.email, uri);
~~~

`/link/read` reports `valid`, `used`, `replaced` or `expired` and changes nothing. The page then shows "Sign in as" plus the address, and one button. Under the button it says that if you did not ask for this, you can close the page and nothing happens. A test pins it: after a read, there is still no account for that address.

The button posts to `/link/use`. That is the only path that consumes the letter, and it is a single conditional `UPDATE`:

~~~ts
const useWhere = (db: Db, now: number) => db.updateTable('email_sign_ins').set({ used_at: at(now) })
  .where('used_at', 'is', null).where('replaced_at', 'is', null).where('expires_at', '>', atSql(now));

/** The link path: only the request that flipped the row gets it back. */
~~~

Two requests racing for the same letter cannot both win. The row is flipped once, and only the request that flipped it gets it back. The code path uses the same guard.

## Keeping the token out of places

The token lives in the URL fragment: `/link#<token>`. A fragment is never sent to the server, so it does not land in access logs. A tiny script, loaded before anything else on the page, moves it into memory and rewrites the address bar:

~~~js
window.__token = hash.slice(1);
history.replaceState(null, '', location.pathname + location.search);
~~~

The comment on it says the token is then never in history, the Referer, or a screenshot of the URL. The page also sets `noindex` and a `same-origin` referrer policy. The server stores only a SHA-256 of the token, and the code is stored as a keyed hash, not as digits.

Asking for a new letter retires the older ones for that address, so the newest is the one that works. If you type a code from an old letter, the service tells you it was replaced instead of just saying it was wrong.

## Bugs that shipped in the first pass

Two are worth telling, because both are the kind that tests written from the plan did not catch.

The email check trimmed the input first and then looked for control characters. Trimming removes the exact characters the check was looking for. The fix was to test the raw string before the trim.

Then `MAIL_FROM`. In deploy the mailer added a display name, and I had put one in the setting too, so the address went out doubled. Resend rejected it. The commit is `fix(deploy): MAIL_FROM is a bare address — the mailer adds the display name, Resend rejected the doubled form`. The README now says so in the config table.

One contract detail also cost me time on the app side. The service refuses `/authorize` without both `state` and `nonce`. Auth.js sends only PKCE by default, so the first client had to set `checks: ["pkce", "state", "nonce"]`.

## What I would do differently

I would write the cross-device story as a test before the UI. The test I have for it is thin: it checks the phone gets a session and a `next` address, and not much else. The real flow lives in the page script, and I verified it by hand in a browser.

I would also record the build-or-buy reasoning while I still remembered it. Right now it is one table row. When someone asks why we did not use a hosted provider, the honest answer is that the apps already had the email rules written, and moving them into one service was cheaper than keeping two copies. That is my reading, not a measured comparison.
