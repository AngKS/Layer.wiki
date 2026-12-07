Every change to a Layer design belongs to an edit, and every edit that changes something becomes one named undo step. A drag, a turn, a scrub, a pen stroke, typing, a generation, a spoken command, and a Siri action can all run at once, and each still undoes on its own. This page explains how `DesignStore` tracks edits, how undo takes back only an edit's own changes, how ink joins the same history, and why the history works this way.

## How it works

### An edit has its own identity

[`DesignStore`](https://github.com/AngKS/Layer/blob/main/Layer/Model/DesignStore.swift) hands out `DesignStore.Edit` objects. `beginEdit(by:)` returns a new edit, and `endEdit(_:)` ends that one edit and nothing else. Each edit has an `Editor`:

- `.hand`: a drag, resize, stroke, scrub, typing, or a Format panel change.
- `.turn`: a twist or the rotation knob. `beginEdit(by:takingOver:)` lets a turn take over a drag it cuts short, so one step reads "Move and Rotate".
- `.app`: the app's own work, such as a generation, a template, a Siri action, or a drawing read on request.

A change says whose it is with `act(for:)`. A change made inside `act(for: edit)` belongs to that edit. A change that names no edit joins the hand edit begun last, unless that edit was opened with `takingOnlyItsOwn: true`, as the Format panel's adjustment is. An `.app` edit only ever holds what is made for it.

A spoken command uses a held edit. `VoiceAgent` calls `beginHeldEdit(named:)` before it runs the command's tools and `endHeldEdit()` after, and every voice tool acts for it through `actingForCommand`. `asOneStep` and `asOwnStep` wrap one-off changes, such as adding a custom device or a template, in an edit of their own.

The callers that open edits are few: [`SelectionLayer`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/SelectionLayer.swift) for drags and resizes, [`InkCanvas`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/InkCanvas.swift) for each use of a PencilKit tool, `AppModel` for turns, scrubs, Format panel changes, conversions, and generations, [`VoiceAgent`](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceAgent.swift) for commands, and [`DesignActions`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/DesignActions.swift) for Siri.

### A step records runs, and undo reverts three ways

The first change an edit makes creates a `HistoryStep` and registers it with the document's `UndoManager` in its own undo group. Later changes by the same edit add to that step.

A step keeps `runs`, each a pair of the design before and after a stretch of the edit's changes. Back-to-back changes extend the last run. When another edit changed the design in between, `record(from:to:change:)` checks with [`TreeChange`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/TreeChange.swift) whether the two touched the same nodes or screens. If not, it folds the gap into the run. If they did, it starts a new run.

Undo calls `takeBack(_:)`, which reverts the step's runs in reverse with `TreeContent.reverting(_:to:)`. The revert is three-way: it compares the current design, the run's after, and the run's before, field by field ([`TreeRevert.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/TreeRevert.swift)). What the step added goes, what it removed comes back in its place, and fields it changed go back. Whatever other edits did in between stays, even to the same node. Each node is compared as a record: its fields without children, its parent, and the sibling before it. `LayerNode.revertedFields` names every field, and `TreeRevertTests.fieldListNamesEveryField` fails if one is missing, because a missing field would make undo restore the whole node. After the revert, `TreeRules.apply` runs, and the store registers the reverse as a redo step.

`endEdit` withdraws a step that `changesNothing`, so a drag that ends where it began leaves no step. A step that does change something asks for a save with `markNeedsSaving()`.

### Steps have names

Every step is named for what it did, and the Undo menu shows the name. Canvas edits name themselves "Move", "Resize", "Rotate", "Drawing", or "Erase". The Format panel uses "Format", the text popover "Typing", generation "Generate Screen", devices "Add Device", "Edit Device", and "Delete Device", and A2UI import "Import A2UI". A spoken command is "Voice Command", or "Change Screen" when it is scoped to one screen.

### The app's finished work goes on top

A generation can stream for seconds while the person keeps drawing and dragging. When an `.app` edit ends, `putOnTop(_:)` decides where its step goes:

1. If no finished step registered after it touched what it touched, the store moves its step to the top of the history, so one undo takes back the generation or command first.
2. Any hand edit still under way, such as a drag that started during the generation, has its step moved back above it. The owner calls the rule "drag first": undo takes back whatever ended last.
3. If a finished step after it touched the same things, the step stays where it is, so undo order follows what depends on what.

`moveStepToTop(of:)` withdraws the step and registers a copy at the top.

### The history holds 50 steps

`DesignStore.undoLevels` is 50. Setting the store's `undoManager` sets its `levelsOfUndo` to 50. The store keeps its own mirror of the undoable steps, `undoable`, and `register(_:)` trims it to `levelsOfUndo` so it never claims a step the `UndoManager` has dropped. When an edit ends whose step fell off the history while it ran, as a long generation's can, `endEdit` puts it back on top.

### A voice correction checks that its step is still the last

After a spoken command ends, `VoiceAgent` keeps the command's edit only if `store.isLastStep(edit)` is true. When the next command starts with a correction such as "No, that's wrong", the agent asks `isLastStep` again. If the command's step is still last, the agent undoes it, then runs the correction. If anything has gone on top since, such as a drag that ended after it, the agent refuses and says it did not undo. A spoken "undo" acts like the Undo button.

### Ink undo belongs to the design

Ink lives in PencilKit, on the document's `PKCanvasView`, but its history is the design's. Each group of touching strokes is a node of kind `.drawing` on the open canvas, and [`DrawingSync`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/DrawingSync.swift) keeps the canvas and those nodes in step.

The document canvas hands PencilKit an [`InkUndoManager`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/InkCanvas.swift) with `levelsOfUndo` set to 1. It forwards `undo()`, `redo()`, `canUndo`, `canRedo`, and the menu titles to the document's undo manager, and re-posts its notifications, so the palette's buttons and the undo gestures still work. When a tool use begins, `InkCanvas` opens an edit named "Drawing" or "Erase". Each ink change becomes a store change in that edit through `model.inkChanged`, and the canvas then calls `inkUndoManager.removeAllActions()` to drop whatever PencilKit registered. Undo then puts the canvas back from the design.

The Magic Pen draws on a separate `SketchCanvasView` whose `undoManager` is nil. Its strokes never enter any history. A conversion is one step of its own.

```mermaid
flowchart LR
    A[Gesture, tool, or command begins] --> B[beginEdit returns an Edit]
    B --> C[Changes act for the edit]
    C --> D[Step records runs]
    D --> E[endEdit]
    E --> F{App work?}
    F -->|yes| G[putOnTop, open drags above]
    F -->|no| H[Step stays, save requested]
```

## Why it is built this way

### The Magic Pen has its own canvas with no undo manager

Claude's call on 2026-11-16, when the owner asked for a document-based app with the PencilKit palette. Sharing one canvas for Magic Pen sketches and document ink was rejected, because converted sketches would leave stale entries in PencilKit's undo history (project notes).

### Ink history moved from PencilKit into the design

Claude's call on the unified canvas model branch, which the owner merged on 2026-11-18. PencilKit's own undo entries stopped working once the canvas had been set from code. The commit records the bug: "draw two strokes, move the drawing, undo the move, and the next undo did nothing". Once drawings became elements, the canvas would be set from code whenever a drawing was moved, locked, hidden, copied, or deleted, so the bug would happen far more often. The fix makes each tool use one design step and lets `InkUndoManager` keep nothing PencilKit registers (commit [`0c5acac`](https://github.com/AngKS/Layer/commit/0c5acac)). A UI test draws, moves, and undoes back through the move and both strokes.

### Each concurrent edit is its own step

The owner asked on 2026-11-22 for an overnight audit to "vet through all implicit and explicit state machines and iron out any race conditions" (project notes). The audit found that every gradual edit shared one slot in `DesignStore`, and a generation held it too. The first edit to end closed it for all. A stroke, a conversion, a template, a Siri action, a scrub, or the generation ending cut short a drag, turn, or generation still going. Every later frame or streamed line then became a step of its own and pushed the 50-step history out. A generation's step also swallowed unrelated taps made while it ran (commit [`f790641`](https://github.com/AngKS/Layer/commit/f790641)).

Claude redesigned the store so each edit has an identity and a step of its own, and undo reverts only that step's changes. With nothing interleaved the result is exactly the old snapshot restore. Corrections followed from the same work: a spoken correction never undoes a hand change made while the command ran (commit [`d4642a3`](https://github.com/AngKS/Layer/commit/d4642a3)), "undo" takes back the last step while a correction takes back only the command's own (commit [`6b16874`](https://github.com/AngKS/Layer/commit/6b16874)), and every step is named (commit [`e3042d1`](https://github.com/AngKS/Layer/commit/e3042d1)). The audit merged into main as 0.2.0 (4), with 1,009 unit tests green (project notes).

### Undo on the tree reverts per field, keyed by parent

When the semantic tree replaced the flat list, the design doc required that undo semantics stay: "Every step is a three-way, per-property revert of only its own changes, so concurrent edits ... undo on their own" (design doc, 2026-11-23). Claude's plan 2 call 9 carried the algorithm over, keyed by parent instead of by host. When a node's parent differs among current, after, and before, its frame and angle merge as poses in host space and then go back into the parent's space. "Without this, undoing a regroup after a drag would make the node jump." A node whose parent is gone lands on the canvas where it was (plan 2, 2026-11-23, call 9, commit [`dedc63c`](https://github.com/AngKS/Layer/commit/dedc63c)).

### The history is capped at 50 steps

The cap came in the 2026-11-16 performance and resource pass from an iPadOS audit (commit [`f9feb40`](https://github.com/AngKS/Layer/commit/f9feb40)). The 2026-11-23 code review estimated the memory it allows: 50 pen-ups on a 300 KB drawing hold about 15 MB, and 50 element-list copies at 500 elements about 11 MB. It called that acceptable on an iPad mini and proposed a byte budget as later work (decision record [`2026-11-23-performance-review/code-review.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/code-review.md)).

### Corrections ask whether the step is last, not whether the history moved

Claude's fix on 2026-12-06, during the voice call verification work. "No, that's wrong" used to compare the store's `historyMark`. Adding and then withdrawing a step also moves the mark, so a drag that ended where it began, or a generation that wrote nothing, made a valid correction refuse. `isLastStep(_:)` asks whether the command's own step is still the top one. In the same commit the store trimmed its `undoable` mirror to `levelsOfUndo`, and `endEdit` began putting an edit back on top when its step had fallen off the history while it ran, so a long generation stays undoable. Three tests came first and all failed on main: "the correction is refused, and undo never takes the screen back" (commits [`9cbca13`](https://github.com/AngKS/Layer/commit/9cbca13) and [`ee8735f`](https://github.com/AngKS/Layer/commit/ee8735f)).

### A drag still under way stays above finished app work

The owner chose "drag first" on 2026-12-06 (project notes). The case: a person is dragging when a generation or a spoken command finishes. Before the change, the finished work went on top and the drag's step sat below it, although the drag would end later. Now `putOnTop` moves the app's step to the top, then moves the open edits' steps back above it, so undo takes back whatever ended last. One result follows from the rule: a voice correction after such a drag is refused, because the command's step is no longer last. Three tests failed first, then passed with the change (commits [`bdc6987`](https://github.com/AngKS/Layer/commit/bdc6987) and [`74c0bb6`](https://github.com/AngKS/Layer/commit/74c0bb6)).

## Known limits and open questions

As of 2026-12-06:

- Nothing in the undo path has run with a real Apple Pencil on a device with the tree builds. The palette's own Undo and Redo buttons, a real lasso, and undo during a streaming generation are on the 2026-11-22 device checklist. The record does not say whether that checklist was run.
- The checklist itself flags one open behaviour: drawing strokes while a screen is written, then pressing the palette's Undo once, may take back the whole screen (decision record [`2026-11-22-audit-device-checklist.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-22-audit-device-checklist.md)).
- There is no byte budget on the history. Each step holds design values, and memory grows with large drawings.
- Several timing tests touching drags, the reconciler, voice-tool undo, and the file-name redo fail now and then in the full suite and pass alone (project notes).
- Siri's live test once missed a search ("sign in" found nothing). The cause is unexplained.

## Sources

The design docs, plans and benchmarks below were deleted from the repository on 2026-12-06. The links open each one at the last commit that had it. "Project notes" are the notes Claude kept between sessions, which are not in the repository.

- [Semantic tree design doc, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-23-semantic-tree-design.md)
- [Semantic tree plan 2, store cutover](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-23-semantic-tree-2-store-cutover.md)
- [Performance review of the code, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/code-review.md)
- [Audit device checklist, 2026-11-22](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-22-audit-device-checklist.md)
