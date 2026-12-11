---
title: "Two data races in lefthook's parallel jobs, both from sharing by default"
date: 2026-11-27 20:05:00
tags: [go, concurrency, git, open-source]
categories:
---
[lefthook](https://github.com/evilmartians/lefthook) is a Git hooks manager written in Go. It can run a hook's jobs in parallel, and in November I fixed two data races in that mode. In one, parallel jobs that read standard input sometimes got none. In the other, job names in the output were duplicated or missing. Neither involved a missing lock in the usual sense. In both, goroutines were handed something that looked like their own copy and was not. <!-- more -->

## Race one: one reader, many jobs

Git passes data to some hooks on standard input. A `pre-push` hook, for example, receives the list of refs being pushed. lefthook lets a job ask for that input with `use_stdin: true`.

Standard input can be read once. If three jobs want it, something has to remember the bytes. lefthook had a `CachedReader` for that: it read from the real stdin, saved what it read into a buffer, and after reaching the end it replayed the buffer for the next consumer.

~~~go
n, err := r.in.Read(p)
r.buf = append(r.buf, p[:n]...)
if err == io.EOF {
    r.useBuffer = true
    r.reader = bytes.NewReader(r.buf)
}
return n, err
~~~

That works when jobs run one after another. The first job drains stdin and fills the buffer. The second gets a replay.

With `parallel: true`, all the jobs hold the same `CachedReader` and call `Read` at the same time. Until the first end-of-file, every call goes to the real stdin. Whichever job reads first takes the bytes. The others, reading from the same stream a moment later, find it empty. On top of that, the fields `buf`, `useBuffer` and `reader` are written from several goroutines with nothing guarding them.

A user had reported it as "a pre-push job sometimes gets an empty stdin".

## Read once, hand out copies

[The fix](https://github.com/evilmartians/lefthook/pull/1622) changes what the type offers. It no longer is a reader. It makes readers:

~~~go
func (r *CachedReader) Reader() io.Reader {
    r.mu.Lock()
    defer r.mu.Unlock()

    if !r.cached {
        r.buf, _ = io.ReadAll(r.in)
        r.cached = true
    }

    return bytes.NewReader(r.buf)
}
~~~

The first caller reads all of stdin under a mutex. Every caller gets a new `bytes.Reader` over the same bytes. Each reader has its own position, and the bytes are never modified after they are cached, so any number of jobs can read at once.

The file got shorter: 16 lines added, 32 removed. The old version needed a state machine with a seek back to the start after each replay. The new one has a flag.

The test starts 16 goroutines that each read the whole input and compares what each one got. Against the old code, 15 of the 16 got nothing, and the race detector reported a data race on `Read`. With the fix all 16 get the full input and the detector is quiet.

## Race two: append is not a copy

Jobs can be nested in groups, and each level adds its name to a path that is printed in the output, like `outer ❯ middle ❯ alpha`. Each job gets a scope from its parent, and the scope holds the names so far:

~~~go
extendedScope.names = append(extendedScope.names, groupName)
~~~

and, when a job logs its own name:

~~~go
logName := strings.Join(append(scope.names, name), " ❯ ")
~~~

The second line is a common Go idiom for "this slice plus one more element, temporarily". It is also a write to shared memory.

A slice is a pointer to an array, a length and a capacity. When there is spare capacity, `append` does not allocate. It writes the new element into the existing array, just past the current length, and returns a slice one longer. The original slice is unchanged, in the sense that its length is the same. But the array it points to now has something new in the next slot.

Here is the whole problem in four lines:

~~~go
parent := make([]string, 1, 4)
a := append(parent, "alpha")
b := append(parent, "beta")
fmt.Println(a[1]) // beta
~~~

`a` and `b` share `parent`'s array, and both wrote to slot 1. The second write won.

In lefthook the sibling jobs of a parallel group all append to the scope they inherited, from different goroutines. One job's name overwrites another's in the shared slot. The output shows one name twice and another not at all. The list of excluded files was built the same way and could get mixed up between jobs in the same way.

Whether it happens depends on capacity. If the parent slice is exactly full, `append` allocates a new array and each sibling gets its own. If a previous `append` left room, they share. That depends on nesting depth, which fits the report being about nested groups.

## Always allocate

[The fix](https://github.com/evilmartians/lefthook/pull/1654) replaces `append` with `slices.Concat` in three places:

~~~go
extendedScope.names = slices.Concat(extendedScope.names, []string{groupName})
~~~

`slices.Concat` always builds a new slice. It never writes into the array of its arguments. The scope code already used it for three other fields. Names and excluded files were the two that had been left on `append`.

The test adds a configuration with three levels of nested parallel groups to the existing table. Under the race detector it fails on master with `race detected` and passes with the change. This one was merged in under four hours.

## What the two have in common

In both cases a value was passed to several goroutines as if each had its own.

A `CachedReader` field on the controller looks like "the stdin for this run". It is one object with a read position, and reading moves the position for everyone.

A slice in a struct that is copied for each child looks like "this child's list". Copying the struct copies the pointer, length and capacity. The array is still one array.

Neither is fixed by adding a lock around the use. With a lock, the jobs would take turns reading from the same stream and still get different pieces of it. They would take turns appending and still overwrite each other's slot. The data has to actually be separate: a reader per job, an array per scope.

## How I look for these now

- **`append(shared, x)` used as an expression.** If the result is not assigned back to the same variable, the author wanted a temporary. It is only safe if nothing else can see the spare capacity.
- **An `io.Reader` stored in a struct that outlives one use.** Readers are stateful. Storing the bytes and creating a reader per use is almost always what was meant.
- **A struct copied per goroutine that contains slices or maps.** The copy is shallow.

And run the tests with `-race` on a case that actually exercises the parallel path. Both of these were in code that had tests, and the existing tests did not hit either race. The race detector only reports races that happen during the run.
