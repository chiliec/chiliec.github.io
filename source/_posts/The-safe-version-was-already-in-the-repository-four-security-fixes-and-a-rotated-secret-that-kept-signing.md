---
title: "The safe version was already in the repository: four security fixes, and a rotated secret that kept signing"
date: 2026-11-18 19:40:00
tags: [security, open-source, typescript, php, go]
categories:
---
Five of my security fixes were merged between August and October, into four projects. None of them needed new security code. In four, the project already had a correct implementation a few files away, and one code path did not use it. In the fifth, the feature worked and a cache in front of it did not know. The fixes are short. The reviews are where I learned something. <!-- more -->

## A secret compared with `===`

[Corsair](https://github.com/corsairdev/corsair) is a TypeScript integration framework with a plugin per service. The Microsoft Teams plugin verifies incoming webhooks by comparing a `clientState` value in each notification with a secret the application set when it subscribed.

It compared them with `===`. String comparison stops at the first byte that differs, so the time it takes depends on how many leading bytes are correct. In principle an attacker who can send many requests and measure responses can recover a secret one byte at a time.

The Vapi plugin in the same repository already did this properly. [The fix](https://github.com/corsairdev/corsair/pull/828) copies its pattern:

~~~ts
const expected = Buffer.from(expectedClientState);
const allMatch = payload.value.every((n) => {
    const actual = Buffer.from(n.clientState ?? '');
    return actual.length === expected.length && timingSafeEqual(actual, expected);
});
~~~

One thing I had to say plainly in the pull request: the tests cannot prove this fix. They check that valid states pass and invalid ones fail, and they pass against the old code as well. A unit test sees outcomes, and the bug was never in the outcome. What the tests do is show that the rewrite changed nothing else.

## A signature made with no key

The Fireflies plugin in the same project verifies an HMAC signature. The function takes the secret as an argument and passed it straight to `createHmac`.

If the secret was never configured, it is an empty string. HMAC with an empty key is still a valid HMAC. Anyone can compute it. So an installation with no webhook secret did not reject webhooks. It accepted exactly the ones signed with nothing.

Other plugins had an early return for this. [The fix](https://github.com/corsairdev/corsair/pull/827) adds the same one:

~~~ts
if (!secret) {
    return { valid: false, error: 'Missing webhook secret' };
}
~~~

A verifier has two ways to be wrong when configuration is missing. It can refuse everything or accept something. Only the first one gets noticed, because someone's webhooks stop arriving.

## A redirect that skipped the validator

[Leantime](https://github.com/Leantime/leantime) is a PHP project management tool. After a user passes two-factor verification, the controller sends them on to the page they wanted:

~~~php
$redirectUrl = BASE_URL.'/dashboard/home';
if (isset($_GET['redirect'])) {
    $redirectUrl = BASE_URL.urldecode($_GET['redirect']);
}
~~~

The value comes from the query string, is decoded, and is appended to the site's address. Nothing validates it. The project's tracker had this open as an open redirect after two-factor verification. `urldecode` also turns `+` into a space, which corrupts legitimate query strings.

The project already had `resolveSafeRedirect()`, with 21 assertions in its test suite, and the login controller already called it. The two-factor controller built the URL by hand. [The fix](https://github.com/Leantime/leantime/pull/3750) is two lines:

~~~php
$rawRedirect = $_GET['redirect'] ?? null;
$redirectUrl = $this->authService->resolveSafeRedirect(is_string($rawRedirect) ? $rawRedirect : null);
~~~

The `is_string` guard is for `redirect[]=x`, which PHP turns into an array and which would otherwise be a type error.

An automated reviewer left a comment on the pull request. The old code called `urldecode` first, it said, so the new code should decode before calling the validator too. That sounds like preserving behaviour. The maintainer's reply explained why it would have reopened the hole. The validator decodes internally. Decoding first means decoding twice:

~~~text
%252f%252fevil.com  →  %2f%2fevil.com  →  //evil.com
~~~

After one decode the value does not start with `//`, so the check passes. After the second it does. A validator has to see the same string that will be used, decoded the same number of times.

He also found the remaining half himself. The POST handler of the same controller passed its redirect through `FILTER_SANITIZE_URL`, which is a sanitiser and not a validator: `//attacker.com` goes through it unchanged. He patched that separately.

## A rotated secret that kept signing

[Outpost](https://github.com/hookdeck/outpost) delivers webhooks to customer destinations and signs each delivery. A destination's signing secret can be rotated through the API. After a rotation, deliveries kept being signed with the old secret.

Outpost caches a publisher object per destination, and a publisher captures its credentials when it is built. The cache key was a hash of the destination's ID, type and config. Credentials were not in it. A rotation changed only credentials, so the key stayed the same and the cache returned the old publisher. The cache's expiry was sliding, refreshed on every use, so a destination with steady traffic never got a new one until the service restarted.

[The fix](https://github.com/hookdeck/outpost/pull/1085) adds credentials to the hash. While there I noticed the old code hashed the config by ranging over a Go map, whose order is random. The same config could hash differently on two calls, which means cache misses for no reason. The new helper sorts the keys.

Three things happened in review.

The maintainer pointed out a third field with the same shape: delivery metadata is also built into the publisher. That went into the key with its own test.

Someone from a team evaluating Outpost reproduced the bug independently on the released version, applied my diff, and reported that the next delivery after a rotation carried both the new and the previous signature, as designed. That is better evidence than my unit test. I did not have a running deployment and they did.

The same person noticed something I had introduced. The cache key now contained a hash derived from secrets, and the eviction handler logged the key on error. The hash is 64 bits and not reversible in any practical sense, but a value derived from a secret does not belong in logs. The handler now logs only the destination ID.

## Credentials in a bibliography

[Local Deep Research](https://github.com/LearningCircuit/local-deep-research) writes research reports with sources and exports them in several formats. A source URL can contain credentials, as in `https://user:secret@host/path`. The RIS export removed that part. The LaTeX and BibTeX exports printed it.

Both went through a function named `_safe_bibtex_url`. It was safe against one thing: characters that would break out of a LaTeX field. Credentials are made of ordinary characters and passed.

[The fix](https://github.com/LearningCircuit/local-deep-research/pull/7974) does not copy the RIS logic. Once the existing check passes, the function returns whatever the RIS function returns. One implementation, two callers.

The review asked for one change, and it was to a sentence. I had written that all three formats now "keep or drop the same URLs". The reviewer produced a counterexample: a URL containing a space is kept by RIS and dropped by the bibliography, because the LaTeX check runs first and is stricter. The code was right. My description claimed an equivalence where there is only an implication: what RIS drops, the bibliography drops. I corrected the changelog, the test docstring and the description. No code changed between the first review and the approval.

## What they share

**The fix was a call to something that existed.** `timingSafeEqual` in the next plugin, an early return in the others, `resolveSafeRedirect` in the login controller, the RIS function beside the BibTeX one. Searching a repository for how it handles the same problem elsewhere finds the fix and the bug together: the correct version shows what the others are missing.

**A name is not a check.** `verifyTeamsClientState` verified. `_safe_bibtex_url` was safe. Each was true for the threat its author had in mind. Reading what a function tests, line by line, is the only way to learn what it is safe against.

**The reviews found the next thing.** A second handler in Leantime, a third field in Outpost, a log line, a sentence that overstated. In none of these was my pull request the end of the problem.

**Say what the tests do not show.** The timing fix cannot be proven by a unit test. I could not run Leantime's full suite locally, or Outpost's provider integration tests, which need Docker. Each description says so. A maintainer can decide what to do with "not run". A green check that suggests more than it covers takes that decision away.
