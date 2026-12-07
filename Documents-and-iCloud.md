A Layer design is a `.layer` document: a package folder that Files shows as one item, saved in iCloud Drive or on the iPad. This page covers what is inside the package, which files open, how the file takes the board's name, why a Quick Look extension draws the thumbnail, and what about iCloud has never been tested. It is for engineers who touch saving, opening, or the document browser.

## How it works

### The document

[`LayerApp`](https://github.com/AngKS/Layer/blob/main/Layer/App/LayerApp.swift) is a SwiftUI `DocumentGroup` of [`LayerDocument`](https://github.com/AngKS/Layer/blob/main/Layer/Document/LayerDocument.swift), with a `DocumentGroupLaunchScene` whose button reads **New Design**. `LayerDocument` is a `ReferenceFileDocument`. It holds one [`DesignFile`](https://github.com/AngKS/Layer/blob/main/Layer/Document/DesignFile.swift) behind an `OSAllocatedUnfairLock`, with a change counter, so the system can take a snapshot on any thread.

`AppModel` wires the store to the document. The store's `onChange` calls `document.update { $0.content = content }` after every change. The editor passes SwiftUI's `undoManager` to `DesignStore.undoManager`, and the store's `markNeedsSaving()` posts `NSUndoManagerWillCloseUndoGroup` when an edit ends. The document system takes that as unsaved work and autosaves. See [Edits and undo](Edits-and-undo).

### The package

The type is `kahshin.layer.design`, exported in [`project.yml`](https://github.com/AngKS/Layer/blob/main/project.yml) with the `layer` extension, conforming to `com.apple.package` and `public.composite-content`. The app owns it, opens it in place, and edits it. [`DesignPackage`](https://github.com/AngKS/Layer/blob/main/Layer/Document/DesignPackage.swift) names the parts:

- `design.json`: the tree, written by `TreeManifest.encode` with sorted keys. It holds `version`, `content`, and `fileName`.
- `ink/<node-uuid>`: one file of PencilKit strokes for each drawing, measured from its frame.
- `images/<uuid>`: attached pictures.
- `QuickLook/Thumbnail.jpg`: a picture of the board.
- Any part this build doesn't know, kept as it was read.

`DesignFile.wrapper(replacing:)` builds the package. For each part, `file(_:named:onDisk:)` reuses the `FileWrapper` already on disk when its bytes are equal, so a save rewrites only parts that changed. A picture no node shows is left out. Unknown keys on the design, its settings, its screens, its nodes, and its custom devices, nodes of a kind this build can't read, and their ink and pictures are all kept and written back.

### What opens

`DesignFile(wrapper:)` reads a package in this order:

1. A single file, not a folder, is a version 1 design. `refusal(ofSingleFile:)` reads its version and throws `olderVersion`.
2. `TreeManifest.decode` reads `version` first. Below 4 it throws `olderVersion`, above 4 `newerVersion`, and anything it can't parse `unreadable`.
3. Each drawing's ink is read from `ink/`, pictures from `images/`, and the preview from `QuickLook/`.
4. `TreeRules.apply` runs on the whole tree before the store sees it, so the engine's frames are fresh.

The three errors read:

- "This design was made by an earlier version of Layer and can't be opened by this one."
- "This design was saved by a newer version of Layer. Update Layer to open it."
- "This design can't be read."

Siri, Shortcuts, and Spotlight read designs through `DesignFile.content(at:)`, which loads only `design.json`. [`DesignLibrary.read`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/DesignLibrary.swift) skips a file that throws a `ReadError`, so an old design is left out rather than listed as empty. A design that is only in iCloud and not downloaded is listed by its name, without downloading it.

### The file is named after the board

The board's name and the file's name stay the same. `design.json` remembers `fileName`, the name the design last saw on disk. `AppModel.matchNameAndFile()` runs after every change:

1. If the name on disk differs from `fileName`, someone renamed the file elsewhere, for example in Files. The board takes the new name, outside the undo history.
2. Otherwise, when the board has a name, [`DesignFileName.fileName(for:)`](https://github.com/AngKS/Layer/blob/main/Layer/Document/DesignFileName.swift) turns it into a file name. It replaces `/`, `:`, `\`, newlines, and control characters with `-`, drops leading dots, and keeps 100 characters.
3. `DesignFileName.rename(_:to:)` moves the package with an `NSFileCoordinator`, writing the source `.forMoving` and the destination `.forReplacing`, and calls `item(at:didMoveTo:)`. If the name is taken it adds " 2", " 3", and so on.
4. If the file got a numbered name, `numberTitle` gives the board the same number without adding an undo step.

An untitled design takes the name the document browser gave it, and the app remembers that base name as the untitled name.

### The thumbnail

`AppModel` redraws the board's picture 5 seconds after the last change, off the main actor, and stores it in `DesignFile.preview`. It also redraws when the app leaves the foreground, when the design closes, and before sharing. `BoardSnapshot.thumbnailParts` draws the screens and canvas nodes through the same views as the canvas, with the ink on top, at 480 points on the longest side, an aspect between 0.8 and 1.25, and JPEG quality 0.8.

The [`LayerThumbnails`](https://github.com/AngKS/Layer/tree/main/LayerThumbnails) target is a Quick Look thumbnail extension, `kahshin.Layer.Thumbnails`, for `kahshin.layer.design`. Its [`ThumbnailProvider`](https://github.com/AngKS/Layer/blob/main/LayerThumbnails/ThumbnailProvider.swift) opens `QuickLook/Thumbnail.jpg` inside the package and draws it scaled to fit the size asked for. It compiles only one file from the app, `DesignPackage.swift`, so it needs no model code.

### iCloud

The app's container is `iCloud.kahshin.Layer`, public to the document scope and shown as "Layer" in iCloud Drive. The entitlements ask for CloudDocuments only. [`CloudFile`](https://github.com/AngKS/Layer/blob/main/Layer/Document/CloudFile.swift) does three jobs:

- `syncState(of:)` reads the ubiquity resource values and gives a `SyncState`: "On this iPad only", "In iCloud Drive", "Uploading to iCloud…", "Waiting to upload", or "iCloud couldn't upload this design".
- `prepareContainer()` runs at launch and settles conflicts in the container's Documents folder.
- `keepConflictingVersionsNow(of:)` copies each unresolved conflict version beside the design as "Name (from Device)", or "Name (other version)" when the saving device has no name, then marks it resolved. The editor then explains which copies it kept.

`AppModel.checkFile()` runs when the app becomes active and after each document state change. It settles conflicts first, then reads the sync state. While a design is uploading or waiting, it checks again after 3 seconds, doubling the wait up to 60 seconds, and stops while the app is not active.

```mermaid
flowchart LR
    A[Store change] --> B[LayerDocument updated]
    B --> C[Edit ends, save requested]
    C --> D[Snapshot taken]
    D --> E[Package built, unchanged parts reused]
    E --> F[Written to iCloud Drive or the iPad]
    F --> G[Thumbnail extension shows Thumbnail.jpg]
```

## Why it is built this way

### `ReferenceFileDocument`, not the iOS 27 `Document` protocol

Claude's call on 2026-11-16, when the owner asked for a document-based app like Freeform with iCloud. The minimum was iPadOS 26.6 then, and iOS 27's `Document` protocol needs 27.0. On 2026-11-17 the owner raised the minimum to iOS and iPadOS 27 ("let's target our app for iOS27 from now on"). Since then `Document`, with its `apply(snapshot:previous:)` for iCloud changes, is possible. Claude's note records that moving to it is a separate decision to raise with the owner, not one to make unasked (project notes). The record does not show it was raised. The code still uses `ReferenceFileDocument`.

### A design is a package, not one JSON file

The first build saved a package, file version 2, and still read version 1 single files (commit [`2eaf70d`](https://github.com/AngKS/Layer/commit/2eaf70d)). Claude's notes give two reasons: iCloud re-uploads only the part that changed, and the thumbnail can live inside the document (project notes). The record names no one who chose it beyond the build the owner asked for.

The package paid off as ink moved into the design. On 2026-11-17 the app stopped re-encoding ink when only the design changed. Saving a design with a large drawing 30 times, changing only its title, went from 6.3 ms to about 0.5 ms a save (commit [`eacea1f`](https://github.com/AngKS/Layer/commit/eacea1f)). The same day, drawings became nodes, each saved as `ink/<id>` and rewritten only when that drawing changes (commit [`427aa38`](https://github.com/AngKS/Layer/commit/427aa38)).

### File versions moved with the model, and the last move refused the old ones

The file version tracks the model:

1. Version 1: one JSON file, before this repository's first commit.
2. Version 2: the package, with one `drawing.data` for the whole board's ink (commit [`2eaf70d`](https://github.com/AngKS/Layer/commit/2eaf70d), 2026-11-16).
3. Version 3: one flat list of elements, with ink per drawing in `ink/` (commits [`d96aff0`](https://github.com/AngKS/Layer/commit/d96aff0) and [`427aa38`](https://github.com/AngKS/Layer/commit/427aa38), 2026-11-17). Versions 1 and 2 still opened.
4. Version 4: the semantic tree (commit [`9a947db`](https://github.com/AngKS/Layer/commit/9a947db), 2026-11-24).

Version 4 dropped the old readers. The owner chose a clean break when picking option B for the semantic tree, and [issue #3](https://github.com/AngKS/Layer/issues/3) said old `.layer` files need not open. Claude's call 14 ruled out a converter, with the advice to share anything worth keeping as an image or code from the old build before installing the new one (design doc, 2026-11-23). An old file shows the "earlier version" message instead of opening empty or losing content.

### Saving keeps what this build can't read

The 2026-11-22 overnight audit found that saving could drop data a newer build wrote. Claude's fixes keep pictures and ink of elements this build can't read, package parts it doesn't know (commit [`f15cef0`](https://github.com/AngKS/Layer/commit/f15cef0)), and keys a newer Layer added (commit [`b43187f`](https://github.com/AngKS/Layer/commit/b43187f)). The tree kept the rule: unknown keys on every level and unread nodes in their place (design doc, 2026-11-23, section 12).

### The file follows the board's name with a coordinated move

The first commit already had "files named after their boards" (commit [`2eaf70d`](https://github.com/AngKS/Layer/commit/2eaf70d)). Claude's notes record how: the design remembers the name it last saw, a different name on disk means a rename elsewhere, and naming the board renames the file with a coordinated move. The move "worked on an open document without the editor resetting" in the simulator (project notes). The audit made the rename not count the design's own file as taken (commit [`138bde9`](https://github.com/AngKS/Layer/commit/138bde9)), kept board names through undo, and showed an untitled board by its file's name (commit [`847fb87`](https://github.com/AngKS/Layer/commit/847fb87)). A name given without a step, from Files or a suggestion, is never put back by undo (commit [`f4ebeed`](https://github.com/AngKS/Layer/commit/f4ebeed)).

### A Quick Look extension draws the thumbnail

iOS does not use `QuickLook/Thumbnail.jpg` by itself. Claude tested it in the simulator and Files showed the generic icon, so the app ships `LayerThumbnails` to read the picture and hand it to Quick Look (project notes). The extension was signed under the team's profile on 2026-11-16.

### Conflicts keep every version as a copy

Claude's call in the first build (commit [`2eaf70d`](https://github.com/AngKS/Layer/commit/2eaf70d)). When iCloud reports a conflict, `CloudFile` copies each other version beside the design, named for the device that saved it, and resolves the conflict. Nothing is merged and nothing is lost. A merge is impossible to verify without a second device on the account.

## Known limits and open questions

As of 2026-12-06:

- iCloud sync, conflict copies, and upload status have never been exercised. The simulator has no iCloud account, and the record shows no device run with one. Claude's notes say to treat iCloud as untested until the owner reports a device run (project notes).
- The record shows no install of a version 4 build on the owner's iPad, so old designs on the device have not met the refusal message there.
- The move to the iOS 27 `Document` protocol is undecided.
- Every save still compares each drawing's bytes with the copy on disk, which reads every ink file. The 2026-11-23 code review planned a per-drawing memory of the last bytes written. The code still compares against disk.
- `design.json` is encoded whole on every save. The 2026-11-23 code review put that at about 5 to 15 ms at 500 elements on the flat model, and it has not been measured on the tree.
- A design saved without a preview, or before the first redraw 5 seconds in, shows the generic icon, because the extension returns nothing when the JPEG is missing.
- Opening reads and lays out the whole design. On a 1,055-node design that takes 17.0 ms at p50, and 80.3 ms at 4,994 nodes (benchmark [`semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md), Debug, simulator).

## Sources

The design docs, plans and benchmarks below were deleted from the repository on 2026-12-06. The links open each one at the last commit that had it. "Project notes" are the notes Claude kept between sessions, which are not in the repository.

- [Semantic tree design doc, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-23-semantic-tree-design.md)
- [Benchmark `semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md)
