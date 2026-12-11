---
title: "A version string that changed after it was read: zero-copy strings in a Go MySQL client"
date: 2026-09-30 21:15:00
tags: [go, mysql, open-source, debugging]
categories:
---
[WAL-G](https://github.com/wal-g/wal-g) is a backup tool for PostgreSQL, MySQL and other databases. A user reported that the MariaDB version stored with their backups was garbage: `0-1-137584riaDB-deb12-log` instead of `11.4.10-MariaDB-deb12-log`. Go strings are immutable, so a string that changes after you read it should be impossible. [The fix](https://github.com/wal-g/wal-g/pull/2598) was two calls to `strings.Clone`. <!-- more -->

## Reading the corrupted value

The broken string explains itself once you put it next to the two values involved:

~~~text
11.4.10-MariaDB-deb12-log     the version
0-1-137584                    the GTID position, fetched next
0-1-137584riaDB-deb12-log     what was stored
~~~

The first ten bytes of the version were overwritten by the ten bytes of the next query's result. The tail is untouched. So the version string and the second result were sharing memory.

## Where the sharing comes from

WAL-G talks to MySQL through the go-mysql client library. To read a single value it runs a query and calls `GetString` on the result:

~~~go
func fetchMySQLVariable(conn *client.Conn, variable string) (string, error) {
    r, err := conn.Execute("SELECT @@" + variable)
    if err != nil {
        return "", err
    }
    defer r.Close()
    return r.GetString(0, 0)
}
~~~

Inside the library, `GetString` turns the raw bytes of the row into a string with this helper:

~~~go
func ByteSliceToString(b []byte) string {
    return unsafe.String(unsafe.SliceData(b), len(b))
}
~~~

That is a zero-copy conversion. The string header points straight at the byte slice. No allocation, no copy, and that is the point of it: a client reading millions of rows does not want to copy every field.

The bytes it points at belong to the connection's read buffer. The buffer is reused. When the next query runs on the same connection, its response is read into the same memory, and every string that still points there now shows the new bytes.

The language still treats the string as immutable. `unsafe` is the package where the compiler stops enforcing that for you.

## Why it only showed up sometimes

Most callers use the value right away: compare it, parse it, log it, and drop it. A string that lives for a few lines before the next query is never seen in its corrupted state.

The backup path is different. It fetches the server version, keeps it, then runs more queries on the same connection to find the flavour and the GTID position, and only then writes everything into the backup's metadata. By that time the version string points at the answer to a later question.

The consequence goes beyond an odd-looking field. WAL-G compares the stored version with the current one when deciding whether an incremental backup is allowed. A corrupted version never matches, so the tool decides the server has been upgraded and falls back to a full backup.

## The fix

The value has to be copied out of the buffer before the function returns it:

~~~go
value, err := r.GetString(0, 0)
return strings.Clone(value), err
~~~

`strings.Clone` allocates fresh memory and copies the bytes. The same change went into `getServerUUID`, which had the same shape. Two functions, four changed lines.

I put the copy in WAL-G rather than proposing a change to the library. The library's choice is a fair trade for its main job, and the cost here is one small allocation per fetched variable. The rule the caller has to follow is simple: a string from a result set is valid until the next query, so if you keep it, clone it.

## A test that reproduces the exact corruption

A bug like this is easy to "fix" without proof. I wanted a test that produced the string from the bug report.

go-mysql ships a server implementation as well as a client, so the test runs both in one process, connected by `net.Pipe`. The fake server knows two queries:

~~~go
"SELECT @@version":                 "11.4.10-MariaDB-deb12-log",
"SELECT @@global.gtid_current_pos": "0-1-137584",
~~~

The test connects, fetches the version, runs the GTID query on the same connection, and then checks the version it fetched first:

~~~go
version, err := getMySQLVersion(conn)
require.NoError(t, err)
_, err = getMySQLGTIDExecuted(conn, gomysql.MariaDBFlavor)
require.NoError(t, err)

assert.Equal(t, "11.4.10-MariaDB-deb12-log", version)
~~~

Without the fix it fails with `actual: "0-1-137584riaDB-deb12-log"`, character for character what the user reported. I ran it twenty times each way: twenty failures before, twenty passes after. It needs no database and no Docker, so it runs with the normal unit tests.

The pull request also said what I had not run: the Docker-based integration tests and the linter. It was merged two days later.

## What to look for

This class of bug is easy to recognise once you have seen one:

- A value is correct when read and wrong later, with no code in between that touches it.
- The wrong value contains a piece of some other, later value.
- The length is right and the tail is right. Only a prefix has changed.

In Go the usual sources are the same few: a string or slice built with `unsafe` over a reused buffer, a `[]byte` from `bufio.Scanner.Bytes()` kept past the next `Scan`, or a slice from a pooled buffer kept after the buffer went back to the pool. In each case the fix is the same as here. Copy at the point where the value starts to outlive the thing it borrows from, and nowhere else.
