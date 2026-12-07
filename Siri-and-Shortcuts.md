Layer exposes its designs, screens, and elements to Siri, Shortcuts, Spotlight, and App Shortcuts through App Intents. Its 43 actions make designs, add and build screens, and add, style, and arrange elements. Each change lands in the design as one undo step, the same as a change made by hand. This page is for engineers who work on `Layer/Intents`. It explains how an intent finds a design, opens it through the document browser, and edits it, and why the code is shaped the way it is. For the list of actions, their units, and their text formats, read [docs/automation.md](https://github.com/AngKS/Layer/blob/main/docs/automation.md).

![How a Siri action reaches a design, with the inputs and output of the live Siri test](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/siri-shortcuts.gif)

The same video as an [MP4 file](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/siri-shortcuts.mp4).

This video has no screenshots of the app. The simulator can't capture Siri's own UI, and the live Siri test runs its actions with no design on screen. The slides show the test's real inputs and the output it checks.

## How it works

All the code lives in [`Layer/Intents`](https://github.com/AngKS/Layer/tree/main/Layer/Intents): 12 files, about 4,200 lines, and 43 intents. The files split by what they act on.

- [`DesignIntents.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/DesignIntents.swift) has Create, Open, Find, Rename, Describe, Get Design Layout, Export Design as Image, and Generate SwiftUI Code.
- [`ScreenIntents.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/ScreenIntents.swift) has Add Screen, Build Screen, Show Screen, Find Screens, and the screen edits.
- [`ElementIntents.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/ElementIntents.swift) has the 14 element actions: add, retext, style, move, move to another screen, align, arrange, duplicate, delete, hide, lock, rename, select, and find.
- [`CanvasIntents.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/CanvasIntents.swift) has canvas settings, the view, Draw Strokes, Erase Ink, Zoom to Fit, Undo, Redo, the two Magic Pen actions, and `LayerShortcuts`, the 10 App Shortcuts with their Siri phrases.
- [`ImageIntents.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/ImageIntents.swift) has Make Image with Image Playground and Add Picture.
- [`LayerEntities.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/LayerEntities.swift) has the entities, the `AppEnum` choices, and `LayerIntentError`, whose messages are what Siri says when an action fails.
- [`DesignActions.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/DesignActions.swift) has the shared helpers, the entity queries, and `TakenAction`, the system undo record.
- [`OpenDesigns.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/OpenDesigns.swift), [`DesignLibrary.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/DesignLibrary.swift), [`DesignIndexer.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/DesignIndexer.swift), [`OnscreenContext.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/OnscreenContext.swift), and [`DesignLayoutWriter.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/DesignLayoutWriter.swift) do the work behind them.

```mermaid
flowchart LR
	A[Phrase or Shortcut] --> B[Intent runs]
	B --> C[Query finds the design]
	C --> D{Is it open?}
	D -- no --> E[Document browser opens the file]
	D -- yes --> F[One undo step in the design]
	E --> F
	F --> G[Canvas shows the change]
	F --> H[Spotlight updates 3 s later]
```

### Entities and queries

Three entities stand for what Siri can name.

- `DesignEntity` is an `IndexedEntity`. Its id is the file's place: `icloud:` or `local:` and a path relative to that root, or `file:` and an absolute path (`DesignLibrary.id(for:)`).
- `ScreenEntity` is an `IndexedEntity` with the id `design|screen`.
- `ElementEntity` is an `AppEntity` with the id `design|host|element`, where the host is a screen's UUID or `canvas`.

`DesignQuery`, `ScreenQuery`, and `ElementQuery` resolve these ids. Each reads through `DesignActions.snapshot(design:)`. That function asks `OpenDesigns.shared` first, so an open design answers from its live `DesignStore`. A closed design answers from disk through `DesignLibrary.summary(for:)`, which decodes the file off the main actor. Listing every design never downloads one that iCloud keeps only in the cloud. A placeholder is listed by name, unread.

The queries cap their suggestions. Designs suggest the first 20. Screens suggest up to 40 from the 5 newest designs. Elements suggest the front design's leaves, with the selected one first. A string match on elements searches open designs only.

### Opening a design

An intent that names a design calls `DesignActions.model(for:)`, which calls `OpenDesigns.open(design:)`. Here is what happens, in order.

1. `OpenDesigns` returns the design's `AppModel` if a window already shows it. It follows renames, so an id from before a rename in Files still finds the design (`currentID(for:)`).
2. Otherwise it turns the id back into a URL with `DesignLibrary.url(for:)` and checks the file exists.
3. `DocumentBrowser.open(_:)` looks for the `UIDocumentBrowserViewController` that `DocumentGroup` puts in each window. It tries every 100 ms for up to 3 s, and prefers the scene in the foreground. It searches each controller's children and its `presentedViewController`, because on iPadOS 26 and later `_UIDocumentLaunchViewController` presents the browser rather than holding it as a child.
4. The open runs inside `OneAtATime`, with an 8 s limit. One action opens a design at a time, and a stuck open gives up and lets the next one go.
5. `DocumentBrowser.pick` puts away the design on screen first. It readies that design to close, as the back button does, waits up to 2 s for any presentation to finish, and dismisses it. The limit counts looks 20 ms apart, not the clock, so a main thread stall uses up one look rather than the whole wait.
6. It then calls the browser delegate's `documentBrowser(_:didPickDocumentsAt:)` with the URL, as if you had tapped the file.
7. `OpenDesigns` waits up to 3 s for the new `AppModel` to register, and tries the whole open up to 3 times before it throws `couldNotOpen`.

An `AppModel` registers with `OpenDesigns` only once the system tells it its file URL. SwiftUI calls `DesignEditor.init` many times, and the throwaway models must not become "the design at the front".

### Editing

Every edit goes through `DesignActions.edit(_:undoManager:actionName:_:)`. It opens an edit with `store.beginEdit(by: .app)`, names it, runs the change, and ends it. The change is one step in the design's own history, so the Undo button takes it back like any hand edit.

The same function also registers a `TakenAction` with the intent's own `undoManager`, for Siri's Undo. `TakenAction.takeBack()` restores only what that action changed. When everything it changed has been changed again since, it does nothing and shows a notice on the canvas instead: "Siri couldn't undo ... Use Undo in Layer to go back step by step."

After an edit, `DesignActions.reveal` switches to Select and glides the canvas to show what changed. It also selects what changed, except after **Add Screen** and **Build Screen**, which leave the selection as it was.

Edits run in the foreground. 38 intents declare `supportedModes = .foreground`. The 5 that only read run in the background: Find Designs, Describe Design, Get Design Layout, Generate SwiftUI Code, and Find Screens.

### What Siri sees

Siri sees leaves only. `DesignSnapshot.elements` lists `screen.root.leaves` and the canvas's leaves. A group, a card, a row, a column, a grid, and an overlay are not entities, and a selected container is invisible to Siri. An element inside a locked or hidden container counts as locked or hidden itself.

Get Design Layout fills that gap for a model or a Shortcut that needs structure. It returns the whole design as JSON: each screen's device, position, and scale, each element's frame in screen points, each container with its layout, padding, sizing, and children, the canvas settings, the ink's stroke count and bounds, and `unreadMagicPenSketch` when the Magic Pen has strokes not yet read. The tree caps a design at 5,000 things and 32 levels deep (`TreeRules`).

### Onscreen context

[`CanvasScreen`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/CanvasScreen.swift) attaches `.appEntityIdentifier(model.designEntityIdentifier)` and `.appEntityUIElements`. When Apple Intelligence asks what is on screen, `AppModel.onscreenEntities` returns each visible or selected screen as a `ScreenEntity` with its view bounds, and its visible leaves as `ElementEntity` subelements. Loose leaves on the canvas come after the screens.

### Spotlight

`DesignIndexer.designChanged` runs on every change to a design. It pushes a 3 s deadline back and keeps one pending task per design, so a drag does not make a task per frame. When the deadline passes, it indexes the design and its screens with `CSSearchableIndex.indexAppEntities`, and deletes the screens that are gone. It keeps a record of indexed screens in user defaults under `spotlightIndexedScreens`.

At launch, `LayerApp.init` calls `DesignIndexer.reindexLibrary()`, which brings the index in line with the files, and then `LayerShortcuts.updateAppShortcutParameters()`. A design it can't read keeps its entries. Unit tests swap in `NoSpotlight`.

### Image Playground

Make Image with Image Playground opens the Image Playground sheet over the canvas. You pick the picture, and it lands as a new image element on the screen, or replaces the picture of the image you named. The intent throws `imagePlaygroundUnavailable` when `ImagePlaygroundViewController.isAvailable` is false.

### The Siri AI preview folder

[`SiriAIPreview`](https://github.com/AngKS/Layer/tree/main/SiriAIPreview) holds work that needs the Siri AI Developer Preview SDK: `ScreenSpecTool.swift`, a generable screen spec, and `Skills.skillsbundle` with three skills (build-screen, find-and-share, restyle-elements). No target includes the folder and nothing in it has been compiled. Its [README](https://github.com/AngKS/Layer/blob/main/SiriAIPreview/README.md) lists the steps to take once a preview SDK is installed.

## Why it is built this way

### Intents open designs by acting as the document browser's delegate

SwiftUI's `openDocument` and `newDocument` are unavailable on iPadOS. Layer is a `DocumentGroup` app, so the only object that can open a file into a window is the browser `DocumentGroup` made. Claude chose to call the browser delegate's `didPickDocumentsAt`, the same path a tap takes (commit [`2d214ec`](https://github.com/AngKS/Layer/commit/2d214ec), 2026-11-16). Create Design writes a new package with `NSFileCoordinator` and then opens it the same way. Finding the browser needed one more step: on iPadOS 26 and later it is presented by `_UIDocumentLaunchViewController`, so the search walks presented controllers as well as children (project notes, 2026-11-16).

### Opening is serialized and time-limited

The overnight audit found races between opens (finding D9, 2026-11-22). Two actions could each put away the design the other was opening. A design put away to open another was dismissed directly, so its browser thumbnail was never drawn and a name still being thought up was dropped. Claude's fixes, accepted by the owner when the audit merged, put opens through `OneAtATime` with an 8 s limit, ready the outgoing design as the back button does, and never pick late after a timeout (commits [`0b6f544`](https://github.com/AngKS/Layer/commit/0b6f544), [`36744d6`](https://github.com/AngKS/Layer/commit/36744d6), [`0345c05`](https://github.com/AngKS/Layer/commit/0345c05), [`7fd4343`](https://github.com/AngKS/Layer/commit/7fd4343)). A later sweep made the limits count 20 ms looks instead of clock time, after a test stalled the main thread 1.5 s against a 1 s limit and the open gave up before UIKit could finish (commit [`06c54a1`](https://github.com/AngKS/Layer/commit/06c54a1), 2026-11-25).

### Edits run in the foreground only

The owner decided that Siri edits run in the foreground only (project notes, 2026-11-16). An edit needs the design's live `DesignStore`, its undo history, and its window, and opening a design means bringing up its window. Read-only actions don't need any of that, so they run in the background and read closed designs from disk.

### Siri's undo takes back only its own action

An earlier `TakenAction` put back the whole design as it was before the action, and so threw away hand edits made since. After the design was closed and opened again, it reached the old store and did nothing. The audit changed it to take back only what the action changed, and to say so when nothing is left to take back (commit [`3a7502d`](https://github.com/AngKS/Layer/commit/3a7502d), 2026-11-22, and commit [`ff86441`](https://github.com/AngKS/Layer/commit/ff86441)). The same audit gave each concurrent edit its own identity and undo step in `DesignStore`, so a Siri edit and a drag in progress never end each other.

### Siri sees leaves only

When groups arrived, the design doc kept them out of Siri. Voice and Siri had to keep working with grouped elements without knowing about groups (design doc, 2026-11-18). The semantic tree design restated the rule, "Siri still sees leaves only. Get Design Layout shows the tree" (design doc, 2026-11-23). It was one of Claude's calls in that doc, which the owner read and approved. Entity ids kept their form, `design|host|uuid`, so Shortcuts built before the tree still resolve (commit [`04c7e34`](https://github.com/AngKS/Layer/commit/04c7e34)). Get Design Layout kept every key it had and added the containers (commit [`b624cad`](https://github.com/AngKS/Layer/commit/b624cad)). The record does not say whether containers as entities were weighed and rejected, or only deferred.

### Intent text never names Apple trademarks

App Store Connect rejected build 0.1.0 (1) on 2026-11-17 with ITMS-90626, because intent enum names and descriptions said "iPhone", "iPad", and "Siri". Claude renamed the device choices to Phone, Large phone, Small phone, Tablet, Small tablet, Large tablet, Laptop, Large laptop, and Desktop, and kept the stored ids (`iphone`, `ipad`, and the rest) unchanged (commit [`ad4dffc`](https://github.com/AngKS/Layer/commit/ad4dffc)). The rule covers intent titles, descriptions, parameter text, and enum display names. Runtime messages, such as the undo notice, are not intent metadata.

### Image Playground opens its sheet instead of making images in the background

`ImageCreator` makes images without a sheet, but it is deprecated in iOS 27 and refuses background work. Claude made the intent open the same Image Playground sheet the paperclip menu opens (commit [`a603413`](https://github.com/AngKS/Layer/commit/a603413), 2026-11-16). The sheet hangs off a background view, because attaching it to the canvas rebuilt the design's editor.

### Preview APIs wait in a folder no target builds

The plan was to make each intent a tool a model can call. Xcode 27.2's SDK has none of the Siri AI Developer Preview APIs: no `.tool` trait, `ToolIntent`, `GenerableEntity`, `@AppEntity(.generable)`, `CardSnippet`, `description:` on `@Property`, or Skills Bundle template (project notes, 2026-11-16). Claude staged that work uncompiled in `SiriAIPreview` rather than guess at signatures inside a target (commit [`2d214ec`](https://github.com/AngKS/Layer/commit/2d214ec)). Build Screen already reads the same outline the generable spec is meant to produce, so the spec can drop in later.

### AppIntents is weak-linked in every file

The owner raised the deployment target to iOS 27.0 on 2026-11-17. The compiler then stopped guarding `EntityQuery.displayRepresentations(for:)`, but the simulator's iOS 27.0 runtime lacked the symbol, so every launch crashed with "Symbol not found" before a test ran. Claude added `@_weakLinked import AppIntents` to every file that imports it, since Swift needs one import style per module in a target (commit [`6c1cbfc`](https://github.com/AngKS/Layer/commit/6c1cbfc)). The commit calls it a simulator runtime gap, not a code fault.

### Spotlight indexing waits for the design to settle

`designChanged` runs on every frame of a drag. It first cancelled and remade a task on each call. Claude changed it to keep one task and move its deadline. 3,000 rapid calls then averaged about 0.0009 s instead of 0.0017 s, half the cost (commit [`34780ec`](https://github.com/AngKS/Layer/commit/34780ec), 2026-11-17).

## Known limits and open questions

These items are open as of 2026-12-06.

- Nothing in `SiriAIPreview` has been compiled. Its README still speaks of an iOS 26.6 deployment target, but `project.yml` sets 27.0.
- No test checks intent text for Apple trademarks. A search of `LayerTests` finds none, so the rule rests on review.
- `SiriIntentsLiveTests` is skipped under the CI test plan. A rare search miss in it ("sign in" found nothing) is unexplained.
- Two `OpeningDesignTests` timing tests fail in every full unit run and pass alone. The cause is not found.
- The audit's device checklist has Siri items: open design B within 2 s of drawing in A, open an evicted iCloud design, and undo a Siri edit after hand edits. The record does not show their device results.
- Element string matching searches open designs only. Asking for an element by its words in a closed design finds nothing.
- No automated test covers Siri's speech, the App Shortcut phrases, or onscreen context, and the record shows no device run of them. The simulator has no working Apple Intelligence model.

## Sources

The design docs, plans and benchmarks below were deleted from the repository on 2026-12-06. The links open each one at the last commit that had it. "Project notes" are the notes Claude kept between sessions, which are not in the repository.

- [Groups and layers design doc, 2026-11-18](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-18-groups-layers-design.md)
- [Semantic tree design doc, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-23-semantic-tree-design.md)
- [Automation reference](https://github.com/AngKS/Layer/blob/main/docs/automation.md)
