---
title: Callback's content is 11 JSON files, and the tests that guard its answer key
date: 2026-10-25 11:35:00
tags: [ios, swift, swiftdata, testing]
categories:
---
[Callback](https://apps.apple.com/us/app/callback-interview-prep/id6796242315) is an offline iOS interview-prep app, and its product is 297 questions and 44 lessons stored as JSON. On 2026-08-04 I found that one topic's correct answers followed the pattern 0, 1, 2, 3, 0, 1, 2, 3, which the existing "answers are spread out" test could not see. <!-- more -->

I covered the app briefly in [Four App Store apps in ten weeks](/post/Four-App-Store-apps-in-ten-weeks/). This post is only about the content system.

## The shape

Content lives in `Packages/AppCore/Sources/AppCore/Content/Resources/`. There is one manifest and one file per topic:

~~~json
{
  "version": 8,
  "topics": ["swift", "memory", "concurrency", "swiftui", "uikit",
             "networking", "persistence", "behavioral", "testing",
             "architecture", "sysdesign"]
}
~~~

Each `topic-<id>.json` holds topic metadata, `lessons` and `questions`. A lesson has a Markdown body and an optional `quickCheck`, which is itself a question. A question has `kind`, `prompt`, `explanation`, `level`, and either `options` plus `correctIndex` or, for self-rated kinds (behavioral, system design), a `rubric` and no options.

It started as one big file. On 2026-07-31 the commit "refactor: split content into a manifest and per-topic files" cut it into the manifest and six topic files, 2,235 lines added, so each authoring batch touches one file.

The loader refuses to guess. A missing or malformed topic file throws, because a partial seed "would look like deleted content to the user".

## How it ships

The JSON is an SPM resource of the `AppCore` package, so it ships inside the app binary. There is no server. On launch, `seedIfNeeded` compares `manifest.version` with `profile.contentVersion`. If the bundle is newer, it upserts by id and stores the new version.

The upsert rewrites author-owned fields and never touches progress: mastery, saved flags, answer records. That is why every content release means bumping `version` by hand. Forget the bump and existing installs keep old text.

One performance fix came with this. A bump would otherwise delete and re-insert every option in the store on the main actor during launch, so `updateQuestion` compares incoming and existing options as ordered pairs and rewrites only when they differ.

## Validation is a test suite over the real files

There is no separate script. `ContentValidationTests` runs inside `swift test --package-path Packages/AppCore`, which CI runs on every push and pull request. The header comment says what it is for: "a malformed topic file fails here, not on a device."

The first version, from 2026-07-31, checked structure:

- ids are globally unique across topics, lessons, questions and quick checks
- a gradable question has a `correctIndex` inside its options
- a self-rated question has a rubric and no key
- a code question has a snippet
- lesson `order` values are contiguous, and the estimated minutes are sane
- every question declares `level` explicitly. The DTO defaults to `.mid`, so the test reads the raw JSON instead

## What it caught

**Quick checks were exempt.** The first guardrails looked only at `topic.questions`. On 2026-08-03 I widened `gradable()` to include the 36 lesson quick checks, and it immediately found `sysdesign-l1-qc` with 3 options instead of 4. The test had existed for days and the defect was older than it.

**Tells.** Multiple-choice banks leak. I added tests on 2026-08-03 for three: no single `correctIndex` above 40% of a topic, the correct option not strictly longest in more than 40% of questions (chance is about 25%), and exactly 4 options. The older topics had only ever put the answer at index 0 or 1. The "fix answer-key tells" commits for five topics came from this.

**Backticks.** Option text renders in a plain `Text`, so a Markdown backtick shows up literally. The Testing topic had them. A test now rejects a monospaced option containing a backtick.

**The cycle.** After those tests passed, `topic-persistence` still had `correctIndex` repeating at lag 4 in 57% of pairs. A cycle of 0,1,2,3 gives 25% per index, comfortably under the 40% cap. A learner four questions in could stop reading the options.

The fix commit explains the details better than I can:

> Rotates the options of three questions (q15, q20, q23) so the correct answer lands on a new index, dropping lag-4 repetition to 39%. Rotation, not rewording: the correct answer's text is character-identical, only its position moved.

The new test, `answerPositionsAreNotSequentiallyPredictable`, checks lags 1 to 6 and fails at 50%. Chance is 25%, and a clean bank can reach the low 40s, so 50% is roughly 2.8 standard deviations out. The commit says it fails at 56% on the old content, where the clustering check passed at 29%.

It measures the sequence in `QuestionOrder.practice` order, because the drill regroups questions by difficulty before showing them. The `memory` topic scored 100% repetition in authored order and 43% as presented. I refactored the comparator into a generic `practiceSorted`, so the test and the drill use the same code and cannot drift apart.

That change bumped the manifest from 7 to 8. `isCorrect` is stored on each answer record, so mastery is unchanged. The only visible effect is the review screen's "You picked" row for someone who had already answered one of the three questions.

## What the tests cannot catch

I also fixed content by hand that no test found. `architecture-q1` had a wrong option that restated the right answer, so a knowledgeable reader could pick either. `uikit-q20` had a backwards `NotificationCenter` fact. And I softened `persistence-q15`, which claimed an inverse inference as fact, down to best practice. These are facts and wording, and only I or a reviewer reads them.

Content changes also broke UI tests that no content test covers. Two failed only in a full `xcodebuild` run. One hardcoded Swift's old 3-lesson list, and one looped over exactly 10 questions when the drill now served 27.

## What I would do differently

- **Write the sequence test on day one.** I tested the distribution, the cheapest check, and found the order the next day.
- **Make the version bump automatic.** A test that fails when topic files changed and `version` did not would remove a manual step that I can forget.
- **Run the full UI suite per content batch.** Per-task reviews ran only `ContentValidationTests`, and the UI regressions surfaced later.
- **Treat the thresholds as heuristics.** 40% and 50% are my numbers, tuned against this bank. They catch the patterns I know about, not every way a question can leak its answer.
