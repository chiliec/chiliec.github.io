---
title: "::first-line on every page: a one-word fix, a counterexample and the spec"
date: 2026-10-31 20:20:00
tags: [python, css, pdf, open-source, code-review]
categories:
---
[WeasyPrint](https://github.com/Kozea/WeasyPrint) turns HTML and CSS into PDF. A user reported that a paragraph with a `::first-line` style got that style again at the top of every page it continued onto. [My fix](https://github.com/Kozea/WeasyPrint/pull/2967) added one condition to one line. The same morning the maintainer told me off for not running the tests and showed me a case my fix broke, and I pushed a second version. Two weeks later he read the specification, concluded that his own case was wrong, and merged the first version. <!-- more -->

## The bug

~~~css
p::first-line { font-weight: bold }
~~~

The first line of the paragraph is bold. If the paragraph is long enough to run onto a second page, the line at the top of that page is the paragraph's ninth or twentieth line. It should not be bold. In WeasyPrint it was.

A paragraph split across pages is laid out once per page. The second time, layout resumes from where the first stopped. The function that lays out a block copies the box's first-line style into the active style at the start:

~~~python
if box.first_line_style is not None:
~~~

It did that on every call, including the calls that resume a block on a later page. So each fragment of the paragraph began with a "first line".

The function already receives a flag that says whether this is the start of the box or a continuation. The fix uses it:

~~~python
if is_start and box.first_line_style is not None:
~~~

The test renders a paragraph on a page ten pixels square, so that it has to break, and asserts that the first line on page one is a `p::first-line` box and the first line on page two is a plain `p` line.

## "Ask your robot to install Ghostscript"

My description listed what I had run: the new test, the other first-line and first-letter tests, and the linter. It then said that the wider layout suite was green except for tests that need Ghostscript, which was not installed on the machine, and that those fail on an unmodified checkout too.

The maintainer's first comment quoted that sentence and replied:

> I'm pretty sure you can ask your robot to install Ghostscript and at least launch the tests locally before opening a pull request.

He was right. I had been honest about the gap, and honesty about a gap you could have closed in two minutes is not worth much. "These failures are unrelated" is a claim the maintainer then has to verify himself, on a change to the layout engine, which is exactly where unrelated-looking failures turn out to be related.

I installed Ghostscript and a second missing library and ran everything: 4347 passed and 2 failed, the same two font tests that fail on main on my machine. I posted the numbers and apologised.

## The counterexample

Six minutes after his first comment he posted a second one, with a case my fix broke:

~~~html
<style>
  @page { margin: 0; size: 10em }
  body { margin: 0 }
  div::first-line { color: red }
</style>
<div>
  <article style="height: 9em; background: pink"></article>
  abc<br> def
</div>
~~~

A `div` contains a tall block and then some text. The block fills the first page, so the text starts on the second. With my change, `abc` was no longer red, because by the time the first line of text was laid out, the `div` was no longer at its start.

That seemed like a fair objection. The first line of text in the `div` is `abc`, wherever it lands. I pushed a second commit within the hour: keep the first-line style pending until a line has actually been laid out, even if that happens on a later page. I added his case as a test. It failed on my first commit and passed on the second.

## Two weeks later

Then nothing happened for two weeks. When the maintainer returned he posted two comments nine minutes apart.

The first said the code from before my pull request was also broken, for a similar example with a shorter block, and that he would find a way to fix it properly.

The second began "This is wrong" and quoted the CSS specification:

> The first formatted line of a block container or multi-column container that contains block-level content (and is not a table wrapper box) is the first formatted line of its first in-flow block-level child. If no such line exists, it has no first formatted line.

Read that against his example. The `div` contains block-level content, the `article`. So the `div`'s first formatted line is the first line of the `article`. The `article` is empty and has no lines. So the `div` has no first formatted line at all, and `abc` should not be red on any page.

His counterexample was not a counterexample. In his words, "my example above is wrong and that your first fix was correct". He merged the original one-condition change. The second commit and its test are not in the merged diff.

## What I got wrong

Not the first fix. The second one.

When he showed me a case that changed behaviour, I treated it as a bug in my change and wrote code to preserve the old result. I did not ask what the correct result was. I had the same specification available that he read two weeks later, and I did not open it.

It is an easy mistake when the other person maintains the project. A maintainer's example carries authority. But an example is a statement about what the code does, and the question in a rendering engine is always what the specification says it should do. Those are different, and here they were opposite.

The useful reply would have been: "That changes, yes. Is the old result right? The spec says the first formatted line of a block with block-level children belongs to its first block child." That would have saved a commit, a test that encoded the wrong behaviour, and possibly the two weeks.

## What he got right

Everything else. He asked for the tests to be run, which was reasonable. He tried to break the change with a concrete case instead of approving a one-line diff on sight. He doubted the old code as well as the new. And when the specification disagreed with his own example, he said so in the thread, in plain words, and merged the version he had argued against.

That last part is the one I would copy. The thread is public and permanent, and it contains a maintainer writing "this is wrong" about his own comment from two weeks earlier.

## Short version

1. Run the whole suite before opening the pull request. If a dependency is missing, install it.
2. A behaviour change is not automatically a regression. Check which behaviour is specified.
3. When a reviewer gives a counterexample, verify the expected result independently before writing code to satisfy it.
4. The smallest fix was the correct one. The version that handled more cases handled a case that should not exist.
