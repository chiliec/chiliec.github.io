---
title: The on-device model said it was downloading. It was switched off.
date: 2026-10-30 10:00:00
tags: [swift, ios, foundation-models, apple-intelligence, retrospective]
categories:
---
Two of my iOS apps, [TalkNative](https://apps.apple.com/us/app/talknative-ai/id6815671273) and [Flirty](https://apps.apple.com/us/app/flirty-reply-assistant/id6818101304), generate text with Apple's Foundation Models framework, and both have been on the App Store since October 2026. The framework documents `appleIntelligenceNotEnabled` and `modelNotReady` as two different reasons for being unavailable. On an iPhone 17e with Apple Intelligence switched off in Settings, I got `modelNotReady`. My first "still downloading, try again shortly" screen was telling people to wait for a download that would never start. <!-- more -->

Both repos are public: [chiliec/flirty](https://github.com/chiliec/flirty) and [chiliec/TalkNative](https://github.com/chiliec/TalkNative).

## The gate

Both apps need Apple Intelligence, so both start with a gate. If the model is not available, the user sees a screen that says why. Flirty's version is short:

~~~swift
switch SystemLanguageModel.default.availability {
case .available:
    return .available
case .unavailable(.appleIntelligenceNotEnabled):
    return .notEnabled
case .unavailable(.deviceNotEligible):
    return .notEligible
case .unavailable(.modelNotReady):
    return .notReady
@unknown default:
    return .notEligible
}
~~~

I wrote the first version in April from the documentation. Three reasons, three screens. "Not enabled" says to turn it on in Settings. "Not ready" says the model is downloading. "Not eligible" says the device is too old.

The simulator has no model, so none of this ran against a real model until I tested on an iPhone in August.

## What the device said

That day I put Flirty on a real phone. The commit that fixed it has the whole finding in its message:

> iOS 26 returns .unavailable(.modelNotReady) when Apple Intelligence is switched off, not .appleIntelligenceNotEnabled as documented. Verified on an iPhone 17e: an eligible device with the toggle off reports modelNotReady.

The commit also added a debug string, `availabilityDiagnostic`, that prints the raw value on every check and shows under the message in DEBUG builds. Its message says that log "is what identified the modelNotReady behaviour in a single device launch". I would add something like it to any code that branches on a system state I cannot reproduce on the simulator.

After the fix, the "not ready" copy covers both cases: turn Apple Intelligence on, or wait for the download. I kept the `.notEnabled` branch, but I noted in the repo's `CLAUDE.md` that it may be unreachable on iOS 26.

## Three ways the state changes

Availability is not fixed for the life of the process. Flirty has three triggers that re-run the check, and each one came from a separate commit.

**On foreground.** The first gate had no retry. A user who followed the "turn it on in Settings" instructions and came back saw the same screen. My commit message from that day: "force-quitting as the only way out." The fix re-checks on `scenePhase == .active` and adds a retry button.

**On a timer.** A download that finishes happens with no tap and no scene change, so neither trigger above sees it. The next day:

~~~swift
.task(id: availability) {
    guard availability == .notReady else { return }
    while !Task.isCancelled {
        try? await Task.sleep(for: .seconds(15))
        guard !Task.isCancelled else { return }
        checkAvailability()
    }
}
~~~

It polls every 15 seconds, and only in the `.notReady` state. The other states need a trip to Settings, which comes back through `scenePhase`, and `.notEligible` is permanent. The commit says I verified it on a device at 16-second intervals. The framework docs advise 10 to 30 seconds, and 15 sits inside that.

**In the keyboard.** TalkNative also has a keyboard extension, which can stay alive across all of this. Its view model originally copied availability into a `let` at init, and once it said "unavailable" it never looked again. The fix (`63288b0`, the same day) turns that `let` into a closure that is read on demand, so the panel recovers in place when the model becomes ready.

## What "Open Settings" cannot do

Both apps show an Open Settings button. It opens the app's own pane in Settings, because `openSettingsURLString` means that by definition, and the pane has no Apple Intelligence toggle. In Flirty my first copy named the path "Settings > Apple Intelligence & Siri", so the button contradicted the sentence next to it. I fixed it in `17125f5`, "describe where Open Settings actually lands".

A deep link would fix it. The `App-prefs:` URLs are private API, and the TalkNative commit that dealt with this says they land on the Settings root since iOS 18.1 anyway. So TalkNative's screen shows numbered steps instead, and one of them is "Tap ‹ Settings to go back", with a footnote saying why that step exists.

## Where TalkNative still has the old assumption

This is the part I should be honest about. Flirty's `modelNotReady` finding was in the repo on August 1. TalkNative has that same case, and its screen is still the documented version:

~~~swift
case .modelNotReady: return "Apple Intelligence is downloading"
...
case .modelNotReady:
    return "Come back in a few minutes. To check progress:"
~~~

Its steps for that case end at "Apple Intelligence & Siri". They do not say to turn anything on. If TalkNative behaves like Flirty did, a user with the toggle off gets told to come back in a few minutes. I know of no report of that. I have not confirmed it on a device, because the only phone I have paired for TalkNative is an iPhone 13 Pro, which has no Apple Intelligence. TalkNative has no polling timer either. It re-checks on `scenePhase` and, in the keyboard, on text changes.

## What I would do differently

I would run the gate on a real phone before building the screens, with the toggle off, on and mid-download. The simulator cannot return any of these, and I built three screens on the assumption that the docs were right.

I would also have written the finding down where both apps could see it. The note went into Flirty's `CLAUDE.md` and never reached TalkNative. Two apps with the same bug and one fix is the cost of keeping notes per repo.

TalkNative's `modelNotReady` screen still needs the Flirty copy, and a test on a real iPhone with the toggle off.
