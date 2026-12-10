---
title: "Migrating strangers' apps across Swift versions, 2016–2019"
date: 2026-09-23 21:05:00
tags: [swift, open-source, migration, retrospective]
categories:
---
Between 2016 and 2019 I migrated three iOS projects I did not own to a newer Swift: a blockchain reader from Swift 2 to 3, a calendar library from 4.2 to 5, and a tutorial Tetris clone from Swift 1 straight to 5. All three pull requests were merged. Reading them again years later, one contains a concurrency regression that I wrote, the reviewer approved, and neither of us saw. <!-- more -->

## Swift 2 to 3: the big one

In December 2016 I opened [a pull request](https://github.com/riensen/steem-app/pull/7) against `steem-app`, a small open-source iOS reader for the Steem blockchain. It had been written in Swift 2. Xcode 8 had shipped Swift 3 that autumn, and a Swift 2 project was on borrowed time. The PR is 203 lines added and 228 removed across 12 files, and it was merged two weeks later.

Swift 3 was the release that renamed everything. Most of the diff is the kind of change the migrator does for you:

~~~swift
// before
func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool
let elapsedTime = NSDate().timeIntervalSinceDate(self)
getLinksRegex.matchesInString(linkTag, options: [], range: range)

// after
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey : Any]? = nil) -> Bool
let elapsedTime = Date().timeIntervalSince(self)
getLinksRegex.matches(in: linkTag, options: [], range: range)
~~~

First argument labels, `NS` prefixes dropped, `AnyObject` becoming `Any`. Some of what I left in is migrator residue that I should have cleaned up by hand, like `(newString as NSString).replacingOccurrences(of:with:)` on a value that was already a `String`.

The part that deserved real attention was Grand Central Dispatch. The old code loaded an image and then did this:

~~~swift
dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_BACKGROUND, 0)) {
    dispatch_async(dispatch_get_main_queue()) {
        if let myImg = UIImage(data: imageData) {
            self.imageMap[url] = myImg
            …
~~~

A hop to a background queue whose only job is to hop to the main queue. It looks redundant, and in my version it became:

~~~swift
DispatchQueue.global().async {
    if let myImg = UIImage(data: imageData) {
        self.imageMap[url] = myImg
        …
~~~

I removed the wrong half. The outer hop was the pointless one. The inner one was what guaranteed that the dictionary was only mutated on the main thread and that the UI notification fired there. After my change, several image downloads could write to the same dictionary from a concurrent queue, and the "reload" callback ran off the main thread.

I do not know whether it ever crashed for anyone. A race like that usually works. But it is in the merged diff, and it is the most useful thing I found rereading these PRs: in a mechanical migration, the dangerous lines are the ones where you stop being mechanical. I "simplified" one block among two hundred renamed lines, and that is where the bug is. Nobody reviews line 255 of a rename with fresh eyes.

## Swift 1 to 5: five versions in one evening

In October 2019 I updated [tetromino](https://github.com/ricoz/tetromino/pull/1), the source for a SitePoint tutorial on writing Tetris with SpriteKit. Its project file said `LastUpgradeCheck = 0610`: Xcode 6.1, autumn 2014, Swift 1. Xcode's migrator only steps a version or two at a time, and that gap was five.

So this one was by hand, 117 lines added and 100 removed in 7 files. The code went through every naming era at once:

~~~swift
// Swift 1
SKColor.lightGrayColor()
override func touchesBegan(touches: NSSet, withEvent event: UIEvent)
if CGRectContainsPoint(gameBoardFrame, location)
moveTetrominoTo(.Left)
gameBitmapDynamic.removeAtIndex(line)

// Swift 5
.lightGray
override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?)
if gameBoardFrame.contains(location)
moveTetrominoTo(direction: .left)
gameBitmapDynamic.remove(at: line)
~~~

Enum cases went lowercase, C-style geometry functions became methods, `NSSet` became a typed `Set`, and every function gained a label on its first argument. It was merged the next day.

What made it feasible is that the game was a single scene with no dependencies. The compiler errors were the task list, and when they reached zero the game ran. There was no behaviour to preserve beyond "the blocks fall".

## Swift 4.2 to 5: the boring one

The third is [KVKCalendar](https://github.com/kvyatkovskys/KVKCalendar/pull/5), a calendar component that now has around 800 stars and had far fewer in April 2019. Swift 5 had been out for a month. The PR is 62 lines added, 37 removed, in 19 files, and nearly all the source changes are one rename and one new keyword:

~~~swift
// before
if let idx = events.index(where: { $0.start.day == gesture.view?.tag }) {

// after
if let idx = events.firstIndex(where: { $0.start.day == gesture.view?.tag }) {
~~~

plus `@unknown default:` on switches over system enums. The rest is `SWIFT_VERSION = 5.0`, the podspec, and the CI image.

By 2019 Swift had source stability and it showed. The same job that took a rewrite of every call site in 2016 was a find-and-replace.

That small PR had the longest tail. I sent that library four more over the next four years: a naming cleanup, a README pass, a fix for a timeline line drawn outside the calendar, and a `disabled` selection mode in 2023.

## What the three have in common

Each project was stuck on a Swift that current Xcode had stopped accepting, and each was small enough that I could hold all of it in my head.

A migration is a good first contribution to a stranger's project, for a reason that is also its risk. It is easy to review because nothing is supposed to change. So the reviewer skims, and so does the author. If I did the 2016 one again I would split it in two: one commit with only what the migrator and the compiler forced, and a second with anything I decided myself. The second commit would have been a few lines long, and somebody would have read it.
