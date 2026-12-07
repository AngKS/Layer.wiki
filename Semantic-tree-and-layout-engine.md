Every Layer design is one nested tree of nodes: screens hold a root container, containers hold children, and one layout engine turns that tree into frames. The Magic Pen, the canvas, the Format panel, the Layers panel, voice, Siri, generation, and the SwiftUI export all read and write the same tree. This page is for engineers who need to change the model or the store. It explains how a change travels through the tree, why the tree replaced two earlier models, and what was measured.

## How it works

### The node

[`LayerNode`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/LayerNode.swift) is a value type. Its `children` are `[LayerNode]`, so a whole design is plain nested values that copy, compare, and save as one.

A node is a container when its `kind` is `.group` or `.card`. Every other kind is a leaf. There are 22 leaf kinds in [`ElementKind`](https://github.com/AngKS/Layer/blob/main/Layer/Model/Design.swift), from `title` and `button` to `tabBar`, `drawing`, and `stickyNote`. A `.card` is a container with a look of its own, drawn from the design's tokens: 16 pt padding, a 16 pt radius, and a `#F2F2F7` fill.

A container lays out its children in one of four ways, held in `layout` (nil reads as free):

- `.free`: children keep the frames they were given.
- `.stack(Stack)`: a row or a column, with `spacing`, a cross `alignment`, and a `justify` mode (`start`, `center`, `end`, `spaceBetween`, `spaceAround`, `spaceEvenly`).
- `.grid(Grid)`: equal columns, 1 to 12 of them, filled row by row.
- `.overlay(Alignment)`: children on top of each other, aligned on a nine-point grid.

Each node also carries `padding`, a `width` and `height` `Sizing` (`fit`, `fill(weight:)`, or `fixed`, each with an optional minimum and maximum), a `frame` in its parent's space, an optional `rotation` in degrees, and an optional `pin` (`.bottom`). Content, style, name, lock, and hide flags sit beside these. `sketch` holds a `SketchIntent` for nodes the Magic Pen made: the sketch's original and normalized bounds, the reading's confidence, what decided it, and a placement intent (`fixed`, `leading`, `trailing`, `centered`, or `proportional`). `source` records where a node came from and its key for reconciliation. `unknownKeys` and `unreadChildren` keep anything a newer build wrote, so a save never drops it.

Under a free parent, `frame` is the truth. Under any other layout the engine writes `frame`, so a saved frame is a snapshot of derived data.

### The design

[`TreeContent`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/TreeContent.swift) holds `screens`, `canvas`, `title`, and `settings`. Each [`TreeScreen`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/TreeContent.swift) has a name, an origin and scale on the board, a `deviceID`, and a `root`. `keepRootToDevice` forces the root to be a `.group` the size of the device, upright, with fixed sizing. The open canvas is a list of top-level nodes, each with its own `scale`. Drawings and sticky notes live only there.

`settings` holds the design's [`DesignTokens`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/DesignTokens.swift) and its custom device frames. The tokens default to the numbers the app used before they existed:

- Rhythm: 8, 12, 16, 24, and 32.
- Corner radii: 8, 12, and 16.
- The card's padding, radius, and fill.
- Text sizes: title 28, body 15, and text 17.

[`DeviceFrame`](https://github.com/AngKS/Layer/blob/main/Layer/Model/Design.swift) has 9 built-ins and any number of custom frames with ids that start `custom-`. Every frame carries a `family` and two layout tokens: `margin` (phone 20, tablet 32, desktop 48, watch 8, other 20) and `maxContentWidth` (1080 on a desktop, none elsewhere). `CanvasSettings.device(named:)` looks in the built-ins, then the custom frames, then falls back to the iPhone.

### The index

Nested values make lookups by id slow, so the store keeps a [`TreeIndex`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/TreeIndex.swift). One walk maps each id to its host (a screen or the canvas), parent, sibling index, path, depth, transform to the host, turned shape in host points, and its lock and hide flags combined with its ancestors'. A node's transform composes its ancestors' translations and turns. Containers never scale their children, so a node's absolute pose is its centre, its summed angle, and its own size.

`DesignStore.index` builds the index lazily once per content version. Since the performance sweep, `TreeIndex.refresh(from:to:)` updates the kept index only where the design changed, instead of walking the whole tree again.

### The change pipeline

[`DesignStore`](https://github.com/AngKS/Layer/blob/main/Layer/Model/DesignStore.swift) is the one `@Observable` owner of `content`. Every write goes through its private `change(_:)`. The verbs callers use live in its extensions under [`Layer/Model`](https://github.com/AngKS/Layer/tree/main/Layer/Model): `add`, `move`, `reorder`, `update`, `wrap`, `unwrap`, `setLayout`, `reconcile`, `delete`, and `duplicate` in `DesignStore+Tree.swift`, and turning, devices, sketches, structures, and generated screens in their own files. [`TreeEdit`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/TreeEdit.swift) holds the pure helpers they share: reading order, reorder, copies with new ids, depth and count, and path-addressed writes on `TreeContent`.

A change runs in this order:

1. The verb's body mutates a copy of `content`.
2. [`TreeRules.apply`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/TreeRules.swift) runs once. It keeps each screen's root to its device, moves drawings and sticky notes off screens onto the canvas, removes empty groups, dissolves a free group of one into its parent, keeps pinned children last ([`Pinning`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/Pinning.swift)), and lays out what changed.
3. `followPlacements` brings the placement intents of sketched nodes up to date with where they now sit.
4. A node taken out of a structure the structure pass built is marked declined, so the pass never builds it again.
5. If the design changed, the store records the change in an undo step (see [Edits and undo](Edits-and-undo)) and calls `onChange`, which hands the design to the document.

The rules skip screens and canvas nodes that are unchanged since the store's last version, because that version already follows them. When a design opens, `DesignStore.init` applies the rules in full to a copy and compares once.

### The layout engine

[`LayoutEngine`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/LayoutEngine.swift) is a pure, nonisolated function over values. It builds on iOS and macOS, so the benchmark harnesses on the Mac use the same code. `layOut(_:previous:measure:tokens:diagnostics:)` works in two passes, as SwiftUI does:

1. **Settle.** Free containers sized to fit hug their children's turned shapes, and their children shift so nothing moves on screen.
2. **Place.** Each laid-out container measures its children, then places them. Fixed children take their size first. Fitting children take their natural size, clamped. Filling children share what is left by weight. `justify` spreads leftover space only when no child fills. Grid rows are as tall as their tallest cell.

The engine skips any container whose value and proposed size match `previous`, so an edit lays out only the containers on its dirty path. Frames snap to whole points. It reports `overflow` and `textTooWide` as diagnostics and corrects nothing. `maximumLength` caps any length at 1,000,000 and `maximumGap` caps a gap at 10,000.

[`NaturalSize`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/NaturalSize.swift) reads each kind's natural size from the catalogue: measured text, a label plus padding, the width offered, a fixed size, or the size as drawn. [`TextMeasure`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/TextMeasure.swift) measures text with Core Text and caches up to 2,000 sizes, keyed by string, font size, weight, and width.

[`DeviceReflow`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/DeviceReflow.swift) moves a free screen's children when its device changes. Each unlocked child follows its placement intent. Leading keeps its left inset, trailing its right inset, centred stays centred, proportional scales with the width, and fixed stays put. A row or grid the structure pass built from proportional members scales as a whole. Column screens just lay out again.

### Checking, reconciling, and selecting

[`TreeValidator`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/TreeValidator.swift) checks kinds allowed where they are, depth over 32, more than 5,000 nodes, bad numbers, clipping by the screen, small text, and controls under 44 pt. `fixGenerated` fixes what it can in generated and imported trees. Nothing corrects what a person made.

[`TreeReconciler`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/TreeReconciler.swift) merges each streamed generation into the screen. It keeps a map from each node's key to the id and fields it last wrote. A node still as written is updated. A node the person changed, and every hand-added node, is left alone. [`GenerationWriter`](https://github.com/AngKS/Layer/blob/main/Layer/App/GenerationWriter.swift) runs the merge and the layout off the main actor, then commits once through `DesignStore.commitGenerated`, with the laid-out root handed in so the commit finds nothing dirty.

[`TreeChange`](https://github.com/AngKS/Layer/blob/main/Layer/Tree/TreeChange.swift) lists the node ids and screen ids two versions differ in, and whether board-level fields changed. The undo history uses it to decide whether two edits touched the same things.

[`CanvasSelection`](https://github.com/AngKS/Layer/blob/main/Layer/Model/CanvasSelection.swift) is `.element(NodeRef)`, `.screen(id)`, or `.several(Set)`. A `NodeRef` is a host plus a node id, so a selection survives any edit that keeps ids.

```mermaid
flowchart LR
    A[Stroke or command] --> B[Store verb edits a copy]
    B --> C[Rules tidy the tree]
    C --> D[Engine lays out dirty containers]
    D --> E[Undo step records the change]
    E --> F[Index refreshed]
    F --> G[Canvas and Layers panel redraw]
    E --> H[Document saves design.json]
```

## Why it is built this way

### A design started as screens with element lists, then became one flat list

The first build, on 2026-11-16, kept a `DesignContent` with `screens`, each holding `elements: [DesignElement]`, plus a separate `floating` list for the open canvas (commit [`2eaf70d`](https://github.com/AngKS/Layer/commit/2eaf70d)). On 2026-11-17 the owner asked for "the one flat store implementation" from Claude's sketch-to-UI overview. Claude merged the lists into `DesignContent.elements`, where each element names its `parent` screen or nil, and made `screens` and `floating` views derived from it (commit [`d96aff0`](https://github.com/AngKS/Layer/commit/d96aff0)). Drawings became elements of kind `.drawing` the same day, so ink could be selected, locked, and listed like anything else (commit [`427aa38`](https://github.com/AngKS/Layer/commit/427aa38)). That model saved as file version 3. Claude's own calls in it included order by array position and one Layers panel row per group of touching strokes (project notes).

Groups came on 2026-11-22 as a group item in the flat list, kept sound by `keepGroupsSound` after every change (commit [`7180d97`](https://github.com/AngKS/Layer/commit/7180d97)). Layout lived in three places the design never kept: the code export guessed rows from overlapping frames, `ScreenBlueprint` stacked generated screens top to bottom, and `ScreenTidy` relaid a screen as one column (design doc, 2026-11-23).

### The owner chose a new nested type over growing groups

On 2026-11-23 the owner wrote up a sketch-first architecture as [issue #3](https://github.com/AngKS/Layer/issues/3): one canonical semantic tree, a deterministic layout engine, and A2UI 1.0 only at the import boundary. Claude laid out three options in the design doc:

- **A.** Grow groups into layout containers on top of the flat list. Old files would still open. Claude recommended this.
- **B.** A new nested `LayerNode` replaces `DesignElement` everywhere, and old files stop opening.
- **C.** Keep Copilot's draft [PR #4](https://github.com/AngKS/Layer/pull/4), which added a `LayerNode` shadow tree beside the flat list.

The owner chose B: "go with B" (design doc, 2026-11-23). C was already out. In the owner's review of [PR #4](https://github.com/AngKS/Layer/pull/4), the semantic tree was "not the live editor's source of truth", because `DesignScreen.semanticNodes` sat beside the still-authoritative flat list, and the owner asked to "make one canonical model" ([PR #4](https://github.com/AngKS/Layer/pull/4) review). The same review found that the PR's layout solver gave every top-level container the full screen and ignored sizing, and that its reconciler still replaced elements with fresh ids. The PR never compiled and stays open as a draft.

### Nested values with an index, and frames relative to the parent

Claude's call, accepted with the design doc. Two other shapes were rejected. Normalised storage, with ids pointing at ids as A2UI sends them, "would make B the flat model again under another name". Absolute frames on every node would mean rewriting every descendant when a container moves or turns, as groups did. Parent-relative frames let a container move as one, and the index answers every host-space question in O(1) (design doc, 2026-11-23, "How the nested tree is held").

The drag counters show the effect. On main before the tree, a 60-frame drag of a group of three wrote 240 elements. On the tree it writes 60, the group alone (benchmark [`semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md)).

### Two container kinds, and layouts as a property

Claude's call 3: `.group` and `.card` are the only containers. Rows, columns, grids, and overlays are layouts of either. A2UI works the same way: a Card holds a Column. A free group of one dissolves, and every other container persists, "because a row of one is still a row". There is no spacer node, because `justify` and fill weights cover "actions at the bottom" (design doc, 2026-11-23, calls 3 and 4).

### The branch moved over through a temporary projection

Claude's call 2. The store's stored value became the tree in plan 2 (commit [`997c06b`](https://github.com/AngKS/Layer/commit/997c06b)), and code not yet moved read and wrote a computed flat view of it. Each later plan moved one area and deleted what it no longer needed. A single big rewrite was rejected because "the branch would stay red for days, and reviews couldn't see regressions" (design doc, 2026-11-23). The projection could be exact only because containers never scale children. Plan 6 deleted it with `DesignElement`, `DesignScreen`, and `FloatingElement` (commits [`eaf9145`](https://github.com/AngKS/Layer/commit/eaf9145) and [`a3a6ec4`](https://github.com/AngKS/Layer/commit/a3a6ec4)). The owner asked for six plans built without review stops, then a performance sweep, a merge, and a push. All of it merged as 0.3.0 (6) on 2026-11-25 (commit [`8487674`](https://github.com/AngKS/Layer/commit/8487674)).

### ScreenBlueprint and ScreenTidy were removed

The owner said: "the important part i want built is the screenblueprint removal for a better, more enhanced structural design implementations" (design doc, 2026-11-23). That moved structured generation up to plan 3. `ScreenBlueprint`, its grammar, `writeGenerated`, and replacing a screen's elements wholesale went in commit [`35a3716`](https://github.com/AngKS/Layer/commit/35a3716). Every screen now arrives as a tree through the reconciler. `ScreenTidy` went in commit [`659c13d`](https://github.com/AngKS/Layer/commit/659c13d), where voice's tidy runs the structure pass and the engine lays out what it builds.

### Old files are refused with a clear message, not converted

The owner's choice of B made old files stop opening, and [issue #3](https://github.com/AngKS/Layer/issues/3) said compatibility with old `.layer` files was not required. Claude's call 14 settled on no converter. A file below version 4 throws `TreeManifest.ReadError.olderVersion`, which reads "This design was made by an earlier version of Layer and can't be opened by this one." Siri and Spotlight skip such files rather than list them as empty (commit [`9a947db`](https://github.com/AngKS/Layer/commit/9a947db)). See [Documents and iCloud](Documents-and-iCloud).

### Saved frames are a snapshot, so the engine runs again on open

Claude's call 18. `DesignFile(wrapper:)` runs `TreeRules.apply` on every read, off the main actor, before the store sees the design. The canvas then draws each node exactly in its engine frame. A test checks that Core Text and SwiftUI agree on text heights within 1 pt (design doc, 2026-11-23). Opening costs what the read costs. On a 1,055-node design the read takes 17.0 ms at p50 and the store's rules check another 4.3 ms. Near the cap, at 4,994 nodes, they take 80.3 ms and 20.1 ms (benchmark [`semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md), Debug, simulator).

### Limits of 32 levels and 5,000 nodes

Claude's call 12 set depth 32, 5,000 nodes per design, and grid columns 1 to 12. `TreeRules.maximumDepth` and `maximumNodes` hold them. `reconcile` refuses a write past either limit, and the validator flattens or cuts generated trees to fit (commit [`b5580a8`](https://github.com/AngKS/Layer/commit/b5580a8)).

### Custom device frames carry layout tokens

The owner asked on 2026-11-23 to "support custom device frame components as well for the design tokens". Claude proposed frames stored per design, each with its own margin and maximum content width, and one editable `DesignTokens` value per design whose defaults are the old constants. The owner could correct it and did not (project notes). The engine, the structure pass, the outline parser, the importer, and the validator read the tokens instead of constants, and the export writes a `DesignTokens.swift`. "No model ever picks a number" (design doc, 2026-11-23, section 14).

### Budgets were set before the change and measured after

[Issue #3](https://github.com/AngKS/Layer/issues/3) set the budgets: recognition p95 under 100 ms after the gesture, a simple layout update p95 under 16 ms, 100% stable ids for unaffected nodes, and no claim without a measurement. Claude recorded a baseline on main 8d00fc7 before the store changed, then measured after each plan in the same simulator.

The tree costs more per change than the flat list did, and stays far inside the budget. A move on a 100-node screen took p95 0.183 ms on main and 0.457 ms after plan 2, about 2.5 times as much. After the sweep, the slowest store change is p95 0.638 ms, against the 16 ms budget. Every row was met (benchmark [`semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md)).

### The performance sweep made a change cost what its screen costs

The owner asked for "a performance optimisation sweep after the final task ends" (project notes). Claude ran it on 2026-11-25 against a new large design of 10 screens and 45 canvas nodes, 1,055 nodes in all. Its items, each measured before and after:

- The store keeps its index across changes and refreshes it where the design changed (commits [`2e1d3f3`](https://github.com/AngKS/Layer/commit/2e1d3f3) and [`ff30355`](https://github.com/AngKS/Layer/commit/ff30355)). A move with its next read went from 2.140 ms to 1.143 ms at p50.
- The rules look only at screens and canvas nodes that changed (commit [`01afc8d`](https://github.com/AngKS/Layer/commit/01afc8d)).
- A look change lays nothing out, through `LayoutEngine.laysOutAlike` (commit [`3cf02e8`](https://github.com/AngKS/Layer/commit/3cf02e8)).
- A token change lays out only text measured at a changed size, through `NaturalSize.isMeasuredDifferently` (commit [`7e5ebca`](https://github.com/AngKS/Layer/commit/7e5ebca)). The card radius step fell from 4.698 ms to 0.172 ms.
- Siri's element query works out a snapshot's elements once per query (commit [`9d59b1e`](https://github.com/AngKS/Layer/commit/9d59b1e)). Ten identifiers fell from 78.7 ms to 7.0 ms at p50.

A drag frame on the large design fell from p95 2.275 ms to 0.598 ms. A leaf's move there now takes 0.438 ms, against 0.392 ms on the 100-node screen alone (benchmark [`semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md)).

An earlier change from the 2026-11-23 performance review also shapes the store. `DesignStore.contentVersion` exposes a change count, and readers such as the selection's turn session cache their results per version, so 50 frames of reads form one session instead of about 100 (commit [`592da8d`](https://github.com/AngKS/Layer/commit/592da8d), decision record [`2026-11-23-performance-review/fixes.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/fixes.md)).

## Known limits and open questions

As of 2026-12-06:

- The record shows no install of a tree build, 0.3.0 or later, on the owner's iPad. Every budget above was measured in the iPad simulator in Debug. The spec's "checked on the iPad" for the 16 ms budget is not done.
- The canvas workout's CPU time is 8.0% over the pre-tree baseline. The benchmark attributes most of the gap to slower cores on the day, since main measured in the same hour was 7.5% over the same column. Against a same-hour baseline the tree is 3.2% over, inside one run's spread.
- Opening a design runs the rules twice, once in the read and once in the store's check. The check adds about a quarter to opening, on the main actor.
- The validator's issues for layouts a person made are not shown anywhere on the canvas. They reach only tests and the generation's status.
- Old designs cannot be converted. Anything made before version 4 must be shared as an image or code from an older build.
- Telling a hosted model a screen as A2UI is not built. Typed screen edits and voice describe the screen with the indented canvas picture instead (design doc, 2026-11-23, plan 6 call 11).
- Undo steps hold whole design values. Unchanged lists are shared, so the cost is the changed parts, but there is no byte budget on the 50-step history.

## Sources

The design docs, plans and benchmarks below were deleted from the repository on 2026-12-06. The links open each one at the last commit that had it. "Project notes" are the notes Claude kept between sessions, which are not in the repository.

- [Semantic tree design doc, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-23-semantic-tree-design.md)
- [Semantic tree plan 1, foundations](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-23-semantic-tree-1-foundations.md)
- [Semantic tree plan 2, store cutover](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-23-semantic-tree-2-store-cutover.md)
- [Semantic tree plan 6, Siri, voice and finish](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-23-semantic-tree-6-siri-voice-finish.md)
- [Performance review of the code, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/code-review.md)
- [Performance review fixes, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/fixes.md)
- [Benchmark `semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md)
