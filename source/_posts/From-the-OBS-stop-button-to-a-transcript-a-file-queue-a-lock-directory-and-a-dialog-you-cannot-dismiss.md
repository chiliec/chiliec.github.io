---
title: "From the OBS stop button to a transcript: a file queue, a lock directory and a dialog you cannot dismiss"
date: 2026-11-01 19:50:00
tags: [obs, bash, macos, lua, automation]
categories:
---
We record work calls with OBS and send them to Whisperwise, our transcription service. Done by hand that means finding the file, shrinking it and uploading it after every call. [obs-autocompress](https://github.com/NxtGnSft/obs-autocompress) removes the steps: stop the recording, answer one question, get a link. It is about 630 lines of Lua, PowerShell and bash with no daemon and no database. This post covers the macOS half, where most of the work turned out to be in what happens when something is interrupted. <!-- more -->

## The OBS side is fifty lines

OBS runs Lua scripts and fires an event when a recording stops. The script asks for the path of the last recording and does two things with it:

~~~lua
local function on_event(event)
    if event == obs.OBS_FRONTEND_EVENT_RECORDING_STOPPED then
        local path = obs.obs_frontend_get_last_recording()
        if path and path ~= "" then enqueue(path) end
    end
end
~~~

`enqueue` writes the path into a new text file in a `queue/` folder, then starts the worker in the background.

The background part is not optional. `os.execute` in OBS blocks the whole interface until the command returns, so the worker is started with `nohup ... &` and OBS gets control back at once.

Why a file and not an argument to the worker? Because the worker may not get to it. It may already be busy with an earlier recording. The machine may be shut down. A file per recording means the work still exists after any of that.

## Not re-encoding anything

On Windows the tool re-encodes the video with HandBrake. On macOS it does not: the transcript only needs audio, and the server accepts uploads up to 500 MB. An hour of screen recording is around 2.7 GB.

So the Mac worker does not compress. It copies the audio track out:

~~~bash
ffmpeg -hide_banner -loglevel warning -stats -y -i "$input" -vn -c:a copy "$output"
~~~

`-vn` drops the video and `-c:a copy` copies the audio stream without decoding it. An hour of meeting becomes about 85 MB in a few seconds, bit for bit the audio OBS recorded. The condition is that OBS records AAC audio, since that is what an `.m4a` file can hold. The README says to set that.

## Is the file finished?

The stop event does not mean the file is complete. OBS may still be writing. The worker waits until the size stops changing:

~~~bash
wait_stable() {
    local last=-1 size i
    for ((i = 0; i < 720; i++)); do
        size=$(stat -f %z "$1" 2>/dev/null || echo -1)
        [[ $size -gt 0 && $size == "$last" ]] && return 0
        last=$size; sleep 5
    done
    return 1
}
~~~

Two equal readings five seconds apart, and it has to be non-empty. It gives up after an hour. Polling is crude, and it does not depend on knowing anything about how OBS finishes a file.

## One worker at a time

Every stop event starts a worker. Two recordings in quick succession means two workers, which would mean two dialogs on screen asking about different files. So there is a lock:

~~~bash
until mkdir "$LOCK" 2>/dev/null; do
    holder=$(cat "$LOCK/pid" 2>/dev/null)
    if [[ -n $holder ]] && ! kill -0 "$holder" 2>/dev/null; then rm -rf "$LOCK"; continue; fi
    sleep 5
done
echo $$ > "$LOCK/pid"
trap 'rm -rf "$LOCK"' EXIT
~~~

`mkdir` either creates the directory or fails because it exists, in one step, so two workers cannot both succeed. It needs no extra tool, which matters because macOS does not ship `flock`.

The weakness of any lock file is a holder that died without cleaning up. The worker writes its process ID inside the lock, and a waiting worker checks whether that process is still alive. If not, it removes the lock and tries again.

The second worker does not exit when it finds the lock taken. It waits, then drains whatever is left in the queue. Usually that is nothing, because the first worker already took it. But there is a moment when the first worker has seen an empty queue and is about to exit, and a file dropped in that moment would otherwise sit there until the next recording.

## A question that does not go away

A notification can be dismissed without a decision, and then the recording never reaches the transcript, which is the outcome the tool exists to prevent.

So the question is a modal dialog with two buttons, Send and "No, keep it", and no Cancel:

~~~applescript
set r to display dialog (item 1 of a) default answer (item 2 of a) with title "Whisperwise" ¬
    buttons {item 3 of a, item 4 of a} default button (item 4 of a) giving up after 60
if gave up of r then return "again"
~~~

Without a Cancel button, Escape does nothing. If nobody answers for a minute the dialog closes itself, returns "again", and the loop shows it again with a beep. The only ways out are the two answers.

That is deliberately annoying, and "No, keep it" is always one click away. What the design removes is the third outcome, where the question disappears and nobody decided.

The queue file is deleted only after an answer. Shut the laptop with the dialog open and the question comes back the next time a worker runs.

## Errors go into the same dialog

If the token is missing or the project list cannot be fetched, the worker does not fail and log it. It puts the error text at the top of the same question and asks again. Fix the network, click Send, and it retries. An upload that fails does the same, with the server's message.

A background script has nowhere else to show an error that a person will see. A log file is where errors go to be found a week later.

## Small things

**PATH.** OBS started from Finder has a minimal `PATH` without Homebrew, so `ffmpeg` and `jq` are not found. The worker adds the Homebrew directories itself near the top.

**bash 3.2.** The worker runs under `/bin/bash`, which on macOS is version 3.2. With `set -u`, this line crashed with `unbound variable`:

~~~bash
name=$(choose "Проект для «$title»:" "${names[@]}")
~~~

The old bash took the bytes of the closing `»` as part of the variable name. Writing `${title}` fixes it.

**Editing a running script.** Bash reads a script as it executes it, not all at once. The worker can sit for an hour with a dialog open. Saving an edit to `worker.sh` during that hour makes it continue from the same byte position in different text. The README carries a warning about it.

**User text in a form field.** The title is typed by a person and sent with curl. With `-F`, a value beginning with `@` or `<` means "read this from a file". The title and project ID go through `--form-string`, which sends the value as it is. Only the audio file uses `-F`.

**The token.** On macOS it lives in the Keychain and is read with `security` at upload time. The config file on the Mac only holds the interface language.

## What it does not have

No daemon, no launch agent, no state other than files: `queue/` for work to do, `failed/` for extractions that broke, and a log. Retrying a failure is `mv failed/*.txt queue/` and running the worker. Running the worker with a file path queues that file, which is also how older recordings get sent.

Every piece of state is something you can see in Finder and fix by moving a file. For a tool that other people install and I am not there to debug, that is the property that matters most.

All seven commits are from one day. The first is the Windows version, the second adds macOS, the third fixes the bash 3.2 crash, and the rest are documentation, a licence and an English interface so the repository could be public.
