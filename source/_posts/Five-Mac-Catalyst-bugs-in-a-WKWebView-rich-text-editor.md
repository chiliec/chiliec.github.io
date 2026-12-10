---
title: Five Mac Catalyst bugs in a WKWebView rich text editor
date: 2026-11-13 13:00:00
tags: [swift, mac-catalyst, wkwebview, retrospective]
categories:
---
In 2023, part of my work at Symplast was fixing a rich text editor that behaved on iPad and misbehaved on the Mac. The editor is a `contenteditable` page inside a `WKWebView`, the company's public fork of [RichEditorView](https://github.com/SymplastLLC/RichEditorView), and the Mac app is a Catalyst build of the iOS one. Nine of my pull requests to that fork were merged between May and September 2023. Together they add about a hundred lines. <!-- more -->

This is a retrospective, written three years later from the diffs. They are all public, so every snippet below is the code that shipped.

## 1. Right-click threw away the selection

The editor keeps a copy of the current selection so that toolbar actions know what to format. It saved that copy on every `selectionchange`. On the Mac a right-click opens the context menu, the selection changes underneath it, and the saved copy is overwritten with the wrong range.

The fix saves the range when the menu opens, ignores selection changes for a moment, then puts the range back:

~~~javascript
document.addEventListener("selectionchange", (e) => {
    if (!RE.menuSaving) {
        RE.backuprange();
    }
});

document.addEventListener("contextmenu", (e) => {
    RE.menuSaving = true;
    RE.backuprange();
    setTimeout(() => {
        RE.restorerange();
        RE.menuSaving = false;
    }, 10);
});
~~~

The 10 ms timer is not elegant. It is there because the selection change arrives after the `contextmenu` event, and there is no event for "the menu has finished touching your selection".

## 2. Arrow keys arrived too fast

The editor has several entry fields, and `next()` / `prev()` move between them by running JavaScript. On the Mac, with a hardware keyboard, arrow presses and those calls came in quicker than the editor coped with. I added a 200 ms throttle shared by both paths:

~~~swift
private let moveTimeInterval = TimeInterval(0.2)
private var lastMoveTime = Date()

private func isMoveTimeDelayPassed() -> Bool {
#if targetEnvironment(macCatalyst)
    let currentDate = Date()
    guard currentDate > lastMoveTime.addingTimeInterval(moveTimeInterval) else {
        return false
    }
    lastMoveTime = currentDate
    return true
#else
    return true
#endif
}
~~~

`pressesBegan` drops arrow-key presses that fail this check, and `next()` / `prev()` return early.

This one took three pull requests in a single day, and the history shows why. The first version had no `#if`. It throttled the iPad too, where nobody had asked for it. The second PR gated the check, the third gated the `pressesBegan` override. A Catalyst fix that is not wrapped in `targetEnvironment(macCatalyst)` is an iOS change, and I should have treated it as one from the start.

## 3. Pasting from Notes

Text copied from the Notes app did not paste correctly. Notes puts its own type on the pasteboard, `com.apple.notes.richtext`, along with `public.rtf`, and neither is something a `contenteditable` page knows what to do with.

So before the web view pastes, the editor checks for the Notes type, reads the RTF, converts it to HTML through `NSAttributedString`, and writes that back to the pasteboard:

~~~swift
private func convertPasteboardIfNeeded() {
    if UIPasteboard.general.contains(pasteboardTypes: ["com.apple.notes.richtext"]),
        let rtfData = UIPasteboard.general.data(forPasteboardType: "public.rtf") {
        do {
            let rtfOptions = [NSAttributedString.DocumentReadingOptionKey.documentType: NSAttributedString.DocumentType.rtf]
            let attributedStringWithRtf = try NSAttributedString(data: rtfData, options: rtfOptions, documentAttributes: nil)
            if let htmlString = attributedStringWithRtf.toHtml() {
                UIPasteboard.general.setValue(htmlString, forPasteboardType: UTType.html.identifier)
            }
        } catch {
            print(error)
        }
    }
}
~~~

(The shipped version also has a fallback to `kUTTypeHTML` for Catalyst below 14.) `toHtml()` is `data(from:documentAttributes:)` with the `.html` document type.

The cost is that this rewrites the user's pasteboard as a side effect of pasting. I limited it to the one source app the ticket was about, which is why the check is for the Notes type and not for RTF in general.

A follow-up PR the same day added the `import UniformTypeIdentifiers` that the first one was missing.

## 4. The cursor jumped back after an apostrophe

Type `don't` on the Mac and the caret moved back, so the next letter landed in the wrong place. The fix turns spellcheck off for the editor on macOS only:

~~~javascript
window.onload = function () {
    if (isMacOS()) {
        RE.editor.setAttribute("spellcheck", false);
    }
    RE.callback("ready");
};
~~~

I did not find the root cause. I found the switch that made the symptom go away, and the commit message says exactly that. Users lost red underlines in that editor on the Mac and kept a cursor that stays where they type. For people writing long notes all day, that was the right trade, and it is still in the fork today.

## 5. One reload too many

When WebKit kills the web content process, `webViewWebContentProcessDidTerminate` fires and the editor has to rebuild itself. The handler loaded the editor's HTML file, waited for its JavaScript to be ready, called `webView.reload()`, and then restored the text with `setHTML`.

My change is one deleted line: the `reload()`. The page had already been loaded and confirmed ready one step earlier. Reloading it at that point throws the ready page away right before content is written into it. Colleagues had been working on the same ticket earlier that month and the fix was a team effort; this was my part of it.

## Two smaller ones

The toolbar under the editor was positioned with a literal `44` in the same line that already sized it with `view.bounds.height`. And in the company's fork of [JZCalendarWeekView](https://github.com/SymplastLLC/JZCalendarWeekView) I replaced a "find the current maximum zIndex and add one" loop for off-screen event markers with an offset derived from the event's own `y`, so the stacking order no longer depends on layout order.

## What they had in common

None of these needed a rewrite, and none was found by reading code. Each came from someone using a Mac the way Mac users do: right-clicking, holding an arrow key, pasting from Notes, typing fast. An iPad-first test pass does none of those things.

The other pattern is how many fixes are a timer or a platform check. That is what a `contenteditable` inside a web view inside Catalyst gets you: three layers that each have an opinion about selection, keyboard and pasteboard, and no shared event that says when they are done. I would still make the same fixes. I would be quicker to say out loud that the 10 ms and the 200 ms are guesses that held.
