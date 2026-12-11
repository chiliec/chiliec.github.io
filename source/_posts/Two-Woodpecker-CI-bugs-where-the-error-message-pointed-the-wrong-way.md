---
title: "Two Woodpecker CI bugs where the error message pointed the wrong way"
date: 2026-11-09 21:10:00
tags: [go, ci, sqlite, api, open-source]
categories:
---
[Woodpecker](https://github.com/woodpecker-ci/woodpecker) is an open-source CI server. I had two fixes merged into it a month apart. In the first, a user saw "could not create webhook" when the real failure was a loop listing webhooks. In the second, an agent saw "no rows in result set" when the real failure was a locked database. Both fixes are small. Both bugs were hard to find for the same reason: the message described a different problem from the one that occurred. <!-- more -->

## A paginated endpoint that does not paginate

Activating a Bitbucket Cloud repository failed with `could not create webhook in forge.` and an empty error after it. It only happened when the repository already had at least one webhook.

Before Woodpecker creates its webhook it removes any old one of its own, and to do that it lists the repository's hooks. The listing used a shared helper that fetches page 1, page 2, and so on:

~~~go
if page == 1 {
    if len(batch) == 0 {
        return items, nil
    }
    lenFirstBatch = len(batch)
} else if len(batch) < lenFirstBatch || len(batch) == 0 {
    break
}

page++
~~~

It stops when a page is empty or shorter than the first page. That is a reasonable rule for an API that pages by number.

Bitbucket Cloud's hooks endpoint is not such an API. It ignores the `page` parameter. Every request returns the complete list, with no `next` link. So page 2 is the same size as page 1, and so is page 3, and the helper never sees a short page. It keeps asking until Bitbucket answers with HTTP 429, too many requests.

Now the rate limit is exhausted. The next call in the sequence is the one that creates the webhook, and that is the call that fails. The error names it.

## Follow the link, not the counter

Bitbucket's API tells the client whether there is more: a response includes a `next` URL when another page exists. Other parts of the same Woodpecker driver already used it. [The fix](https://github.com/woodpecker-ci/woodpecker/pull/7210) adds a hook-listing function that does the same:

~~~go
for {
    resp, err := c.ListHooks(owner, name, opts)
    if err != nil {
        return nil, err
    }
    hooks = append(hooks, resp.Values...)
    if len(resp.Next) == 0 {
        break
    }
    opts.Page++
}
~~~

One request, no `next`, done.

The test fixture imitates the real server's behaviour: the same batch on every page, no `next` link, and a 429 once the client pages past the second one. With the old code the new test case fails with that 429. With the fix it passes.

## Confirmation from someone with the real thing

I tested against a fixture. I do not have a Bitbucket Cloud workspace with the right setup. Before it was merged, another user commented that they had hit the same bug in production, had arrived at the same fix independently, and had measured it against the real API:

- The endpoint returns the same hooks for `page=1`, `2`, `3` and `50`.
- On main, deactivating a repository never returned and was killed by a four-minute timeout.
- With the change it finished in 1.3 seconds with a single request.

On their server the loop had been showing up as delete requests that took between 13 seconds and 6 minutes before failing. They also opened a separate change for the empty error text, which lives in a different file.

That comment did more for the pull request than my description. A fixture proves the code handles what I believe the server does. A measurement against the server proves the belief.

## A locked database reported as a missing row

The second bug is in a small helper that database reads go through:

~~~go
func wrapGet(exist bool, err error) error {
    if !exist {
        return types.ErrRecordNotExist
    }
    if err != nil {
        ...
    }
    return nil
}
~~~

The ORM's `Get` returns two values: whether a row was found, and an error. When the query itself fails, it returns `false` and the error. The helper looked at `exist` first. A failed query has `exist == false`, so every read error became "record does not exist", and the actual error was dropped.

With SQLite one read error can show up under load: `database is locked`. The consequence was specific and nasty. A build agent periodically extends the lease on the task it is running. To do that the server looks the agent up. If that lookup hit a locked database, the server answered that the agent did not exist. The agent could not extend its lease, the task expired, and the pipeline was killed. Nothing in the logs mentioned a lock.

An earlier change had already taught the write helpers to recognise lock errors and return a retryable `ErrDatabaseLocked`. [The fix](https://github.com/woodpecker-ci/woodpecker/pull/7503) does the same for reads and puts the checks in the right order:

~~~go
if isErrDatabaseLocked(err) {
    return types.ErrDatabaseLocked
}
if err != nil {
    ...
}
if !exist {
    return types.ErrRecordNotExist
}
~~~

Error first, then existence. The test feeds the helper the two SQLite lock messages and expects `ErrDatabaseLocked`. With the fix reverted it reports `sql: no rows in result set`, which is the bug.

## Small and first

Someone pointed out that another open pull request also addressed the same helper. The maintainer's reply:

> I like dedicated short pulls ... so I prevere this to get merged first

It was merged the next day. A seven-line change that fixes one thing can be reviewed in a minute, and it does not have to wait for the design discussion a larger change needs.

## The bot's opinion of me

On the first pull request the project's bot posted an analysis of my account: "6% likely to be a human", citing 54 pull requests in one week and 9 forks in a day.

The score is fair. These fixes come out of an agent pipeline that I built and run, and that volume is what it looks like from outside. The maintainers merged both changes anyway, on what was in them: a root cause, a test that fails without the fix, and in one case a stranger's measurements from production.

I think that is the right way round. The label is information a maintainer is entitled to. What decides the merge should be whether the change is correct and cheap to check.

## Reading error messages

Both of these needed someone to stop trusting the message.

- "Could not create webhook" was true. Creation did fail. But the cause was three calls earlier, and the failing call was only where the damage surfaced.
- "No rows in result set" was false. The row existed. The code that produced the message had thrown away the real error.

When an error does not fit what you know about the system, there are two questions worth asking. What ran just before this? And is this message the original error, or something a wrapper decided to say in its place?
