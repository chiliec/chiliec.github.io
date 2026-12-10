---
title: A Go proxy for the Claude API that billed every stream and logged none of them
date: 2026-11-30 10:00:00
tags: [go, postgres, sse, proxy]
categories:
---
I run a small Go gateway in front of the Claude API for NextGenSoft. Clients get their own keys, every request is metered, and balances are prepaid. On 2026-08-09, five weeks after the first commit, I found that every streaming request until then had been billed correctly and recorded nowhere, because one `Exec` error was assigned to `_`. <!-- more -->

## The shape of the proxy

The hot path is short. The handler forwards the request upstream and copies the response back to the client. A `TeeReader` sits in the middle and copies the same bytes into a capped buffer:

~~~go
cap := newCapWriter(d.CaptureCap)
tee := io.TeeReader(resp.Body, cap)
_, copyErr := io.Copy(w, tee)
disconnected := copyErr != nil

go d.record(r, c, keyID, resp, reqBody, cap, dur, disconnected)
~~~

The client sees the stream as it arrives. Nothing is parsed on that path. Once the copy finishes, a goroutine takes the captured copy and does the accounting: it finds token usage, prices it, debits the balance, and enqueues a row for a batched Postgres writer.

For a non-streaming response the usage is one `json.Unmarshal` away. For SSE it is two events. `message_start` carries input and cache tokens, and `message_delta` carries the output tokens and the stop reason. The scanner just looks at `data:` lines on the captured copy:

~~~go
if strings.Contains(data, `"message_start"`) {
    // input, cache_read, cache_creation
} else if strings.Contains(data, `"message_delta"`) {
    // output tokens, stop_reason
}
~~~

I like this split. The streaming path is a plain `io.Copy`, and a bug in the accounting cannot stall a response. The cost is that accounting runs on a copy, so anything wrong with the copy is invisible to the person using the API.

## The bug

The `requests` table has two JSONB columns, `request_body` and `response_body`. A non-streaming body is JSON, so it goes in. A streaming body is the raw text of the stream:

~~~
event: message_start
data: {"type":"message_start", ...}
~~~

That is not valid JSON, and Postgres refuses it. The insert failed. The writer looked like this:

~~~go
_, _ = w.store.pool.Exec(ctx, `INSERT INTO requests ...
~~~

The money path never touches that insert. Billing calls `AddBalanceMicros` before the row is enqueued, so balances were correct the whole time. That is why nothing looked wrong. Streaming rows were simply missing from the usage table. The commit message from the fix says it plainly:

> every streaming request has been billing correctly but leaving no audit trail at all.

The fix had two parts. Bodies that are not valid JSON get wrapped as a JSON string before insert, and the error is logged:

~~~go
if json.Valid(b) {
    return string(b)
}
wrapped, err := json.Marshal(string(b))
~~~

~~~go
if err != nil {
    log.Printf("request capture insert failed: client=%d path=%q: %v", ...)
}
~~~

I also changed the test. It used to insert a request with a JSON body only. The new version stores an SSE-shaped response body and reads it back. The original test passed because it never tried the case that a streaming API produces all day.

The same file has a smaller version of this mistake that I did catch earlier. If a model has no price row, the request bills at $0 and slips past the quota check. That path now logs `price lookup miss` with the model name. A failure that costs money or loses data should make noise, and I did not apply that rule to the insert.

## What the history shows next

Once bodies were being stored, the table grew. Three commits tell it:

- **2026-08-19:** "The capture table grew unbounded — 1.8 GB in 11 days at ~300 KB/row." I added a goroutine that deletes rows older than a set number of days, in 5000-row batches, hourly.
- **2026-09-16:** "Bodies were >99% of the 7 GB requests table and nothing reads them after capture, while the row delete was also erasing billing history." The sweep now sets both body columns to `NULL` and keeps the row, which is about 1 KB. A partial index on `ts WHERE request_body IS NOT NULL OR response_body IS NOT NULL` keeps the hourly scan cheap, since expired rows stay forever.
- **2026-11-19:** retention from 7 days to 3. The message: "bodies were 2.9 GB of TOAST".

The first design was wrong in an instructive way. I treated "capture bodies" and "keep usage history" as one thing with one retention period. They are not. One is a debugging aid that I want for a few days. The other is the billing record. The fix was to change a `DELETE` into an `UPDATE`, and it should have been the design from the start.

The batch loop is simple:

~~~go
`UPDATE requests SET request_body = NULL, response_body = NULL
 WHERE id IN (
   SELECT id FROM requests
   WHERE ts < $1 AND (request_body IS NOT NULL OR response_body IS NOT NULL)
   LIMIT $2)`
~~~

It repeats until a batch comes back short.

## A smaller one: wedged upstreams

In August I fixed the fact that the HTTP client had no timeout at all: an upstream that accepted a connection and never answered would hold the client request open forever. The obvious fix, `http.Client.Timeout`, covers the body too and would cut long streams. I set `ResponseHeaderTimeout` on a cloned transport instead, at 10 minutes, and timeouts now return 504 instead of 502. The code has a comment that there is still no detector for a stall in the middle of a stream.

## What I would do differently

- **Never write `_, _ =` on a write whose failure means lost data.** The compiler was fine with it. A second pair of eyes on that line would have caught it.
- **Test the shape production actually sends.** The first writer test used a body that streaming traffic never produces.
- **Decide retention per kind of data on day one.** Audit bodies and billing rows have different lifetimes.
- **Count the failures.** The writer drops rows when its queue is full and has a `Dropped()` counter. An insert error should have had a counter from the start too, so I could alert on it instead of finding it by hand.

The proxy is 208 lines. Most of the work in this project went into what happens after the response has already been sent.
