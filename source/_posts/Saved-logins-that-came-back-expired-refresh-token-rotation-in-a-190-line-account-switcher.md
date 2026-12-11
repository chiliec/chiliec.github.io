---
title: "Saved logins that came back expired: refresh-token rotation in a 190-line account switcher"
date: 2026-12-03 20:15:00
tags: [claude-code, macos, keychain, bash, oauth]
categories:
---
[`claude-account`](https://github.com/chiliec/claude-account) is a bash script that switches between Claude Code logins on macOS. I mentioned it in passing in [an earlier post](/post/Multiple-OAuth-accounts-in-one-menu-bar-app/) when it was four commits old and looked finished. It was not. A month later, switching back to an account I had saved kept ending in "login expired". The fix was a one-condition change, and it showed that the first version had the wrong idea of what a saved login is. <!-- more -->

## What the first version did

Claude Code keeps one login. The token is in a Keychain item called `Claude Code-credentials`, and the account's identity is in two fields of `~/.claude.json`. Running `/login` with a second account overwrites both.

The script keeps a copy per account. `save` copies the token into a second Keychain item and the identity fields into a small JSON file. `use` copies them back. The token never touches disk.

The first version of `use` had one safety rule: if the account that is live right now has never been saved, save it before overwriting it, so that it is not lost.

~~~bash
# don't strand the account that is live right now
if [ -z "$(current_name)" ] && [ -n "$(kc_read "$SERVICE")" ]; then
  save >/dev/null 2>&1 || true
fi
~~~

An account that had already been saved was left alone. Its copy existed, so there seemed to be nothing to do.

## Why the copy went stale

An OAuth login is two tokens. The access token is short-lived. The refresh token is long-lived and is used to get new access tokens. Claude Code rotates the refresh token: each time it refreshes, it receives a new refresh token and the old one stops working.

So the saved copy is only valid until the next refresh. The sequence that broke:

1. Save account A. The copy holds refresh token 1.
2. Keep working as A. Claude Code refreshes. The live Keychain item now holds refresh token 2, and token 1 is revoked.
3. Switch to B. Account A was already saved, so nothing is copied.
4. Switch back to A. The script restores the copy with token 1.
5. Claude Code tries to refresh with a revoked token and reports that the login has expired.

I had treated a saved login as a fact about the account, like its email. It is a snapshot of state that keeps changing for as long as the account is in use. The only moment the copy is guaranteed fresh is the moment you switch away.

## The fix

Drop the "never been saved" condition. Every switch snapshots the live account first, saved or not:

~~~bash
# re-snapshot the live account, saved or not: Claude Code rotates the refresh token on
# every refresh, so an old snapshot holds a revoked one and comes back as "login expired"
if [ -n "$(kc_read "$SERVICE")" ]; then
  save >/dev/null 2>&1 || true   # best effort — must not block the switch
fi
~~~

It is best effort on purpose. If the snapshot fails, the switch still goes ahead. A stale copy of one account is a smaller problem than a tool that refuses to switch.

There is one case this cannot cover. If the same account is logged in on a second machine and refreshes there, the copy on this machine goes stale with nobody switching anything. The script only sees its own Keychain.

## Showing when a login will really expire

Even a fresh refresh token has an end date, and after it the only fix is to log in again. The credential stored in the Keychain is JSON and includes that date, so the same day I made `list` print it:

~~~text
$ claude-account list
* me@gmail.com                     2027-01-14 09:30 Personal
  me@acme.com                      2026-12-20 18:02 Acme
~~~

One detail took a second look. For the live account the script reads the live Keychain item, not that account's saved copy. The copy is the stale one by definition, and printing its date would show an expiry that no longer applies. If a credential has no expiry field, the column shows `?`.

## Names were a mistake

The first version asked for a name on save: `claude-account save work`. Then `use work`. A name is one more piece of state to keep in sync. Nothing stops the same account from being saved under two names, each with its own copy of the token, and given the rotation problem, two copies of one account means one of them is always wrong.

The account already has a unique name that does not change, its email, and the script already stores it. The last change keys everything by email. `save` takes no argument. `use` and `rm` take the email.

Profiles saved by older versions keep their file names. Renaming Keychain items during an upgrade is a good way to lose a token. So lookups go through one function that finds a profile by the email inside the file, whatever the file is called:

~~~bash
name_of() {
  local f
  for f in "$STORE"/*.json; do
    [ -e "$f" ] || continue
    if [ "$(jq -r '.oauthAccount.emailAddress // empty' "$f")" = "$1" ]; then
      basename "$f" .json; return 0
    fi
  done
}
~~~

New saves use the email as the key. Old ones stay reachable. Nothing is migrated.

## Testing without touching the real login

A bug in this script can log me out of every account at once, so it has a self-test, and the self-test must not go near real credentials. Three environment variables redirect everything: the Keychain service name, the profile directory and the config file. `selftest` points them at a throwaway service name and a temp directory, fakes logins, and removes it all in an exit trap. The trap was not complete at first: by the time I rewrote it, earlier runs had left twelve fake entries in my Keychain.

Each of the bugs above is a line in it:

~~~bash
# a saved account's rotated token must be re-snapshotted, not reverted to the stale copy
kc_write "$svc" token-uid-a-rotated
"$self" use bob@example.com >/dev/null
[ "$(kc_read "$svc:legacy")" = token-uid-a-rotated ] || die "selftest: rotated token of saved account lost"
~~~

It also checks that a profile renamed to a legacy file name is still found by email, that a login that was never saved is snapshotted before being switched away from, that the expiry column prints, and that switching does not clobber unrelated keys in the config file. The last one matters because `~/.claude.json` holds far more than the login, and the script rewrites it. It writes to a temp file and moves it into place, so a crash cannot leave half a config.

It uses the real macOS Keychain under a fake service name, which is the part most likely to behave differently from what I assume.

## One trade-off I left in

Writing a secret to the Keychain from a script has two options. Pass it as an argument to `security`, where another process of the same user could see it in the process list for an instant. Or let `security` prompt for it on standard input. The prompt cut the value short, and the credential is about 1.4 KB.

The script passes it as an argument, says so in a comment, and then reads the item back and compares it with what it meant to write. Anything running as my user could read the Keychain item anyway, so the argument list is not a new exposure. The read-back is there because a truncated token fails silently, later, as "login expired". I had seen enough of that message.

## What changed, in total

The script went from under 170 lines to 191 across three commits. None added a feature I had planned. Each one corrected an assumption:

- A saved token stays valid. It does not, once the live session refreshes.
- The saved copy describes the account. For the live account, only the live item does.
- An account needs a name from me. The email was already there.

The first version worked on the day I wrote it and for some days after. What it lacked could only show up with time: a token had to rotate while its copy sat unused.
