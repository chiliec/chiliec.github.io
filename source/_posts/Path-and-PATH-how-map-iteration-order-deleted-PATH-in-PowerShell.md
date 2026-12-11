---
title: "Path and PATH: how map iteration order deleted PATH in PowerShell"
date: 2026-10-08 20:30:00
tags: [go, powershell, windows, open-source]
categories:
---
[direnv](https://github.com/direnv/direnv) loads environment variables when you `cd` into a project. A Windows user reported that under PowerShell 7 it sometimes removed `PATH` completely, along with `SystemRoot` and `ComSpec`, leaving a shell that could not run anything. Sometimes, not always. [The fix](https://github.com/direnv/direnv/pull/1622) moved four lines, and the reason it was "sometimes" is a Go map. <!-- more -->

## Two names for one variable

On Windows the variable is called `Path`. That is the spelling the system uses, and environment variable names there are case-insensitive, so `Path`, `PATH` and `path` are the same variable.

direnv evaluates your `.envrc` in bash, including on Windows. Bash is a Unix program. It normalizes the name to `PATH`.

direnv works by comparing two snapshots: the environment before bash ran and the environment after. It then prints shell code that turns the first into the second. A case-sensitive comparison of those two snapshots sees this:

- `Path` existed before and does not exist now. Remove it.
- `PATH` did not exist before and exists now. Set it.

For PowerShell the output is two statements:

~~~powershell
Remove-Item -LiteralPath 'env:/Path';
${env:PATH}='C:\bin;...';
~~~

In that order it is harmless. PowerShell removes the variable and then creates it again with the new value. In the other order, PowerShell sets the variable and then removes it, because to PowerShell both names mean the same thing. The same happens to every variable whose case bash changed, which is how `SystemRoot` and `ComSpec` vanished too.

## Why the order was random

The PowerShell export function looped over the changes and appended a statement for each:

~~~go
func (sh pwsh) Export(e ShellExport) (string, error) {
    var out string
    for key, value := range e {
        if key != "" {
            if value == nil {
                out += sh.unset(key)
            } else {
                out += sh.export(key, *value)
            }
        }
    }
    return out, nil
}
~~~

`ShellExport` is a map. Go randomizes the iteration order of maps on purpose, on every loop, so that nobody depends on it. This code did depend on it without meaning to. Each time the hook ran, the removal and the assignment came out in an arbitrary order, and whenever the removal came last, the variable was gone.

On Unix shells the same loop is fine. `Path` and `PATH` would be two different variables there, so the order of the two statements does not matter. The bug needs a case-insensitive shell on one side and a case-normalizing one on the other.

## The fix

There are two ways to approach this. One is to make the comparison case-insensitive on Windows, so that `Path` to `PATH` is seen as one change. That touches the core diff logic for every shell. The other is to make the output safe whatever the comparison says: emit every removal first and every assignment after.

I took the second:

~~~go
var unsets, exports string
for key, value := range e {
    if key != "" {
        if value == nil {
            unsets += sh.unset(key)
        } else {
            exports += sh.export(key, *value)
        }
    }
}
return unsets + exports, nil
~~~

An assignment can no longer be undone by a removal of the same variable under another spelling, because all removals have already happened. The order inside each group is still random, and that is fine: two removals do not interact with each other.

It is a narrow change. It affects only PowerShell output, it does not alter what direnv thinks changed, and it holds for any pair of names, not just the ones in the report.

## Testing something random

A test for an ordering bug has to deal with the fact that the bad order shows up only some of the time. One run proves nothing.

The test builds the exact situation from the report, two variables that are each removed under one spelling and set under another:

~~~go
e := ShellExport{}
e.Remove("Path")
e.Add("PATH", `C:\bin`)
e.Remove("SystemRoot")
e.Add("SYSTEMROOT", `C:\WINDOWS`)
~~~

Then it exports a hundred times and checks, each time, that the last `Remove-Item` in the output comes before the first assignment:

~~~go
for i := 0; i < 100; i++ {
    out, err := Pwsh.Export(e)
    if err != nil {
        t.Fatal(err)
    }
    lastRemove := strings.LastIndex(out, "Remove-Item")
    firstAssign := strings.Index(out, "${env:")
    if lastRemove > firstAssign {
        t.Fatalf("assignment emitted before removal: %s", out)
    }
}
~~~

A single export can come out in a safe order by accident, so one run proves nothing. A hundred in a row is a different matter. Before the fix the test fails and prints the bad output, an assignment followed by a `Remove-Item`. After the fix it passes, and I ran it with `-count=5` to be sure.

The test checks the property, not a fixed string. A test that compared the output to one expected string would itself fail at random, because the order inside each group is still arbitrary.

## What I could not check

I did not have Windows or PowerShell where I wrote this. The pull request says so in its last line: the project's PowerShell test target and a real Windows session were not run. What I verified is the Go function's output, and the argument that removals-first is safe rests on how PowerShell treats names, which matches what the issue reporter saw.

That is a real gap, and stating it let the maintainer decide whether it mattered. The change was merged twelve days later without comments.

## The general shape

Two things I look for now when output is built by looping over a map:

1. **Does the order of the output matter to whoever reads it?** For a shell it does. Statements run in sequence.
2. **Can two keys mean the same thing to the reader?** Case-insensitive names, paths with and without a trailing slash, hostnames with different capitalization.

If both answers are yes, the loop has a bug that shows up at random, and sorting or grouping the output is cheaper than explaining to users why it only happens sometimes.
