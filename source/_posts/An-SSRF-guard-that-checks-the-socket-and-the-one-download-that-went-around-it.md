---
title: "An SSRF guard that checks the socket, and the one download that went around it"
date: 2026-12-07 18:30:00
tags: [security, python, ssrf, testing, open-source]
categories:
---
[InvokeAI](https://github.com/invoke-ai/InvokeAI) is an image generation server with 29,000 stars. It has a careful guard against server-side request forgery, written by its maintainers, and one code path that did not use it. In November I sent the fix for that path. The patch is small. What makes it worth a post is how the existing guard works, why a URL from a trusted provider still needs it, and how to write a test that proves a request was never made. <!-- more -->

## A URL the server fetches for you

InvokeAI can send a generation job to an external provider. For Atlas Cloud the flow is: submit the job, poll until it is done, read the list of result URLs from the provider's response, and download each image. The download was one line:

~~~python
response = requests.get(url, timeout=_DOWNLOAD_TIMEOUT, stream=True)
~~~

The server requests whatever address the response names, from inside its own network. That address can be `127.0.0.1`, another machine on the private network, or `169.254.169.254`, where cloud platforms serve instance credentials. `requests.get` also follows redirects, so a public URL can lead to any of those.

When the download failed, the error message included the exception text or the status code. So the response told the caller whether something answered at that address, which turns the server into a way to scan the network it sits in.

## "It comes from the provider"

The usual objection is that this URL is not user input. It comes from an API the operator chose to trust.

That holds until one of three things happens. The provider is compromised or has a bug that reflects a user-controlled value into the result. The provider's base URL is configurable, as it is here, and someone points it at a proxy. Or the provider returns a legitimate URL on a storage host that redirects.

A reviewer on the project filed the issue after seeing a new provider copy the Atlas download code, gap included. Other code paths, including another provider, already used the guard. This one had been written without it.

## Why the guard checks the socket

The guard lives in one module, and its design is the interesting part. I did not write it. I am describing it because it gets right what most SSRF checks get wrong.

The obvious check is: parse the URL, resolve the host name, refuse if the address is private. The module has that check, and its own documentation says it must never be relied on alone. There are several ways the address you checked is not the address you connect to:

- **DNS rebinding.** The check resolves the name, then the HTTP client resolves it again. Whoever controls the DNS zone can answer the first lookup with a public address and the second with `127.0.0.1`.
- **Spelling.** `requests` decodes some percent-escapes in the host, so `http://169.254.169%2e254/` is checked as one string and connected to as another. IPv4 addresses can also be written as a single integer, in hex or in octal.
- **IPv6 wrappers.** `::ffff:127.0.0.1` is loopback, but Python's `IPv6Address("::ffff:127.0.0.1").is_loopback` is false. The same goes for IPv4 addresses embedded in 6to4, Teredo and ISATAP addresses.
- **Redirects.** The first URL passes, and the `Location` header of its response is never checked.

So the real check is somewhere else. The module installs its own connection class into the session, and validates the address of each socket after it is connected and before anything is written to it:

~~~python
class _GuardedHTTPConnection(HTTPConnection):
    def _new_conn(self) -> socket.socket:
        sock = super()._new_conn()
        try:
            _check_socket(sock)
        except BaseException:
            sock.close()
            raise
        return sock
~~~

`_check_socket` calls `getpeername()` and judges that address. At this point there is nothing left to disagree about. The name has been resolved, the redirect has been followed, the spelling has been decoded, and the operating system reports where the connection actually goes. Every new connection goes through it, including the ones made for redirects. For HTTPS the check runs before the TLS handshake.

Two more details I liked. The address test uses `is_global` and not a hand-written list of private ranges, because a list tends to miss the carrier-grade NAT range `100.64.0.0/10`. And the session ignores proxy settings from the environment, because through a proxy the peer address is the proxy's and tells you nothing about the destination.

## The fix

With that in place, [the fix](https://github.com/invoke-ai/InvokeAI/pull/10394) is to use it:

~~~python
try:
    with build_guarded_session() as session:
        response = session.get(url, timeout=_DOWNLOAD_TIMEOUT, stream=True)

        with response:
            ...  # status check, size cap, read the body in chunks
except UnsafeDownloadURLException as exc:
    raise ExternalProviderRequestError("Atlas Cloud returned an unsafe image URL") from exc
except requests.RequestException as exc:
    raise ExternalProviderRequestError(f"Failed to download image from Atlas Cloud: {exc}") from exc
~~~

Two things changed besides the session.

The code that reads the body moved inside the `with` block. With `stream=True` the body is read after `get` returns, so the session has to stay open until the last chunk.

A refused URL gets a fixed message. The original exception is kept as the cause, but its text does not go into the message the caller sees. That closes the second half of the problem, where the error said what was listening at the address.

## A test that proves nothing was sent

The usual way to test this is to mock `requests.get` and assert that it raises. That tests the mock. If someone later swaps the guarded session for a plain one, a mock that raises on demand will keep passing.

The test in this change starts a real HTTP server on the loopback interface, serving a real PNG, and has the fake provider return its address as the result URL:

~~~python
server = http.server.HTTPServer(("127.0.0.1", 0), _ImageHandler)
threading.Thread(target=server.serve_forever, daemon=True).start()
result_url = f"http://127.0.0.1:{server.server_address[1]}/x.png"
...
with pytest.raises(ExternalProviderRequestError, match="^Atlas Cloud returned an unsafe image URL$") as error:
    provider.generate(_request())
...
assert isinstance(error.value.__cause__, UnsafeDownloadURLException)
assert _ImageHandler.requests_served == 0
~~~

The last line is the one that matters. On the old code the test fails in the most convincing way available: the download succeeds, the provider returns an image, and the server has counted one request. With the fix, the counter stays at zero.

Serving a valid PNG is deliberate. If the server returned garbage, the old code would also raise an error, a different one, and a loosely written assertion could pass for the wrong reason.

The reviewer approved it and left one note. The request counter is a class attribute, so it would carry over if another test used the same handler. I reset it at the start of the test, and checked that with a throwaway test that leaves the counter at 3 and runs first. The change was merged 70 minutes after I opened it.

## What I took from it

- **Check the connection, not the URL.** Any check made before the HTTP client runs is a prediction about what the client will do. The peer address of the connected socket is a fact.
- **A guard needs to be the only way out.** The module was thorough, and one `requests.get` next to it was enough. The new provider that copied the unguarded code shows how that spreads. A lint rule that bans plain `requests.get` in the providers directory would catch the next one.
- **"Trusted" describes the operator's intent, not the bytes.** A URL in an API response is input.
- **For a "must not happen" test, count on the receiving side.** A server that records zero requests is stronger evidence than a client that raised.
