Every recorded design and engineering decision, by the date it was made. Each row links the page that explains it. "Decided by" says whether the owner chose it, or Claude chose it and the owner accepted or did not object. Sources link the commit, benchmark or design doc. "Project notes" are the notes Claude kept between sessions. See [Sources](Sources).

The log has 268 decisions over 12 working days.

## 2026-11-16

| Area | Decision | Decided by | Source |
| --- | --- | --- | --- |
| [Canvas and editing](Canvas-and-editing-tools) | Apple Pencil draws and a finger selects, edits and pans once a Pencil has been seen, with a manual override. | The owner | project notes, commit [`b24a9f1`](https://github.com/AngKS/Layer/commit/b24a9f1) |
| [Canvas and editing](Canvas-and-editing-tools) | The selection gets a Freeform-style popover with object actions, lock and delete included. | The owner | project notes |
| [Canvas and editing](Canvas-and-editing-tools) | The corner controls keep plain margins and the palette may cover them. | The owner | project notes, commit [`b24a9f1`](https://github.com/AngKS/Layer/commit/b24a9f1) |
| [Canvas and editing](Canvas-and-editing-tools) | Every chrome change is checked at about 375 pt, 675 pt and full screen. | The owner (Claude's reading of the request) | project notes |
| [Canvas and editing](Canvas-and-editing-tools) | Drags show distance labels and a dashed guide, following the reference video over the written spec. | The owner | project notes |
| [Documents and iCloud](Documents-and-iCloud) | Designs use `ReferenceFileDocument` because the `Document` protocol needed iPadOS 27. | Claude | project notes |
| [Documents and iCloud](Documents-and-iCloud) | A design is a package with `design.json`, ink, images, and a thumbnail, and version 1 single files still open. | Claude | commit [`2eaf70d`](https://github.com/AngKS/Layer/commit/2eaf70d), project notes |
| [Documents and iCloud](Documents-and-iCloud) | The file is named after the board, with a remembered `fileName` and a coordinated rename. | Claude | commit [`2eaf70d`](https://github.com/AngKS/Layer/commit/2eaf70d), project notes |
| [Documents and iCloud](Documents-and-iCloud) | A Quick Look extension draws the stored thumbnail because iOS ignores it otherwise. | Claude | project notes |
| [Documents and iCloud](Documents-and-iCloud) | The container is `iCloud.kahshin.Layer`, and conflicts keep every version as a named copy. | The owner confirmed the identifiers, Claude built the conflict handling | project notes, commit [`2eaf70d`](https://github.com/AngKS/Layer/commit/2eaf70d) |
| [Edits and undo](Edits-and-undo) | Magic Pen sketches draw on their own canvas with no undo manager. | Claude | project notes |
| [Edits and undo](Edits-and-undo) | The history is capped at 50 steps. | Claude | commit [`f9feb40`](https://github.com/AngKS/Layer/commit/f9feb40) |
| [How Layer is built](How-Layer-is-built) | The Xcode project is generated from project.yml with XcodeGen, and the generated project is committed. | Not recorded | commit [`2eaf70d`](https://github.com/AngKS/Layer/commit/2eaf70d) |
| [How Layer is built](How-Layer-is-built) | Build with the Swift 6 language mode and its strict concurrency checks. | Not recorded | project.yml |
| [Magic Pen](Magic-Pen) | Magic Pen ink lives on its own PKCanvasView with no undo manager, so converted sketches leave no stale undo entries. | Not recorded | project notes |
| [Magic Pen](Magic-Pen) | Rules settle clear sketches and a provider is asked only for close calls. | Claude, from measurements, toward the owner's Apple Intelligence first goal | project notes |
| [Magic Pen](Magic-Pen) | A sketch converts 900 ms after the pen lifts, and each reading shows its terracotta re-trace for at least 750 ms. | Claude, recreating the reference video the owner asked to match | commit [`2eaf70d`](https://github.com/AngKS/Layer/commit/2eaf70d), project notes |
| [Model providers](Model-providers) | Layer supports Apple Intelligence first, with third-party model APIs by key as an option. | The owner | project notes, Apple Intelligence findings |
| [Model providers](Model-providers) | Apple Intelligence is measured natively on macOS, because every call fails in the simulator with error 1026. | Claude | project notes, Apple Intelligence findings |
| [Semantic tree](Semantic-tree-and-layout-engine) | A design starts as screens holding element lists plus a separate list of floating elements. | Claude | commit [`2eaf70d`](https://github.com/AngKS/Layer/commit/2eaf70d) |
| [Siri and Shortcuts](Siri-and-Shortcuts) | Intents open designs by calling the document browser delegate's didPickDocumentsAt, since openDocument is unavailable on iPadOS. | Claude | commit [`2d214ec`](https://github.com/AngKS/Layer/commit/2d214ec) |
| [Siri and Shortcuts](Siri-and-Shortcuts) | Siri edits run in the foreground only, read-only actions in the background. | The owner | project notes |
| [Siri and Shortcuts](Siri-and-Shortcuts) | Siri AI preview work is staged uncompiled in SiriAIPreview because Xcode 27.2 lacks the APIs. | Claude | commit [`2d214ec`](https://github.com/AngKS/Layer/commit/2d214ec) |
| [Siri and Shortcuts](Siri-and-Shortcuts) | Make Image opens the Image Playground sheet instead of using the deprecated ImageCreator. | Claude | commit [`a603413`](https://github.com/AngKS/Layer/commit/a603413) |
| [Siri and Shortcuts](Siri-and-Shortcuts) | An AppModel registers with OpenDesigns only once its file URL is known. | Claude | commit [`a603413`](https://github.com/AngKS/Layer/commit/a603413) |
| [SwiftUI code export](SwiftUI-code-export) | The export offers an exact-positions layout, a #Preview, and a navigation title option. | Claude | commit [`458c0ad`](https://github.com/AngKS/Layer/commit/458c0ad) |
| [SwiftUI code export](SwiftUI-code-export) | The code lives in a side panel tab beside Layers, as in the reference video. | The owner | project notes |
| [Testing and benchmarks](Testing-and-benchmarks) | Apple Intelligence is measured with native macOS benchmark tools, never concluded from simulator failures. | Claude | project notes |

## 2026-11-17

| Area | Decision | Decided by | Source |
| --- | --- | --- | --- |
| [Canvas and editing](Canvas-and-editing-tools) | In a narrow window the Draw menu item alone shows and hides the pencil bar, and a flick puts it away. | The owner asked, Claude designed | commits [`8aca070`](https://github.com/AngKS/Layer/commit/8aca070), [`cfbe3f5`](https://github.com/AngKS/Layer/commit/cfbe3f5) |
| [Canvas and editing](Canvas-and-editing-tools) | Several things are selected with the palette's lasso, a box from a resting finger, or a tap while a finger rests. | The owner asked for the lasso, Claude added the rest | project notes, commit [`81796b8`](https://github.com/AngKS/Layer/commit/81796b8) |
| [Canvas and editing](Canvas-and-editing-tools) | The lasso replaces PencilKit's own and picks a thing when half of it is inside, a screen at 90%. | Claude | project notes |
| [Documents and iCloud](Documents-and-iCloud) | The minimum is iOS and iPadOS 27. | The owner | project notes |
| [Documents and iCloud](Documents-and-iCloud) | Ink is not re-encoded when only the design changed. | Claude | commit [`eacea1f`](https://github.com/AngKS/Layer/commit/eacea1f) |
| [Documents and iCloud](Documents-and-iCloud) | Each drawing's ink is saved as its own `ink/<id>` file, file version 3. | Claude | commit [`427aa38`](https://github.com/AngKS/Layer/commit/427aa38) |
| [Edits and undo](Edits-and-undo) | Ink undo belongs to the design, and `InkUndoManager` forwards undo and keeps nothing PencilKit registers. | Claude | commit [`0c5acac`](https://github.com/AngKS/Layer/commit/0c5acac) |
| [How Layer is built](How-Layer-is-built) | Target iOS and iPadOS 27 from now on. | The owner | commit [`6c1cbfc`](https://github.com/AngKS/Layer/commit/6c1cbfc) |
| [How Layer is built](How-Layer-is-built) | TestFlight "What to Test" notes are written from the last 8 commit subjects. | Claude | commit [`ad4dffc`](https://github.com/AngKS/Layer/commit/ad4dffc) |
| [How Layer is built](How-Layer-is-built) | Researchers do their own research and never hand it to further agents. | Claude | project notes |
| [Magic Pen](Magic-Pen) | Every reading is scored 0 to 1 in one ComponentRule table, and a close call is a winner under 0.65 or a margin under 0.15. | Claude, within the owner's keep-if-better instruction | commit [`243c6e2`](https://github.com/AngKS/Layer/commit/243c6e2), benchmark [`stage0-1.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage0-1.md) |
| [Magic Pen](Magic-Pen) | Every on-screen reading is logged on the device, excluded from backup, with a delete within 20 seconds counted as a correction. | Claude | commit [`243c6e2`](https://github.com/AngKS/Layer/commit/243c6e2) |
| [Magic Pen](Magic-Pen) | The radio cutoff moves to 0.085 of the width, and small outlines are described to the model with their size. | Claude | commit [`e219122`](https://github.com/AngKS/Layer/commit/e219122), benchmark [`stage1-radio-fix.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage1-radio-fix.md) |
| [Magic Pen](Magic-Pen) | The $P glyph matcher and PKStrokeRecognizer handwriting are kept. | Owner asked for them, kept by Claude on the numbers | commit [`8ee2398`](https://github.com/AngKS/Layer/commit/8ee2398), benchmark [`stage2-glyph-handwriting.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage2-glyph-handwriting.md) |
| [Magic Pen](Magic-Pen) | The model answers through a per-call schema limited to the rules' candidates, with a runner-up, and sees the rules' ranked scores. | Claude | commit [`3c0da3a`](https://github.com/AngKS/Layer/commit/3c0da3a), benchmark [`stage4-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage4-agent.md) |
| [Magic Pen](Magic-Pen) | The model's free-text reason field and the neighbour context tool are cut because they measured slower or worse. | Claude | benchmark [`stage4-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage4-agent.md) |
| [Magic Pen](Magic-Pen) | A close call offers its runner-up in a "Did you mean" pill for 8 seconds. | Claude, from the expansion notes | commit [`96ad33f`](https://github.com/AngKS/Layer/commit/96ad33f) |
| [Model providers](Model-providers) | Anthropic and OpenAI plug into Foundation Models as a `LanguageModel`, offered on iPadOS 27.2 and later. | Claude | commit [`301f51c`](https://github.com/AngKS/Layer/commit/301f51c) |
| [Model providers](Model-providers) | API keys live only in the Keychain, this device only, never in defaults, plists or design files. | Claude | commit [`301f51c`](https://github.com/AngKS/Layer/commit/301f51c) |
| [Model providers](Model-providers) | Each design saves its own model choice in its file. | Claude | commit [`301f51c`](https://github.com/AngKS/Layer/commit/301f51c) |
| [Model providers](Model-providers) | OpenAI is never sent a temperature, because its reasoning models refuse any but their own. | Claude | commit [`301f51c`](https://github.com/AngKS/Layer/commit/301f51c) |
| [Model providers](Model-providers) | LM Studio joins as a provider, with plain HTTP allowed on the local network only. | Claude | commit [`695030a`](https://github.com/AngKS/Layer/commit/695030a) |
| [Model providers](Model-providers) | A model's thinking is forwarded as reasoning, apart from its answer. | Claude | commit [`695030a`](https://github.com/AngKS/Layer/commit/695030a) |
| [Model providers](Model-providers) | A hosted answer passes on only its first tool call. | Claude | benchmark [`voice-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-agent.md) |
| [Model providers](Model-providers) | On-device voice samples greedily. | Claude | benchmark [`voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md) |
| [Screen generation](Screen-generation) | Generated screens stream onto the canvas line by line, and the whole screen is one undo step. | Claude | commit [`695030a`](https://github.com/AngKS/Layer/commit/695030a) |
| [Semantic tree](Semantic-tree-and-layout-engine) | Screens and floating elements become views of one flat list, each element naming its parent, saved as file version 3. | The owner | commit [`d96aff0`](https://github.com/AngKS/Layer/commit/d96aff0), project notes |
| [Semantic tree](Semantic-tree-and-layout-engine) | Drawings become elements of kind `.drawing`, ink saved per drawing. | Claude | commit [`427aa38`](https://github.com/AngKS/Layer/commit/427aa38) |
| [Semantic tree](Semantic-tree-and-layout-engine) | Order is array position, not a fractional key. | Claude | project notes |
| [Siri and Shortcuts](Siri-and-Shortcuts) | Intent text never names Siri, iPhone, iPad, or Apple, and devices show as Phone, Large phone, Small phone, Tablet. | Claude, after App Store rejection ITMS-90626 | commit [`ad4dffc`](https://github.com/AngKS/Layer/commit/ad4dffc) |
| [Siri and Shortcuts](Siri-and-Shortcuts) | Raise the deployment target to iOS 27.0. | The owner | commit [`6c1cbfc`](https://github.com/AngKS/Layer/commit/6c1cbfc) |
| [Siri and Shortcuts](Siri-and-Shortcuts) | Weak-link AppIntents in every file so the iOS 27.0 simulator runtime launches. | Claude | commit [`6c1cbfc`](https://github.com/AngKS/Layer/commit/6c1cbfc) |
| [Siri and Shortcuts](Siri-and-Shortcuts) | Spotlight indexing keeps one pending task per design and moves its 3 s deadline. | Claude | commit [`34780ec`](https://github.com/AngKS/Layer/commit/34780ec) |
| [Testing and benchmarks](Testing-and-benchmarks) | XCUITest pinch is not trusted, zoom is tested through the zoom control and pinch by hand. | Claude | project notes |
| [Testing and benchmarks](Testing-and-benchmarks) | A CI test plan runs unit tests only and sets LAYER_CI to skip SiriIntentsLiveTests. | Claude | commit [`ad4dffc`](https://github.com/AngKS/Layer/commit/ad4dffc) |
| [Testing and benchmarks](Testing-and-benchmarks) | Moved ink is checked by reading screenshot pixels, not by a tap. | Claude | project notes |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Spoken commands are carried out by a model calling tools one at a time, built on Foundation Models dynamic profiles. | The owner | design doc 2026-11-17 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Providers without audio input get the two-step path: speech to text on the iPad, then text to the model. | The owner | project notes, design doc 2026-11-17 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | There is no phone button while Draw is on. | The owner | project notes |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Each spoken command is one undo step, held open across all its tool calls. | Claude, in the approved design | design doc 2026-11-17 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | "Stop" and "cancel" are matched on the iPad and never sent to a model, and "hang up" ends the call. | Claude, in the approved design | design doc 2026-11-17 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Screens and elements are named to the model by short handles fixed for the call. | Claude, in the approved design | design doc 2026-11-17 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Hosted requests ask for no parallel tool calls, and the executor passes on only the first tool of an answer. | Claude | benchmark [`voice-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-agent.md) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | The on-device profile uses greedy sampling. | Claude | benchmark [`voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Extra on-device rules about text colour and centring are removed because they scored lower. | Claude | benchmark [`voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md) |

## 2026-11-18

| Area | Decision | Decided by | Source |
| --- | --- | --- | --- |
| [Canvas and editing](Canvas-and-editing-tools) | A design opened in a narrow window starts with Draw off. | The owner | commit [`cf29585`](https://github.com/AngKS/Layer/commit/cf29585) |
| [Canvas and editing](Canvas-and-editing-tools) | Things turn three ways: a knob, a two-finger twist and a Rotation field. | The owner | rotation design doc |
| [Canvas and editing](Canvas-and-editing-tools) | Two fingers on a selection turn it if they turn first, and zoom the canvas if they pinch first. | The owner | rotation design doc |
| [Canvas and editing](Canvas-and-editing-tools) | A turn is stored as an angle beside the upright frame, not a transform or a folded frame. | Claude, the owner approved | rotation design doc |
| [Canvas and editing](Canvas-and-editing-tools) | Several things turn about a pivot fixed when the selection forms, from their starting poses, so nothing drifts. | Claude | rotation design doc |
| [Canvas and editing](Canvas-and-editing-tools) | The knob and twist snap to 45° within 4° with a haptic. | Claude | rotation design doc |
| [Canvas and editing](Canvas-and-editing-tools) | A tap adds or removes a thing, and only empty canvas clears the selection. | The owner | groups design doc |
| [Canvas and editing](Canvas-and-editing-tools) | A tap within 8 pt of a selected outline is ignored as a near miss. | Claude, the owner accepted | groups design doc |
| [Canvas and editing](Canvas-and-editing-tools) | A double-tap or a Layers row goes inside a group, since a second tap deselects. | Claude, the owner accepted | groups design doc |
| [Canvas and editing](Canvas-and-editing-tools) | Unlocked drawings stay above every element and out of layer order. | The owner | project notes, groups design doc |
| [Canvas and editing](Canvas-and-editing-tools) | The Layers panel reorders with SwiftUI's reorderable API, tried in a spike first. | The owner | groups design doc |
| [Canvas and editing](Canvas-and-editing-tools) | The zoom's minus and plus buttons go, and the percentage scrubs through zoom stops. | The owner asked, Claude chose the stops | zoom ruler design doc |
| [Canvas and editing](Canvas-and-editing-tools) | A selected screen's popover takes a typed change, and a hold on the field speaks it. | The owner | zoom ruler design doc |
| [Edits and undo](Edits-and-undo) | An edit that ends where it began leaves no step. | Claude | commit `a6ea18c` |
| [How Layer is built](How-Layer-is-built) | Merge to main before running tests or installing on the iPad. | The owner | project notes |
| [How Layer is built](How-Layer-is-built) | Build Release before any device install. | Claude | project notes |
| [Magic Pen](Magic-Pen) | Scratching out no longer deletes, and Convert Sketch Now and Discard Sketch leave the Magic Pen tab. | The owner | commit [`83620ab`](https://github.com/AngKS/Layer/commit/83620ab) |
| [Magic Pen](Magic-Pen) | All sketch hints stay in the model's instructions rather than only the candidates' hints. | Claude, on measurement | benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md) |
| [Model providers](Model-providers) | An OpenAI model that refuses tools while reasoning is asked again with reasoning off, and remembered. | Claude | commit [`2937001`](https://github.com/AngKS/Layer/commit/2937001) |
| [Screen generation](Screen-generation) | The on-device model is not told the board's other screens, because it copied them. Hosted models still are. | Claude | commit [`0143531`](https://github.com/AngKS/Layer/commit/0143531) |
| [Screen generation](Screen-generation) | Examples are picked by keyword, one for the compact prompt and two for the full one, and the rules come after the example. | Claude | benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md) |
| [Screen generation](Screen-generation) | `withOnePrimaryAction` leaves every generated screen with one filled button. | Claude | benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md) |
| [Screen generation](Screen-generation) | Typed generation moves from the wand to the Library search. | The owner | project notes, pencil push-to-talk |
| [Siri and Shortcuts](Siri-and-Shortcuts) | Groups stay invisible to Siri, which keeps working with their members. | Claude, approved by the owner | groups design doc, 2026-11-18 |
| [SwiftUI code export](SwiftUI-code-export) | A turned element is finished, then turned with .rotationEffect, then placed. | Claude | commits [`96ece09`](https://github.com/AngKS/Layer/commit/96ece09) and 782cd65 |
| [Testing and benchmarks](Testing-and-benchmarks) | Hosted model live checks run only with TEST_RUNNER_LAYER_LMSTUDIO set, against LM Studio. | Claude | project notes |
| [Testing and benchmarks](Testing-and-benchmarks) | Callbacks from system frameworks the simulator can't exercise count as unverified until run on a device. | Claude | project notes |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | The model is warmed as a call starts and again after a stop or failure. | The owner | commit [`0133d21`](https://github.com/AngKS/Layer/commit/0133d21) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | A lone word that is no command is let go, except ten one-word commands. | The owner | commit [`0133d21`](https://github.com/AngKS/Layer/commit/0133d21) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Handles never reach the person, and new screens get a short name from the model. | The owner | commit [`0133d21`](https://github.com/AngKS/Layer/commit/0133d21) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | The on-device model is told the canvas once per command, a hosted model after every step. | The owner | commit [`0133d21`](https://github.com/AngKS/Layer/commit/0133d21) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Pan and stack tools are added. | The owner | commit [`0133d21`](https://github.com/AngKS/Layer/commit/0133d21) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Moving the canvas into the prompt is reverted because it broke commands in a row. | Claude | benchmark [`voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | A phone command ends after 1.8 s of quiet, or 2.5 s of unchanged words. | Claude | commit [`dcfbba6`](https://github.com/AngKS/Layer/commit/dcfbba6) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | A sentence ending on a word that needs more waits up to 4 s for the rest. | Claude | commit [`ce3ae92`](https://github.com/AngKS/Layer/commit/ce3ae92) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | A command opening "No", "Not" or "That's wrong" undoes the last command's change first. | Claude | commit [`ce3ae92`](https://github.com/AngKS/Layer/commit/ce3ae92) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | A delete goes ahead only if the spoken words ask to remove something. | Claude | commit [`ce3ae92`](https://github.com/AngKS/Layer/commit/ce3ae92) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Drawings are left out of the canvas picture, so voice can't change ink. | Claude | project notes |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | The microphone tap block is made nonisolated and Sendable after a device crash. | Claude | commit [`79b98a2`](https://github.com/AngKS/Layer/commit/79b98a2) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | One command at a time per design, through a gate both calls share. | Claude | commit [`c2f567a`](https://github.com/AngKS/Layer/commit/c2f567a) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | The agent starts a fresh, warmed session every 40 commands. | Claude | commit [`c2f567a`](https://github.com/AngKS/Layer/commit/c2f567a) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | A quick squeeze toggles listening and a held squeeze is push-to-talk. | The owner | design doc 2026-11-18 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | A squeeze over an element or screen edits it, over empty canvas it makes a screen. | The owner | design doc 2026-11-18 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | The pencil reuses VoiceCall with a second listening style, not a separate session. | The owner | design doc 2026-11-18 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | The microphone is never on while only hovering. | Claude, in the approved design | design doc 2026-11-18 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | With Draw on, the squeeze shows PencilKit's palette and voice has no squeeze handler. | The owner | design doc 2026-11-18 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | The bubble sits opposite the barrel and shows the model icon and waveform. | The owner | design doc 2026-11-18 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | The bubble shows the heard words by default, the newest 8 on a 220 pt line. | The owner | project notes |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | The quick and held squeezes are split at 0.35 s, measured on the iPad. | Claude | design doc 2026-11-18 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | A pause never ends a pencil command, only the second squeeze or the release. | Claude | design doc 2026-11-18 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Each queued pencil command keeps its own target and restores it as the selection when it runs. | Claude | design doc 2026-11-18 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | A toggled listen ends after 20 s with nothing heard. | Claude | design doc 2026-11-18 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | During a phone call a squeeze only retargets. | Claude | design doc 2026-11-18 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Squeezes over chrome don't start voice. | Claude | design doc 2026-11-18 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | The prompt names what the pen points at in words, after the on-device model ignored [selected]. | Claude | project notes |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | The squeeze handler sits on a nearly clear black view because Color.clear gets no squeezes. | Claude | project notes |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | A screen edit tells the model that screen in full and lets it change nothing else. | Claude | design doc 2026-11-18 zoom ruler and screen edits |

## 2026-11-22

| Area | Decision | Decided by | Source |
| --- | --- | --- | --- |
| [Canvas and editing](Canvas-and-editing-tools) | One router decides who gets each Pencil squeeze in the window. | Claude | rulings Z1 |
| [Canvas and editing](Canvas-and-editing-tools) | Squeeze to Talk is on by default, and off it stops all squeeze listening while fields and the zoom still scrub. | The owner | project notes |
| [Canvas and editing](Canvas-and-editing-tools) | The zoom percentage is a button with a popover, the fallback from a menu. | Claude | rulings Z3 |
| [Canvas and editing](Canvas-and-editing-tools) | A typed screen change never moves the selection. | Claude | rulings I1 |
| [Canvas and editing](Canvas-and-editing-tools) | Two fingers that move together pan the canvas instead of twisting. | Claude | commits [`2c6d2e8`](https://github.com/AngKS/Layer/commit/2c6d2e8), [`8fa1d64`](https://github.com/AngKS/Layer/commit/8fa1d64) |
| [Documents and iCloud](Documents-and-iCloud) | Saving keeps unread pictures, ink, package parts, and unknown keys. | Claude | commits [`f15cef0`](https://github.com/AngKS/Layer/commit/f15cef0), [`b43187f`](https://github.com/AngKS/Layer/commit/b43187f) |
| [Documents and iCloud](Documents-and-iCloud) | A board name from Files or a suggestion is never put back by undo. | Claude | commit [`f4ebeed`](https://github.com/AngKS/Layer/commit/f4ebeed) |
| [Edits and undo](Edits-and-undo) | Each concurrent edit has its own identity and undo step, and one ending never ends another. | Claude, in the audit the owner asked for | commit [`f790641`](https://github.com/AngKS/Layer/commit/f790641) |
| [Edits and undo](Edits-and-undo) | Undo steps are named for what they do. | Claude | commit [`e3042d1`](https://github.com/AngKS/Layer/commit/e3042d1) |
| [Edits and undo](Edits-and-undo) | A spoken "undo" acts like the button, and a correction takes back only the command's own step. | Claude | commit [`6b16874`](https://github.com/AngKS/Layer/commit/6b16874) |
| [Edits and undo](Edits-and-undo) | Finished app work goes on top of the history if nothing finished since touched it. | Claude | commit [`f790641`](https://github.com/AngKS/Layer/commit/f790641) |
| [How Layer is built](How-Layer-is-built) | Run a whole-app audit overnight and have main ready for the iPad by morning. | The owner | project notes |
| [How Layer is built](How-Layer-is-built) | Delete each branch's simulator, DerivedData, worktree, and scratch output once its work is done. | The owner | project notes note cleanup-after-use |
| [Magic Pen](Magic-Pen) | A conversion, handwritten words included, is one undo step. | Claude, from review | commit [`e0d8832`](https://github.com/AngKS/Layer/commit/e0d8832) |
| [Screen generation](Screen-generation) | Unknown SF Symbol names fall back to a real symbol through `SystemSymbol`. | The owner | commit [`786c3b0`](https://github.com/AngKS/Layer/commit/786c3b0) |
| [Semantic tree](Semantic-tree-and-layout-engine) | Groups are a group item in the flat list, kept sound after every change. | The owner | commit [`7180d97`](https://github.com/AngKS/Layer/commit/7180d97) |
| [Siri and Shortcuts](Siri-and-Shortcuts) | One design opens at a time, within 8 s, and the outgoing design is readied first. | Claude, accepted with the audit | commits [`0b6f544`](https://github.com/AngKS/Layer/commit/0b6f544), 36744d6, 0345c05 |
| [Siri and Shortcuts](Siri-and-Shortcuts) | Siri's undo takes back only what its action changed, and says so when nothing is left. | Claude, accepted with the audit | commits [`3a7502d`](https://github.com/AngKS/Layer/commit/3a7502d), ff86441 |
| [Siri and Shortcuts](Siri-and-Shortcuts) | A design keeps answering to its id from before a rename. | Claude, accepted with the audit | commit [`22a9042`](https://github.com/AngKS/Layer/commit/22a9042) |
| [Siri and Shortcuts](Siri-and-Shortcuts) | Listing designs never downloads iCloud-only files. | Claude, accepted with the audit | commit [`6fe254e`](https://github.com/AngKS/Layer/commit/6fe254e) |
| [SwiftUI code export](SwiftUI-code-export) | The Code tab makes code at once for a new screen and otherwise 300 ms after the design settles. | Claude | commit [`ed39ccc`](https://github.com/AngKS/Layer/commit/ed39ccc) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Several tools in one on-device answer run in transcript order. | Claude | commit [`e372e39`](https://github.com/AngKS/Layer/commit/e372e39) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | A Squeeze to Talk setting in Magic Pen, on by default, turns off every squeeze-to-talk. | The owner | project notes |

## 2026-11-23

| Area | Decision | Decided by | Source |
| --- | --- | --- | --- |
| [Canvas and editing](Canvas-and-editing-tools) | Drawings and locked things are never arranged. | Claude | rulings E and M4 |
| [Canvas and editing](Canvas-and-editing-tools) | Hover outlines what a tap would pick. | Claude | rulings C |
| [Canvas and editing](Canvas-and-editing-tools) | Format number fields apply when typing ends, not on each keystroke. | Claude | rulings, commit [`fab8247`](https://github.com/AngKS/Layer/commit/fab8247) |
| [Canvas and editing](Canvas-and-editing-tools) | The selection's turn session is kept per selection and design version. | Claude | performance review, commit [`592da8d`](https://github.com/AngKS/Layer/commit/592da8d) |
| [Canvas and editing](Canvas-and-editing-tools) | Groups become container nodes in a nested tree instead of items in a flat list. | The owner, against Claude's recommendation | project notes |
| [Edits and undo](Edits-and-undo) | Undo on the tree reverts per field, keyed by parent, with node poses merged in host space. | Claude | plan 2 call 9, commit [`dedc63c`](https://github.com/AngKS/Layer/commit/dedc63c) |
| [How Layer is built](How-Layer-is-built) | A feature starts with a design doc, then a plan, then subagent-driven development. | The owner | project notes |
| [How Layer is built](How-Layer-is-built) | Performance fixes each get a DEBUG counter and a test that fails first. | Claude | decision log 2026-11-23-performance-review/fixes.md |
| [Magic Pen](Magic-Pen) | Recognition writes straight into the LayerNode tree, with no A2UI round trip and model calls only for ambiguity. | The owner | GitHub [issue #3](https://github.com/AngKS/Layer/issues/3), design doc 2026-11-23 |
| [Magic Pen](Magic-Pen) | Every sketched node keeps a SketchIntent, with placement read as proportional, centred, leading, trailing, then fixed. | Claude, design approved by the owner | design doc section 5, plan 5 call 8 |
| [Magic Pen](Magic-Pen) | The structure pass is rules only, applies at confidence 0.8 when nothing moves over 8 pt, and offers from 0.5. | Claude, design approved by the owner | design doc My call 6, plan 5 call 4 |
| [Magic Pen](Magic-Pen) | An outline round two or more things scores card 0.95, and round one thing 0.6. | Claude | plan 5 call 6, commit [`418014f`](https://github.com/AngKS/Layer/commit/418014f) |
| [Magic Pen](Magic-Pen) | Only one pill shows at a time, and "Did you mean" goes before a structure offer. | Claude | plan 5 call 12 |
| [Screen generation](Screen-generation) | `ScreenBlueprint` is removed and every screen arrives as the tree. | The owner | project notes, semantic tree |
| [Screen generation](Screen-generation) | Hosted models default to A2UI until the benchmark measures both formats. | The owner | design doc, semantic tree, call 17 |
| [Screen generation](Screen-generation) | Hosted models write A2UI unless it has fewer valid screens than the outline or its median first content is more than 25% later. | Claude | design doc, semantic tree, call 8 |
| [Screen generation](Screen-generation) | Layer uses only the SDK's `A2UISwiftCore` and `BasicCatalog` for parsing and validation, never its SwiftUI renderer or `MessageProcessor`. | Claude | design doc, semantic tree |
| [Screen generation](Screen-generation) | The official A2UI package is pinned by revision, because `exact: "0.11.0"` may not resolve against the tag `v0.11.0+swift`. | Claude | commit [`805fad0`](https://github.com/AngKS/Layer/commit/805fad0) |
| [Screen generation](Screen-generation) | Each update merges and lays out off the main actor from a snapshot, and commits only over that snapshot. | Claude | plan 3, call 1 |
| [Screen generation](Screen-generation) | A model never picks a number, and a model's A2UI is read without Layer's look. | Claude | plan 3, call 10 |
| [Screen generation](Screen-generation) | One primary action applies to generated screens but not to A2UI imports. | Claude | plan 3, call 11 |
| [Semantic tree](Semantic-tree-and-layout-engine) | A new nested `LayerNode` replaces `DesignElement` everywhere (option B over A and C). | The owner | design doc 2026-11-23, [issue #3](https://github.com/AngKS/Layer/issues/3) |
| [Semantic tree](Semantic-tree-and-layout-engine) | Copilot's PR #4 shadow tree is rejected for not being the one canonical model. | The owner | [PR #4](https://github.com/AngKS/Layer/pull/4) review |
| [Semantic tree](Semantic-tree-and-layout-engine) | The tree is nested values with a derived index, frames relative to the parent. | Claude | design doc 2026-11-23 |
| [Semantic tree](Semantic-tree-and-layout-engine) | Two container kinds, group and card, with rows, columns, grids, and overlays as layouts. | Claude | design doc 2026-11-23, call 3 |
| [Semantic tree](Semantic-tree-and-layout-engine) | The store cuts over through a temporary flat projection, deleted before merge. | Claude | design doc 2026-11-23, call 2 |
| [Semantic tree](Semantic-tree-and-layout-engine) | Depth is capped at 32, nodes at 5,000, grid columns at 1 to 12. | Claude | design doc 2026-11-23, call 12 |
| [Semantic tree](Semantic-tree-and-layout-engine) | Saved frames are a snapshot and the engine runs again when a design opens. | Claude | design doc 2026-11-23, call 18 |
| [Semantic tree](Semantic-tree-and-layout-engine) | Custom device frames carry margin and maximum content width, and each design has editable tokens. | The owner asked, Claude designed | design doc 2026-11-23, section 14 |
| [Semantic tree](Semantic-tree-and-layout-engine) | Budgets of p95 under 100 ms for a reading and under 16 ms for a layout update, measured against a baseline on main. | The owner | [issue #3](https://github.com/AngKS/Layer/issues/3), benchmark [`semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md) |
| [Semantic tree](Semantic-tree-and-layout-engine) | Readers cache per `contentVersion` instead of recomputing on every read. | Claude | commit [`592da8d`](https://github.com/AngKS/Layer/commit/592da8d), decision record 2026-11-23 |
| [Siri and Shortcuts](Siri-and-Shortcuts) | Siri sees leaves only on the semantic tree, and Get Design Layout shows the containers. | Claude, approved by the owner | semantic tree design doc, 2026-11-23 |
| [SwiftUI code export](SwiftUI-code-export) | The Share menu writes code when shared, through a Transferable, not on every change. | Claude | commit [`d692291`](https://github.com/AngKS/Layer/commit/d692291) |
| [SwiftUI code export](SwiftUI-code-export) | The export follows the nested LayerNode tree and emits stacks, grids, overlays, and cards. | The owner | project notes, and design doc 2026-11-23 |
| [SwiftUI code export](SwiftUI-code-export) | Generated SwiftUI must compile, proved by a swiftc typecheck script. | Claude | design doc 2026-11-23, and commit [`7a37eb3`](https://github.com/AngKS/Layer/commit/7a37eb3) |
| [SwiftUI code export](SwiftUI-code-export) | "Stack" is renamed Structure and stays the default, with Exact Positions kept. | Claude | design doc 2026-11-23, call 11 |
| [SwiftUI code export](SwiftUI-code-export) | Free containers, sketched screens included, keep the reading-order inference in Structure. | Claude | design doc 2026-11-23, plan 3 call 12 |
| [SwiftUI code export](SwiftUI-code-export) | The export names the design's tokens in a DesignTokens.swift file, and a custom frame sets the preview's fixed layout. | Claude | design doc 2026-11-23, section 14 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | One window handler, SqueezeRouter, decides who gets each squeeze. | Claude | decisions 2026-11-23, ruling Z1 |

## 2026-11-24

| Area | Decision | Decided by | Source |
| --- | --- | --- | --- |
| [Canvas and editing](Canvas-and-editing-tools) | The Group menu also wraps things as a Row, Column, Grid or Card. | Claude, under the owner-approved tree design | commit [`00b1f7c`](https://github.com/AngKS/Layer/commit/00b1f7c) |
| [Documents and iCloud](Documents-and-iCloud) | Only file version 4 opens, older files are refused with a message, and Siri and Spotlight skip them. | The owner | commit [`9a947db`](https://github.com/AngKS/Layer/commit/9a947db), design doc 2026-11-23 |
| [How Layer is built](How-Layer-is-built) | The full UI suite runs once per merge, not per task. | The owner | project notes |
| [Screen generation](Screen-generation) | A2UI larger than 16 MB is refused before it is decoded. | Claude | commit [`f0386a8`](https://github.com/AngKS/Layer/commit/f0386a8) |
| [Screen generation](Screen-generation) | A model's outline is read without text sizes, radii, border widths or opacities. | Claude | commits [`6340071`](https://github.com/AngKS/Layer/commit/6340071) and [`28bc6aa`](https://github.com/AngKS/Layer/commit/28bc6aa) |
| [Screen generation](Screen-generation) | No prompt example carries a colour. | Claude | benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md), round 4 |
| [Semantic tree](Semantic-tree-and-layout-engine) | `ScreenBlueprint` and wholesale replacement of a screen's elements are removed. | The owner | commit [`35a3716`](https://github.com/AngKS/Layer/commit/35a3716), design doc 2026-11-23 |
| [Semantic tree](Semantic-tree-and-layout-engine) | Files below version 4 are refused with a clear message and no converter. | The owner | commit [`9a947db`](https://github.com/AngKS/Layer/commit/9a947db), design doc 2026-11-23, call 14 |
| [Testing and benchmarks](Testing-and-benchmarks) | The full UI suite runs once per merge, tasks run unit tests and touched UI tests. | The owner | project notes |

## 2026-11-25

| Area | Decision | Decided by | Source |
| --- | --- | --- | --- |
| [Canvas and editing](Canvas-and-editing-tools) | A double-tap is timed as UIKit times one, 350 ms from the first lift, with the second press at most 750 ms. | Claude | commits [`ae471d7`](https://github.com/AngKS/Layer/commit/ae471d7), [`bd7077d`](https://github.com/AngKS/Layer/commit/bd7077d) |
| [Magic Pen](Magic-Pen) | "Did you mean" re-lays the node from its remembered sketch bounds. | Claude | plan 5 call 13, commit [`7ab5472`](https://github.com/AngKS/Layer/commit/7ab5472) |
| [Screen generation](Screen-generation) | The hosted default flips to the outline after A2UI scored 13 of 24 valid against 24 of 24. | Claude | commit [`cef9c70`](https://github.com/AngKS/Layer/commit/cef9c70) |
| [Semantic tree](Semantic-tree-and-layout-engine) | `ScreenTidy` is removed and tidying runs the structure pass. | The owner | commit [`659c13d`](https://github.com/AngKS/Layer/commit/659c13d) |
| [Semantic tree](Semantic-tree-and-layout-engine) | The index is refreshed across changes, and rules and layout skip unchanged screens, looks, and tokens. | Claude | commits [`2e1d3f3`](https://github.com/AngKS/Layer/commit/2e1d3f3), [`01afc8d`](https://github.com/AngKS/Layer/commit/01afc8d), [`3cf02e8`](https://github.com/AngKS/Layer/commit/3cf02e8), [`7e5ebca`](https://github.com/AngKS/Layer/commit/7e5ebca) |
| [Siri and Shortcuts](Siri-and-Shortcuts) | Opening time limits count 20 ms looks, not clock time. | Claude | commit [`06c54a1`](https://github.com/AngKS/Layer/commit/06c54a1) |
| [SwiftUI code export](SwiftUI-code-export) | Text at a standard size is written by its text style name. | Claude | commit [`434609a`](https://github.com/AngKS/Layer/commit/434609a) |

## 2026-11-26

| Area | Decision | Decided by | Source |
| --- | --- | --- | --- |
| [How Layer is built](How-Layer-is-built) | Parallel lanes never use git stash pop and keep scratch files in their own subfolder. | Claude | project notes |
| [How Layer is built](How-Layer-is-built) | Xcode Cloud trusts the plugins from committed trust files instead of skipping validation. | The owner | commit [`8d92b8d`](https://github.com/AngKS/Layer/commit/8d92b8d) |
| [Magic Pen](Magic-Pen) | Sketch reads send LM Studio no temperature and Anthropic and OpenAI temperature 0. | Claude, on measurement | commit [`2dbfa04`](https://github.com/AngKS/Layer/commit/2dbfa04), benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md) |
| [Model providers](Model-providers) | LM Studio is sent a temperature when one is asked for, and A2UI screens ask for 0.5. | Claude | commit [`cc14865`](https://github.com/AngKS/Layer/commit/cc14865) |
| [Model providers](Model-providers) | Magic Pen sends LM Studio no temperature and Anthropic 0, after 0 misread a close call 5 of 5 on gemma-4. | Claude | commit [`2dbfa04`](https://github.com/AngKS/Layer/commit/2dbfa04) |
| [Screen generation](Screen-generation) | A2UI is asked for one component a line, at temperature 0.5, with `LayerSymbol` as the only icon form. | Claude | merge [`82f45c0`](https://github.com/AngKS/Layer/commit/82f45c0) |
| [Screen generation](Screen-generation) | LM Studio's JSON schema mode is not used, because gemma-4 stopped reasoning under it. | Claude | benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md) |
| [Screen generation](Screen-generation) | The hosted default stays the outline after A2UI reached 20 of 24. | Claude | merge [`82f45c0`](https://github.com/AngKS/Layer/commit/82f45c0) |
| [Testing and benchmarks](Testing-and-benchmarks) | Timed runs gate xcodebuild on the MEASURING flag in the same command. | Claude | project notes |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Hosted voice rules are reworded while the on-device profile stays the same. | The owner | project notes |

## 2026-11-27

| Area | Decision | Decided by | Source |
| --- | --- | --- | --- |
| [Model providers](Model-providers) | Hosted voice replies are capped at 8,192 tokens on LM Studio and OpenAI and 1,024 on Anthropic, and a cut-off ends the command. | The owner | merge [`a20a823`](https://github.com/AngKS/Layer/commit/a20a823) |
| [Model providers](Model-providers) | A hosted tool's number or true or false given for a text argument is read as text. | The owner | commit [`758eea3`](https://github.com/AngKS/Layer/commit/758eea3) |
| [Screen generation](Screen-generation) | A model's A2UI line with one closing pair too many is mended, outside every string and only for a model's answer. | The owner | merge [`0e436a4`](https://github.com/AngKS/Layer/commit/0e436a4) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | Hosted voice leaves a repeated change alone unless the words ask for it. | The owner | project notes, merge 46a9463 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | A command stops after five calls in a row that change nothing, on every model. | The owner | merge 46a9463 |

## 2026-11-30

| Area | Decision | Decided by | Source |
| --- | --- | --- | --- |
| [Component catalogue](Component-catalogue) | Each kind declares typed properties and a SwiftUI recipe held as data in one catalogue entry (approach C over A and B). | The owner | design doc 2026-11-30 |
| [Component catalogue](Component-catalogue) | Add a first wave of six components: segmented control, slider, stepper, picker menu, list row, tab bar. | The owner | design doc 2026-11-30 |
| [Component catalogue](Component-catalogue) | Build blocks in the same project as the catalogue. | The owner | design doc 2026-11-30 |
| [Component catalogue](Component-catalogue) | The six blocks are image gallery, profile header, list section, stat row, empty state, and bottom action bar. | Claude | design doc 2026-11-30, call 6 |
| [Component catalogue](Component-catalogue) | Each kind's entry and each block lives in its own file, with the exhaustive switch kept in Catalogue.swift. | Claude | design doc 2026-11-30, call 1 |
| [Component catalogue](Component-catalogue) | Style stays apart from properties. | Claude | design doc 2026-11-30, call 2 |
| [Component catalogue](Component-catalogue) | Properties are stored in a keyed store written as the old flat keys, and the file stays version 4 with no migration. | Claude | design doc 2026-11-30, call 3 |
| [Component catalogue](Component-catalogue) | The canvas keeps its look, drawing every existing kind pixel for pixel and new kinds as stand-ins in Layer's palette. | Claude | design doc 2026-11-30, call 4 |
| [Component catalogue](Component-catalogue) | Recipes are plain data with one canvas interpreter and one printer, each switching exhaustively over view types. | Claude | design doc 2026-11-30, call 5 |
| [Component catalogue](Component-catalogue) | Block templates are Swift functions that place ordinary nodes marked block.<id>, and only live properties change after placing. | Claude | design doc 2026-11-30, calls 7 and 8 |
| [Component catalogue](Component-catalogue) | A leaf added to a laid-out container is sized as a generated one, and text there takes its container's alignment, in generated screens too. | Claude | design doc 2026-11-30, call 11, and commit [`cea70b9`](https://github.com/AngKS/Layer/commit/cea70b9) |
| [Component catalogue](Component-catalogue) | A tab bar lives only on a screen's root, one per screen, and always pinned. A second is refused when asked for and merged when a file or model brings it. | Claude | design doc 2026-11-30, calls 12 and 19 |
| [Component catalogue](Component-catalogue) | Siri gains the six components but not blocks. | Claude | design doc 2026-11-30, call 15 |
| [Component catalogue](Component-catalogue) | Voice gets no new tools: addElement takes blocks, setText takes lists, styleElement sets the rest through look words. | Claude | design doc 2026-11-30, call 14 |
| [Component catalogue](Component-catalogue) | On-device exposure is chosen by measuring, keeping the image gallery first. | Claude | design doc 2026-11-30, call 16, and commits [`10b2c54`](https://github.com/AngKS/Layer/commit/10b2c54) and 94a697a |
| [Component catalogue](Component-catalogue) | View types, modifiers, and bindings arrive with the first kind that uses them, and the token binding waits for the design system. | Claude | plan 2, call 3 |
| [Component catalogue](Component-catalogue) | Canvas and code agreement is checked by a black-box test with a listed table of known differences. | Claude | plan 2, call 8 |
| [Component catalogue](Component-catalogue) | AppEnum and @Guide literals stay literal, and tests compare the app's App Intents metadata and the tool's JSON schema with the catalogue. | Claude | plan 2, call 14, and commit [`8fac597`](https://github.com/AngKS/Layer/commit/8fac597) |
| [Component catalogue](Component-catalogue) | Canvas and code goldens are pinned before anything moves and are not re-recorded during the move. | Claude | plan 2, call 1 |
| [How Layer is built](How-Layer-is-built) | During builds, no ledgers, report files, or new plan docs, TDD in large batches, one review at the end. | The owner | project notes note build-speed-over-process |
| [How Layer is built](How-Layer-is-built) | Defer timed benchmarks during builds until asked. | The owner | project notes note build-speed-over-process |
| [Magic Pen](Magic-Pen) | Kinds added by the component catalogue get no sketch recognition. | Claude, not objected to by the owner | project notes |
| [SwiftUI code export](SwiftUI-code-export) | Each leaf's body is printed from its catalogue recipe while the three writers keep their own placement. | The owner | design doc 2026-11-30, and commit [`70d93c4`](https://github.com/AngKS/Layer/commit/70d93c4) |
| [SwiftUI code export](SwiftUI-code-export) | Children pinned to the bottom are written in .safeAreaInset(edge: .bottom), and a tab bar as a TabView. | Claude | design doc 2026-11-30, call 9, and commit [`9df8b0c`](https://github.com/AngKS/Layer/commit/9df8b0c) |
| [Testing and benchmarks](Testing-and-benchmarks) | Canvas, code, natural sizes, and Library are pinned as goldens before the recipe rewrite. | Claude | merge 7843c54 |
| [Testing and benchmarks](Testing-and-benchmarks) | Timed benchmarks are deferred during builds until the owner asks. | The owner | project notes note build-speed-over-process |

## 2026-12-01

| Area | Decision | Decided by | Source |
| --- | --- | --- | --- |
| [Component catalogue](Component-catalogue) | Merge feature/component-catalogue to main and push. | The owner | project notes, and commit [`4e34359`](https://github.com/AngKS/Layer/commit/4e34359) |
| [Component catalogue](Component-catalogue) | Defer the timed benchmarks, hosted bake-off, screen benchmark harness runs, and live LM Studio voice check. | The owner | project notes |
| [SwiftUI code export](SwiftUI-code-export) | The TabView uses Tab(_:systemImage:value:) rather than .tabItem. | Claude | plan 4, call 9 |
| [SwiftUI code export](SwiftUI-code-export) | A menu picker is written inside LabeledContent with its label hidden. | Claude | plan 4, call 8 |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | The on-device look list grows only by what the catalogue test asks, to stay within 3,400 tokens. | Claude | commit [`94a697a`](https://github.com/AngKS/Layer/commit/94a697a) |

## 2026-12-06

| Area | Decision | Decided by | Source |
| --- | --- | --- | --- |
| [Edits and undo](Edits-and-undo) | A correction checks `isLastStep` instead of the history mark. | Claude | commit [`ee8735f`](https://github.com/AngKS/Layer/commit/ee8735f) |
| [Edits and undo](Edits-and-undo) | The store's step mirror is trimmed to `levelsOfUndo`, and an edit whose step fell off goes back on top as it ends. | Claude | commit [`ee8735f`](https://github.com/AngKS/Layer/commit/ee8735f) |
| [Edits and undo](Edits-and-undo) | A drag, turn, or command still under way stays above app work that finishes during it ("drag first"). | The owner | commit [`74c0bb6`](https://github.com/AngKS/Layer/commit/74c0bb6), project notes |
| [How Layer is built](How-Layer-is-built) | No comments in code or config, no unrequested docs, task artifacts deleted, every touched file linted. | The owner | .claude/rules/clean-code.md and project notes |
| [How Layer is built](How-Layer-is-built) | Delete the benchmark write-ups, decision logs, design docs, and plans. | The owner | commit [`c631637`](https://github.com/AngKS/Layer/commit/c631637) |
| [How Layer is built](How-Layer-is-built) | SwiftLint 0.65.1 runs in every target, with no_comments at error severity and size limits at the current maximum. | Claude, at the owner's request | commit [`9cf6d71`](https://github.com/AngKS/Layer/commit/9cf6d71) |
| [How Layer is built](How-Layer-is-built) | SwiftLint autocorrect rules that broke the build are off or narrowed, and every target is built after a fix. | Claude | commit [`4aa4d59`](https://github.com/AngKS/Layer/commit/4aa4d59) |
| [Testing and benchmarks](Testing-and-benchmarks) | A full-suite failure counts as new only after alternating runs against main. | Claude | project notes |
| [Testing and benchmarks](Testing-and-benchmarks) | Voice call ordering is checked with a TLA+ model of 11 rules. | Claude | commit [`621ea23`](https://github.com/AngKS/Layer/commit/621ea23) |
| [Testing and benchmarks](Testing-and-benchmarks) | The Siri live test names its own design instead of the one at the front. | Claude | commit [`f56f026`](https://github.com/AngKS/Layer/commit/f56f026) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | A TLA+ model and the verify-voice-call skill check the call's ordering. | Claude | commit [`621ea23`](https://github.com/AngKS/Layer/commit/621ea23) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | The call keeps its queue in number order and "stop" drops only commands given before it. | Claude | commit [`c891416`](https://github.com/AngKS/Layer/commit/c891416) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | A correction checks that the command's own step is still the last. | Claude | commit [`ee8735f`](https://github.com/AngKS/Layer/commit/ee8735f) |
| [Voice and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) | App work that finishes during a drag goes under the drag, and a voice correction after it is refused. | The owner | commit [`74c0bb6`](https://github.com/AngKS/Layer/commit/74c0bb6) |
