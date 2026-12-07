Voice mode lets you change a design by speaking: you say "make the sign in button green" and a model carries it out on the canvas while you watch. You reach it three ways: a phone call in a narrow window, a squeeze of an Apple Pencil Pro over the canvas (Squeeze to Talk), and the change field above a selected screen, which you type into or hold to speak. This page explains how the code in [`Layer/Voice`](https://github.com/AngKS/Layer/tree/main/Layer/Voice) turns speech into edits, why it is built that way, and what is still unproven.

![A spoken change, from squeeze to undo step](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/voice-squeeze.gif)

The same video as an [MP4 file](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/voice-squeeze.mp4).

## How it works

Every way in ends at one object, a `VoiceCall`. A call listens, numbers each command, queues it, and hands it to a runner, `VoiceAgent`. The agent describes the canvas to a language model, the model calls Layer's tools one at a time, and the design store keeps the whole command as one undo step. A caption then tells you what happened, in the call pill or in the bubble at the pen tip.

```mermaid
flowchart LR
	A[Squeeze or phone call] --> B[Microphone and speech to text]
	B --> C[Call numbers and queues the command]
	C --> D[Agent describes the canvas]
	D --> E[Model calls tools one at a time]
	E --> F[Store keeps one undo step]
	F --> G[Pill or bubble says what was done]
```

### Two kinds of call

`VoiceCall` ([VoiceCall.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceCall.swift)) has two listening styles.

- **Continuous**, for the phone call. You tap the 56 pt **Start voice mode** button in the bottom right corner of a narrow window (`PhoneButton` in [CallPill.swift](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/CallPill.swift)). `AppModel.startVoiceCall()` builds a call with a `DictationRoute` and a `VoiceAgent`. The route listens the whole time, and a pause ends each command. The button only shows when the window is compact, Draw is off, and no panel is open (`AppModel.offersVoiceMode`). `PhoneLine.shared` allows one phone call across all windows: starting a second ends the first.
- **On request**, for the pencil and the change field. `PencilVoice` makes this call once per design and keeps it idle between squeezes. Each squeeze opens an `Ear`, a fresh route for that one listen, and the squeeze or release that sends calls `VoiceCall.send()`. A pause never ends a pencil command.

A call moves through four phases: `starting`, `listening`, `working`, and `ended`.

### From sound to words

1. `MicrophoneTap` ([MicrophoneTap.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/MicrophoneTap.swift)) asks for microphone access and joins the app's one shared `Microphone`. `AudioEngineHardware` sets the audio session to `.record` with `.measurement`, installs a tap on the input node with buffers of a tenth of a second, and hands each buffer out as an `AudioChunk` (a buffer and the time it arrived, in [AudioChunk.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/AudioChunk.swift)). An audio interruption or a route change, such as a headset plugged in, ends every listener.
2. `AudioLevel` turns each chunk into two levels from 0 to 1, mapping RMS from -50 dB to -10 dB. The waveform keeps the last 28 (`VoiceCall.levelCount`).
3. `AppleSpeechRecogniser` ([AppleSpeechRecogniser.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/AppleSpeechRecogniser.swift)) prefers `SpeechTranscriber` with progressive transcription. When that is missing it falls back to `DictationTranscriber` with short form and far field hints. It tries the device's locale, then US English, and downloads assets through `AssetInventory` once per locale. The design's screen names and element words, up to 100 strings of at most 60 characters (`AppModel.voiceVocabulary`), go to the recogniser as context so it hears them right.
4. `DictationRoute` ([DictationRoute.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/DictationRoute.swift)) feeds phrases to an `UtteranceAssembler` ([VoiceRoute.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceRoute.swift)) every 100 ms. On a phone call a command ends after 1.8 s of quiet, or after 2.5 s of unchanged words in a noisy room. A level of 0.2 or more counts as sound. The route then asks the recogniser to settle and waits up to 1.5 s for its final words. On the pencil, `endsOnPause` is off, and only `finish()` ends a command.

`DictationRoute` is the only real `VoiceRoute` in the app. Every model, on-device or hosted, gets text.

### The call's queue

`VoiceCall` turns route events into commands.

- **It numbers every command** as it is given: a pencil listen when you send it, a typed change when you submit it. The queue stays in number order, and the worker never starts a command while a listen sent before it is still settling its words. A sent listen that never answers is closed after 3 s (`finishWait`), with "Didn't catch the end of that."
- **It acts on some words itself** (`localAction(for:)`). "Stop" or "cancel", alone or with "please" or "thanks", cancels the running command and drops the queued commands given before it. They never reach a model. "Hang up", "end call", "goodbye" and "bye" end a phone call. On the pencil's call they act as "stop".
- **It lets chatter go** (`isWorthAsking`). One word on its own is dropped unless it is one of ten commands: undo, redo, delete, duplicate, bigger, larger, smaller, bold, centre, center.
- **It joins a cut sentence** on a phone call. A command that ends on a word that needs more ("to", "the", "below", "make") waits up to 4 s (`fragmentWait`) and is joined to what comes next.
- **It takes turns with the design's other call.** Each design has one `VoiceCommandGate` (`AppModel.voiceCommands`), and both the phone call and the pencil's call enter it before a command runs. A command behind another shows "Waiting for the last command…".

### The agent and its profiles

`VoiceAgent` ([VoiceAgent.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceAgent.swift)) keeps one `LanguageModelSession` for the call. It warms the session as the call starts and again after a command is stopped or fails. After 40 commands it starts a fresh one. For each command, `run(_:about:)` takes five steps:

1. It resets the toolbox and captures a new `CanvasPicture`.
2. It adds a hint for the target. A squeeze over empty canvas says "a description of a screen means a new screen there". A squeeze over a thing names it, using `CanvasPicture.selectionInWords`, for example `E2, the button "Sign in" on S1`. A screen edit says the change is for that screen and nothing else.
3. It opens a held edit, `DesignStore.beginHeldEdit`, so that every tool call in the command lands in one undo step. The step is named **Voice Command**, or **Change Screen** for a screen edit.
4. It checks for a correction (see below), then calls `session.respond(to:)`.
5. It closes the held edit and returns a `VoiceOutcome`: the lines the tools wrote, what the model said, a problem, or "stopped".

`VoiceProfile` ([VoiceProfile.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceProfile.swift)) is a Foundation Models `DynamicProfile`. Its body picks one of two setups from the design's model choice:

| | Hosted model (Anthropic, OpenAI, LM Studio) | On-device model (Apple Intelligence) |
|---|---|---|
| Rules | `VoiceRules.full` | `VoiceRules.compact`, shorter again on an empty canvas |
| Canvas picture | Every screen in full | The screen in focus in full, the rest by name and element count |
| Tools | All 25 | 23, without `setLayout` and `reorder`. Six on an empty canvas |
| History kept | The last 6 commands | The last 2 commands |
| Reply limit | 8,192 tokens (LM Studio, OpenAI), 1,024 (Anthropic) | 200 tokens, greedy sampling |
| Canvas told again after each tool | Yes | No, once per command |
| Repeat guard | On | Off |

The pencil's call has no `endCall` tool, so its lists are one shorter. A screen edit also drops `createScreen`.

The on-device profile has to fit the model's 8,192-token context. With one screen on the canvas it measured 3,290 tokens through 2026-11-27, and 3,395 after the component catalogue on 2026-12-01, against a bar of 3,400 (commit [`94a697a`](https://github.com/AngKS/Layer/commit/94a697a)).

### How the model sees the canvas

`CanvasPicture` ([CanvasPicture.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/CanvasPicture.swift), filled by [CanvasPicture+Capture.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/CanvasPicture+Capture.swift)) is a text snapshot that `CanvasBrief` puts at the end of the instructions. Each screen is a line with a handle, name, size and layout, marked `[in view]` when more than 30% of it shows and `[selected]` when selected. Each element is a line with its handle, kind, words (cut at 48 characters), frame, angle and looks, with marks such as `[pinned]`, `[locked]` and `[hidden]`. Children are indented under their row, column, grid or card. Drawings are left out, so voice can't change ink.

`VoiceHandles` ([VoiceHandles.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceHandles.swift)) gives each screen a handle `S1`, `S2` and each element `E1`, `E2`, fixed for the life of the agent. The model names things only by handle. Handles never reach you: `VoiceToolbox.inWords(_:)` rewrites every handle in the model's words and in the tool lines as the thing it stands for, such as the screen "Login".

### The tools

`VoiceTools` ([VoiceTools.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceTools.swift)) defines 25 Foundation Models tools, each a thin wrapper over a `VoiceActing` method. `VoiceToolbox` carries them out against the store, split by family:

- [VoiceToolbox+Screens](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceToolbox+Screens.swift): `createScreen`, `renameScreen`, `deleteScreen`, `tidyScreen`, `changeScreenDevice`.
- [VoiceToolbox+Elements](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceToolbox+Elements.swift): `addElement`, `setText`, `styleElement`, `moveElement`, `rotateElement`, `duplicateElement`, `deleteElement`.
- [VoiceToolbox+Arranging](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceToolbox+Arranging.swift): `placeElement`, `stackElements`, `alignElement`.
- [VoiceToolbox+Structure](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceToolbox+Structure.swift): `groupElements`, `setLayout`, `ungroup`, `reorder`.
- [VoiceToolbox+Canvas](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceToolbox+Canvas.swift): `show`, `pan`, `zoom`.
- [VoiceToolbox+History](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceToolbox+History.swift): `undo`, `redo`. `endCall` lives in the core file.

Every argument is text. Each tool returns one short line, such as "Made the button blue", and the toolbox keeps it as a `done` line or a `failed` line. As a tool runs, the pill shows its step ("Restyling…", from `VoiceTools.step(for:)`). A tool that changes an element first reveals and selects it, so the canvas pans to it and "it" means that element next time.

Several guards sit in the toolbox and the agent, not in the prompt:

- **Deletes.** `deleteElement` and `deleteScreen` go ahead only if the spoken words ask to remove something (`VoiceToolbox.asksToRemove`: "delete", "remove", "get rid", "take out", and others). Otherwise the line is "That would have deleted something you didn't ask to remove, so nothing was changed."
- **The repeat guard** (`guardsRepeats`, hosted only). A tool may change one property of one thing once per command, plus once for each "then", "again", "once more", "<n> more" or "<n> more times" said. A number may go back the other way once. A refused repeat tells the model the command is done.
- **Stop after five.** After 5 calls in a row that change nothing (`callsChangingNothingBeforeStopping`), the agent throws out of the session. If one of those calls was refused, or the command changed nothing at all, you see "I couldn't get that to work, so I stopped. Try saying it another way." Otherwise the command ends quietly as done. What it changed stays as its one undo step.
- **Order within one answer.** The on-device model asks for all of a command's tools in one answer, and the framework would run them at once. `VoiceToolTurns` and `TakingTurns` make each call wait for the ones ahead of it in the transcript, with 10 s of patience. Hosted requests ask for no parallel calls (`parallel_tool_calls: false` for OpenAI and LM Studio, `disable_parallel_tool_use` for Anthropic).

### Corrections and undo

`VoiceAgent.correction(in:)` reads a command that opens with "No", "Nope", "Nah", "Wrong", "Oops", "Not" or "That's wrong" as a correction. "No, make it red" is one. "No border" and "No thanks" are not. The agent undoes the last command's step first, but only if that step is still the last in the history (`DesignStore.isLastStep`) and, for a screen edit, was made for the same screen. Said alone ("No, that's wrong"), the undo is all that happens. Otherwise the model is told "(The last change has been undone.)" and gets the rest. A change you made by hand since is never undone by voice. The history keeps 50 steps (`DesignStore.undoLevels`).

### Squeeze to Talk

`PencilVoice` ([PencilVoice.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/PencilVoice.swift)) handles the Apple Pencil Pro squeeze. One window handler, `SqueezeRouter` ([SqueezeRouter.swift](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/SqueezeRouter.swift)), decides whether a squeeze scrubs a field or the zoom ruler, or goes to voice.

1. **Hovering warms up.** The first hover over the canvas with Draw off calls `hovered()`, which starts the pencil's call if the model is ready, so the model and speech are warm before you squeeze. The microphone stays off.
2. **The squeeze picks a target.** `squeezeBegan(at:azimuth:)` ignores a squeeze with Draw on, with no hover pose, over chrome (`AppModel.isOverChrome`, which covers the call pill, panels and the top bar), or when Apple Pencil settings turn the squeeze off or give it a shortcut. Otherwise the target is what the pen is over: an element or screen (`.thing`), or empty canvas (`.canvas`, with the canvas point where new screens go). A drawing is skipped for what lies under it. Over one thing in a multi-selection, the target is the whole selection. The target becomes the selection.
3. **The bubble opens.** `PencilVoiceBubble` ([PencilVoiceBubble.swift](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/PencilVoiceBubble.swift)) shows the model's icon and a waveform at the pen tip, placed on the side opposite the barrel from the pose's azimuth, 28 pt from the tip. By default it also shows the newest 8 words heard on a 220 pt line. The Pencil gives a haptic tap when listening has begun and another when the command is sent.
4. **Quick or held.** A squeeze released within 0.35 s (`holdThreshold`) toggles: listening goes on until the next squeeze sends, or until 20 s pass with nothing heard. A longer squeeze is push-to-talk: releasing sends. Any listen stops after 60 s.
5. **The command runs with its own target.** When a queued command starts, `commandStarts(_:)` puts its target back as the selection, so a later squeeze can't redirect it. The bubble shrinks to a spinner, then a tick, then fades. A problem shows as one line, even with words off.

During a phone call a squeeze opens no second microphone. It only retargets: the hovered thing becomes the selection, with a haptic, and the call hears the command.

**Squeeze to Talk** is a toggle in the Magic Pen tab of the **Format** panel and in **Settings** under **Voice**. It is on by default (key `squeezesToTalk`). Off, no squeeze starts listening anywhere, and the squeeze does what Apple Pencil settings say. **Show Words in the Pencil Bubble** sits beside it in **Settings**.

### Typed and held screen edits

When one screen is selected, its popover gets a **Describe a change** field (`ScreenEditField` in [ScreenEditField.swift](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/ScreenEditField.swift)). `ScreenEditor` ([ScreenEditor.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/ScreenEditor.swift)) sends what you type to `PencilVoice.submit(_:about:)` with a `.screenEdit` target, so it joins the pencil's call and queue. Holding the field for 0.35 s listens instead, through `PencilVoice.holdBegan(about:at:)`, and letting go sends. The agent is told that screen in full and the others by name, with a line that nothing else may change, and `createScreen` is not offered. While the command runs, the field shows the current step, then the reply. If no model can be asked, the field is disabled and says why.

### The call pill

`CallPill` sits along the bottom while a phone call is up, in place of the zoom control. It is glass tinted with the canvas background and holds the model's icon, a call timer, the waveform, and a red **End voice mode** button. It grows a caption line when there is something to say: the words heard, "Thinking…" and each step, a done line for 3 s, or a problem for 6 s. A `+n` count shows commands waiting. The pill reports its frame as chrome, so a squeeze over it is not a canvas squeeze.

### The TLA+ model of the call

[`Tools/VoiceCallModel/VoiceCall.tla`](https://github.com/AngKS/Layer/blob/main/Tools/VoiceCallModel/VoiceCall.tla) models `VoiceCall`, `VoiceCommandGate`, the pencil's sends and typed changes, and `AppModel` starting a phone call. Each main-actor job between two `await`s is one action. [`check.sh`](https://github.com/AngKS/Layer/blob/main/Tools/VoiceCallModel/check.sh) runs TLC on [`VoiceCall.cfg`](https://github.com/AngKS/Layer/blob/main/Tools/VoiceCallModel/VoiceCall.cfg) with pinned tools (Java Temurin 25, tla2tools 1.7.4 checked by SHA-256, both through `mise`) and prints each rule as `holds` or `BROKEN`, with the shortest path to any break.

The config checks 11 rules: `TypeOK`, `OneCommandAtATime`, `TheGateIsNeverStuck`, `HangingUpTurnsTheMicrophoneOff`, `ALetGoListenLetsGoOfTheMicrophone`, `NothingStartsAfterTheCallEnds`, `StopDropsTheWaitingCommands`, `StopLeavesLaterCommandsAlone`, `NoCommandWaitsOnNothing`, `CommandsRunInTheOrderGiven`, and `NoCommandIsLostInSilence`. With 2 phone commands, 2 pencil listens and 1 typed change, TLC explores 885,393 distinct states in about 5 s. With 3 listens it explores 17,862,045 states in about 2 minutes, with the same results. All 11 hold, and `KNOWN_FINDINGS` in `check.sh` is empty.

The [verify-voice-call skill](https://github.com/AngKS/Layer/blob/main/.agents/skills/verify-voice-call/SKILL.md) tells an agent when a change touches the modelled code, how to run and read the check, how to replay a broken path as a Swift Testing test with the fakes in `LayerTests/VoiceCallTests.swift`, and which Swift each model action and variable stands for. Its sync commit is [`c891416`](https://github.com/AngKS/Layer/commit/c891416). Claude Code finds it through a link at `.claude/skills/verify-voice-call`, which is not in the repository.

## Why it is built this way

### The model acts through tools, one call at a time

The voice mode design offered three approaches: one answer holding a list of commands, tools the model calls one at a time, and phrase rules with a model for the rest. The owner chose tools, and pointed at Foundation Models' dynamic profiles as the way to build them (design doc, 2026-11-17). Dynamic profiles removed most of the cost. Instructions are rebuilt before every request, so the model always holds a current canvas and never spends a call looking things up. `historyTransform` trims what is sent without touching the stored transcript. One profile can switch model, rules and tools as the design's model changes. Phrase rules were dropped because speech varies too much for rules to hold.

A throwaway Mac experiment before the build showed that several tool calls in one answer run at the same time, in no fixed order, and that two tools writing one session property at once crashed the process (design doc, 2026-11-17). That finding is why hosted requests ask for one call at a time. When LM Studio asked for several tools anyway, `HostedModelExecutor` began passing on only the first (benchmark [`voice-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-agent.md)). The on-device model asks for all of a command's tools in one answer, so "bold it and duplicate it" could copy first. `VoiceToolTurns` now runs them in transcript order (commit [`e372e39`](https://github.com/AngKS/Layer/commit/e372e39)).

### Every model gets text from speech recognition on the iPad

The owner's rule was "if the provider doesn't support voice models then the default fallback would be the two-step, dictate-to-text process" (project notes, 2026-11-17). Anthropic's API takes no audio, and OpenAI takes live audio only through its Realtime API and realtime models. The design planned a live audio route for OpenAI, with dictation as the fallback (design doc, 2026-11-17). That route was never built: it needed a spike with an OpenAI key (project notes, 2026-11-18). So today the two-step path is the only one. `VoiceRoute` is still a protocol, and the live route would be a second conformer.

### Hosted and on-device models get different profiles

The on-device model has an 8,192-token context. The first measurement put the profile at about 2,000 tokens with one screen, four fifths of it tools (benchmark [`voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md)). Extra rules about text colour and centring cost 56 tokens and scored one lower, so they came out. Greedy sampling scored one higher, within the noise, and was kept so the same words on the same canvas do the same thing every time.

The first iPad session, on an iPad mini, found two costs (benchmark [`voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md), "On an iPad"). The first command of a call took 14 to 19 s while the model read its whole prompt, so the agent now warms the session as the call starts. And each change took 3 s more to reach "Done", because the model re-read a changed canvas description after every tool. The on-device model is now told the canvas once per command. A hosted model is still told after each step. In the second session the first command took 0.7 s, and an edit took 1.9 to 3.3 s from the end of speech, down from 5.1 to 5.6 s. The owner asked for these changes ("go ahead and change 1-5") (commit [`0133d21`](https://github.com/AngKS/Layer/commit/0133d21)).

Moving the canvas into the prompt instead of the instructions was tried, and made edits about 0.7 s quicker. It broke accuracy for commands in a row, so it was reverted (benchmark [`voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md), "Prompt order").

### Handles stay between the app and the model

Short handles keep the tools' arguments flat for a small model. On the iPad the model asked "Which element should I change, E24, E25, or E26?", and named new screens "S7" (benchmark [`voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md)). Since then the app rewrites handles in everything you see, and a handle is never accepted as a screen name (commits [`0133d21`](https://github.com/AngKS/Layer/commit/0133d21) and [`d4ae3e7`](https://github.com/AngKS/Layer/commit/d4ae3e7)).

### A spoken command is one undo step, and "No, ..." undoes it first

Each command is one undo step because every change by voice has to be visible and reversible (design doc, 2026-11-17). `DesignStore.endEdit()` used to close the edit group at the first call, so the store gained a held edit that spans a whole command.

The second iPad session showed corrections failing. "Not the check marks" resized the image but left the wrongly resized checkbox, and "No, that's wrong" redid the mistake with another number (benchmark [`voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md)). Corrections now undo the command's own step first. Two later bugs narrowed when that happens. A correction used to compare the history's mark, which a step added and then withdrawn also moves, so it now asks `isLastStep` (commit [`ee8735f`](https://github.com/AngKS/Layer/commit/ee8735f)). And when app work finishes during a drag or turn, the owner chose "drag first": the drag's step goes back on top, and a voice correction after such a drag is refused rather than undoing the drag (commit [`74c0bb6`](https://github.com/AngKS/Layer/commit/74c0bb6), project notes, 2026-12-06).

### Deletes go ahead only when the words ask to remove something

On the Mac the on-device model answered "make the dropdown bigger", with no dropdown on the canvas, by deleting the button. On the iPad "Can you edit the image to be a section?" deleted the image. That made three commands answered with a delete nobody asked for (benchmark [`voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md)). First each delete tool took the person's own word for the thing. Then Claude proposed refusing any delete without a word for removing in the command, and it shipped in commit [`ce3ae92`](https://github.com/AngKS/Layer/commit/ce3ae92). The record doesn't say whether the owner approved it before it was built.

### A pause ends a phone command but never a pencil command

The first iPad session showed a thinking pause cutting sentences into commands, and a leftover "So" sending the canvas to another screen. The pause went from 0.8 s to 1.2 s, and lone words that are no command are let go (commit [`0133d21`](https://github.com/AngKS/Layer/commit/0133d21)). On the second session "I want a screen to" still made a screen, so the pause went to 1.8 s (commit [`dcfbba6`](https://github.com/AngKS/Layer/commit/dcfbba6)). A sentence that stops on "to" or "the" now waits up to 4 s for the rest (commit [`ce3ae92`](https://github.com/AngKS/Layer/commit/ce3ae92)).

For the pencil, Claude's call in the design was that only the second squeeze or the release sends (design doc, 2026-11-18). A pause for thought mid-sentence would otherwise send half a command, and you already have a clear end: letting go.

### A quick squeeze toggles and a held squeeze is push-to-talk

The owner chose both styles, the bubble's look, and that a squeeze over a thing edits it while one over empty canvas makes a screen (design doc, 2026-11-18). The microphone starts on the squeeze's start, since its kind is only known at release. On the iPad, quick squeezes lasted 0.18 to 0.23 s and holds 1.75 and 2.3 s, so the 0.35 s threshold separates them. With Draw off, the microphone came on about 80 ms after a squeeze (project notes, 2026-11-18).

The owner chose approach A: teach `VoiceCall` a second way to listen, rather than a separate pencil session beside it. The pencil then reuses the call's queue, warm agent, captions and "stop". Keeping the microphone open while hovering was rejected, because the microphone indicator would light up on hover (design doc, 2026-11-18).

Three device findings shaped the code (project notes, 2026-11-18). With Draw on, the canvas's squeeze handler took the squeeze from PencilKit, and the owner said "when draw is on, squeeze should show the palette". The handler is now absent in Draw, not present and ignoring. A handler on `Color.clear` never received squeezes, so it sits on `Color.black.opacity(0.001)`. The simulator's scripted squeeze could catch neither. And the on-device model ignored `[selected]` in the canvas text, so the prompt now names what the pen points at in words (`selectionInWords`), and the compact picture shows the pointed-at screen in full.

### The pencil call keeps each command's own target

Claude's call in the design was that a queued command keeps the target captured at its squeeze and gets it back as the selection when it starts (design doc, 2026-11-18). Without it, a squeeze made while an earlier command waits would redirect that command. To carry it, the call's queue changed from words to words with a target.

### One gate runs one command at a time per design

A phone call and the pencil's call can both be up for one design. Two commands running at once would close each other's undo steps and take each other's selection. Commit [`c2f567a`](https://github.com/AngKS/Layer/commit/c2f567a) added the per-design `VoiceCommandGate` that both calls wait on, made the microphone one per app, and made a squeeze during another window's call only retarget.

### The app, not the prompt, stops runaway hosted replies

On LM Studio's `google/gemma-4-26b-a4b`, "space the row out more" raised the spacing again and again: one raise in only 15 of 23 runs, after eight wordings of the rules had failed to stop it (benchmark [`voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md), "Repeat guard"). The owner chose all four proposed next steps on 2026-11-27 (project notes, 2026-11-27). The repeat guard brought it to one raise in 23 of 23. A first version kept a wrong first guess (a "bigger" title set smaller), so a number may now go back the other way once. The guard is off for the on-device model, which asks for every call in one answer and is told the canvas once. Its profile stayed byte for byte the same.

The stop after five calls that change nothing covers every model. One hosted reply streamed for 585 s and 27,603 tokens, going round in its own answer, and the 60 s timeout only stops a stream that goes quiet. The cap of 8,192 tokens is 1.57 times the longest ordinary reply in 1,456 logged replies. 4,096 would have cut off a profile page that took 5,224 (benchmark [`voice-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-agent.md)). Anthropic keeps 1,024, what voice always sent there.

### Typed and held screen edits reuse the pencil's call

The owner asked for "a textfield enabling typed generative edits for the screen and all the elements in it" in a screen's edit menu, where "press and holding the textfield will trigger voice mode instead" (design doc, 2026-11-18, zoom ruler and screen edits). The details were Claude's calls: the 0.35 s hold reuses push-to-talk's threshold, the field uses the pencil's listening code, and the model is told only that screen in full. It also made voice reachable in wide windows for the first time, since the phone button shows only in narrow ones.

### Squeeze to Talk is one setting for every squeeze

The owner asked for a Magic Pen setting to turn the squeeze off, and picked "All squeeze-to-talk": off means no squeeze ever starts listening, over an element, a screen or empty canvas (project notes, 2026-11-22). Over a number field or the zoom control the squeeze still scrubs. SwiftUI fires every visible `.onPencilSqueeze` in no fixed order, so separate handlers could both act. One window handler, `SqueezeRouter`, now decides who gets each squeeze (ruling Z1, decisions 2026-11-23).

### Audio callbacks stay off the main actor

On the first device run, tapping the phone button crashed the app as the first sound arrived (commit [`79b98a2`](https://github.com/AngKS/Layer/commit/79b98a2)). The tap block was written inside a `@MainActor` class, so Swift 6 took it for the main actor's, and trapped when `AVAudioEngine` called it on its own thread. The simulator never ran that path, because it has no speech recognition to start the microphone for. The block is now made in a `nonisolated` static function and marked `@Sendable` (`AudioEngineHardware.tapBlock`), and a test calls it from another thread. The lesson recorded in the project notes: treat any system callback the simulator can't run as unverified until it has run on a device.

### A TLA+ model checks the call's ordering, and found a real bug

`VoiceCall` is async main-actor code. Its bugs live in the orders its jobs can run in, and unit tests check only the orders someone wrote down (skill `verify-voice-call`). TLC checks every order within the bounds. The record doesn't say who asked for the model. It was committed with the skill in [`621ea23`](https://github.com/AngKS/Layer/commit/621ea23) on 2026-12-06.

The model broke `CommandsRunInTheOrderGiven`. A pencil listen was numbered when sent but queued only when its words settled, so a later listen that settled first ran first. A typed change was numbered only after the listens it waited on had settled, so a squeeze sent meanwhile went ahead of it. "Undo that" could run before the change it meant to undo. "Stop" also dropped commands sent after it. Failing tests came first (commits [`dc0ff89`](https://github.com/AngKS/Layer/commit/dc0ff89) and [`449a6d7`](https://github.com/AngKS/Layer/commit/449a6d7)), then the fix in [`c891416`](https://github.com/AngKS/Layer/commit/c891416): the queue keeps number order, no command starts while an earlier listen is settling, "stop" drops only commands given before it, and `PencilVoice.submit` no longer waits for settling. The project notes say the stop fix landed in the same commit. Whether the model or the replay tests first showed the stop bug is not recorded.

## Known limits and open questions

As of 2026-12-06:

- OpenAI live audio is not built. Every model gets dictated text.
- Anthropic and OpenAI tool calling is tested against stubbed replies only. The only live hosted runs used LM Studio.
- Nothing after build 0.2.0 (5) of 2026-11-23 has run on the iPad by the record, including the semantic tree, the repeat guard, the reply cap, the component catalogue's tools and the ordering fix.
- The on-device model acts on something else when the thing named isn't there (4 of 4 such commands on 2026-11-17). Only deletes are guarded.
- With several screens, the on-device model can't name elements on a screen that isn't in focus. Saying "show me the settings screen" first works around it.
- On-device misses still open from the pencil work: "make it look nice" over a button restyles the button, "centre these two" gives a vertical centre (5 of 5 on 2026-11-25), and "a Chinese calligraphy webpage" sets no device, though the app reads "webpage" from the words.
- The on-device profile is 3,395 tokens against a bar of 3,400, so 5 tokens of room are left.
- A stop throws away the session, so the next command starts a fresh conversation and loses "it" from before. Keeping it was proposed and not done.
- After a guard note the hosted model often asks again, 1 to 14 more times, before it ends. Ending the command at the first note was proposed and not done.
- A route change ends the call, so plugging in a headset mid-call ends it with "The microphone stopped. Start voice mode again."
- The phone button exists only in narrow windows. Wide windows reach voice through the pencil and the screen field.
- The TLA+ model leaves out held fragments, the noise filter, captions, `PhoneLine`, more than one window, and liveness.

## Sources

The design docs, plans and benchmarks below were deleted from the repository on 2026-12-06. The links open each one at the last commit that had it. "Project notes" are the notes Claude kept between sessions, which are not in the repository.

- [Voice mode design doc, 2026-11-17](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-17-voice-mode-design.md)
- [Voice mode plan, 2026-11-17](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-17-voice-mode.md)
- [Pencil bar flick plan, 2026-11-17](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-17-voice-mode-pencil-bar-flick.md)
- [Pencil push-to-talk design doc, 2026-11-18](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-18-pencil-ptt-design.md)
- [Pencil push-to-talk plan, 2026-11-18](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-18-pencil-ptt.md)
- [Zoom ruler and screen edits design doc, 2026-11-18](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-18-zoom-ruler-screen-edits-design.md)
- [Benchmark `voice-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-agent.md)
- [Benchmark `voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md)
