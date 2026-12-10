---
title: "Warp's Project Explorer goes stale after git checkout, and what I could not prove"
date: 2026-11-03 10:00:00
tags: [macos, fsevents, warp, git, debugging]
categories:
---
In June I narrowed [Warp issue #7900](https://github.com/warpdotdev/warp/issues/7900), "Project Explorer does not Refresh", from "it doesn't refresh" to "it doesn't refresh after `git checkout`". One branch switch left the Explorer listing 11 workflow files when the disk had 2. I never finished the test that would confirm it, I never posted my findings on the issue, and the issue is still open. This is a write-up of what I did find and what I did not. <!-- more -->

## The bug

The issue was opened in October 2025. The Project Explorer shows stale file listings after the filesystem changes. Click a file that is gone and you get "Failed to load file". It has the `bug` label and 42 comments, from macOS and Windows users on several Warp versions. The last comment I can see is from 2 November.

None of the comments says what triggers it. That was the part I wanted to pin down.

## What I tried first

I built a small repo, `warp-explorer-test`, with three directory shapes: `.github/workflows` (hidden, two levels deep), `.config/nested/deep` (hidden, three levels) and a plain `src/components`. I wrote a script that could delete a file, wipe all but one workflow, print the real state of the disk and reset everything.

Then I ran `rm`, `touch` and `mkdir` from another tab while the Explorer sat in the background. All of them refreshed. So hidden folders and nesting depth were not the cause. That ruled out the two things I had suspected most.

## The real repro

The failing case was not in the harness. It was in one of my own repos, on macOS 26.5.1 with Warp v0.2026.06.17.09.49.01. I had left a `.github/workflows` tab open in the Explorer, then ran `git checkout main` in a terminal. The branch I switched from had 11 workflow files. `main` had 2.

The Explorer still showed 11. Nobody had deleted those nine files one by one. The reflog has a single entry for the switch, at 19:16 that day.

That is the useful difference. Single-file changes were picked up. A bulk change made by git was not.

## The hypothesis

My notes say this:

> Warp's file watcher relies on granular FSEvents, but git's bulk operations don't emit those granular events.

I wrote that down as a hypothesis, and that is all it ever was. Reading the Warp source later, I am less sure of it. `crates/watcher/src/lib.rs` wraps the `notify` crate with `notify-debouncer-full`, and Warp pins its own fork of that crate. The watcher collects events inside a debounce window and merges them. Its own comment says:

~~~rust
// A path that is created and then modified within the debounce window
// should be considered "added".
~~~

A checkout that rewrites nine files inside one window is exactly the load a merge step like this has to handle. I have not shown that it handles it wrongly. I also have not shown that git's file writes bypass FSEvents. Git removes files with ordinary unlinks, and I would expect macOS to report those. I did not measure it.

So the honest version is: the symptom is reproducible in one real repo, and the explanation is a guess.

## The test I did not finish

The harness had two branches, `main` with 6 workflows and `slim` with 2. The plan was simple.

1. Leave the Explorer in a background tab.
2. Run `git checkout slim` and see whether it still lists 6 files.
3. Run `git checkout main` and see whether the 4 files come back.

The notes end with those steps still unchecked. The harness directory is no longer on my machine, so I cannot run it today. That means I never got a clean, minimal repro that someone else could run, and I never tested the one thing that would separate the hypotheses: whether `rm a b c d` in one command stales the Explorer the way `git checkout` does.

## What happened on the issue

I did not comment on #7900. I searched for a comment or pull request of mine that touches the Explorer's refresh logic and found none.

Other people tried. In August a user posted a [pull request](https://github.com/warpdotdev/warp/pull/15683) that targets deleted files lingering in the Explorer. It covered three causes:

1. Deletions reported under a symlinked path, like `/tmp` pointing to `/private/tmp` on macOS, were dropped.
2. A failed per-directory watch registration was silently ignored.
3. Deleting a file that something else had already removed returned `NotFound` and left the stale tree entry.

That pull request was closed on 15 September without being merged. It does not say anything about `git checkout`, and my repo was not under a symlinked root. I do not know if it would have fixed my case.

The one pull request I have open against Warp is [a different bug](https://github.com/warpdotdev/warp/pull/16958): a crash in the file tree sort. It is still open too.

## What I take from it

- A good narrowing is not a diagnosis. "Bulk git operations" is a better bug title than "doesn't refresh", but it is still a title.
- The real repro was the one I did not build. The synthetic harness passed every test I gave it. The only failure came from a tab I had left open in a real repo.
- Writing "Will post a comment" in a to-do list does not post a comment. If I had finished the last test, the issue would have one precise data point it still lacks.

If you hit this on macOS, the useful report is small: Warp version, the exact git command, and the file counts on screen and on disk. Everyone else on the issue has said "same here". That is not enough to find the cause.
