Layer writes every screen as a SwiftUI view you can paste into an Xcode project. The export walks the design's semantic tree: rows and columns become `HStack` and `VStack`, grids become `Grid`, and each leaf is printed from its kind's recipe in the [component catalogue](Component-catalogue). This page is for engineers who change the generator or anything it reads. It covers `SwiftUICodeGenerator` and its writers, the two layout modes, previews, navigation titles, rotation, tab bars and pinned children, the **Code** tab and the **Share** menu, the compile check, and the A2UI export beside it.

![One catalogue entry drawn on the canvas, edited in the Format panel and printed as SwiftUI](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/catalogue-to-code.gif)

The same video as an [MP4 file](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/catalogue-to-code.mp4).

## How it works

### Where code is asked for

Three places ask for code, and all three call the same functions in [`Layer/Code/SwiftUICodeGenerator.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Code/SwiftUICodeGenerator.swift):

- The **Code** tab of the Layers panel. `CodePane` in [`Layer/Chrome/LayersPanel.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/LayersPanel.swift) shows one screen's file.
- The **Share** menu in [`Layer/Chrome/ShareMenu.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/ShareMenu.swift).
- Siri's **Generate SwiftUI Code** intent in [`Layer/Intents/DesignIntents.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/DesignIntents.swift).

`code(for:in:settings:)` returns one screen's source. `files(for:settings:)` returns one file per screen, plus `DesignTokens.swift` first when any screen uses a token.

### From tree to source

The export runs in this order:

1. `Context(_:)` reads the design once: its `DesignTokens`, each screen's device, a unique type name per screen, and token names for margins and maximum content widths. Two screens called "Home" become `Home` and `Home2`.
2. `view(for:in:settings:)` writes `import SwiftUI`, `struct <Name>: View`, and a body from `ScreenWriter.body()`.
3. `ScreenWriter.body()` picks a writer by `CodeSettings.layout` and the root's layout:
	- **Structure** with a laid-out root calls `columnScreen()`, which writes nested stacks from the tree.
	- **Structure** with a free root, such as a sketched screen, calls `freeScreen(belowNavigationBar:)`, which infers rows from positions.
	- **Exact Positions** calls `absolute()`.
4. If **Title as Navigation Title** is on, the first title in reading order leaves the body, and the body goes inside `NavigationStack { ... .navigationTitle("...") }`.
5. If the root holds a tab bar, `tabView(_:holding:)` wraps everything in a `TabView`.
6. If the screen used a token, the `DesignTokens` enum follows. If **Include Preview** is on, a `#Preview` closes the file.

Each leaf goes through one of three writers in [`SwiftUICodeGenerator+Leaves.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Code/SwiftUICodeGenerator+Leaves.swift): `inferredLeaf` for free containers, `positionedLeaf` for Exact Positions, and `laidOutLeaf` for children of stacks, grids, and overlays. Each asks [`RecipePrinter`](https://github.com/AngKS/Layer/blob/main/Layer/Code/RecipePrinter.swift) for the body, passing a `Recipe.Target` (`.inferred`, `.positioned`, or `.laidOut`) and its own frames. Then it appends `finish`, which writes the border overlay, `.shadow(color: .black.opacity(0.18), radius: 10, y: 5)`, and `.opacity`, then `turn`, which writes the rotation, then the placement.

```mermaid
flowchart LR
	T[Screen in the tree] --> W[ScreenWriter.body]
	W --> S[Structure: nested stacks]
	W --> I[Structure on a free root: inferred rows]
	W --> X[Exact Positions: ZStack and offsets]
	S --> P[RecipePrinter writes each leaf]
	I --> P
	X --> P
	P --> O[Code tab, Share menu, Siri]
```

### Nested stacks from the tree

`block(of:)` writes a laid-out container by its `LayerNode.Layout`:

- A stack becomes `VStack(alignment:spacing:)` or `HStack(alignment:spacing:)`. When no child fills the main axis and at least 1 pt of room is left, `justify` becomes `Spacer()`s: one before for `end`, one each side for `center`, one between each pair for `spaceBetween`.
- A grid becomes `Grid(alignment:horizontalSpacing:verticalSpacing:)` with a `GridRow` per row. Columns are kept within 1 to 12.
- An overlay becomes `ZStack(alignment:)`.
- A free container inside a laid-out one falls back to inferred rows, framed `.frame(width:height:alignment: .topLeading)`.

`sizingFrames(of:in:)` turns each child's sizing into frames. A fixed size gives `.frame(width:height:)`. A fill gives `.frame(maxWidth: .infinity)`. A fit gives nothing for a recipe that sizes itself. An image with an aspect writes `.aspectRatio(1, contentMode: .fit)`, or `4 / 3` and so on, inside a flexible frame. A card adds `.background(.background.secondary, in: .rect(cornerRadius: DesignTokens.cardRadius))` after its padding.

A column screen ends with its margin padding and `.frame(maxHeight: .infinity, alignment: .top)`. Spacing that matches a step of the design's rhythm is written by name, such as `spacing: DesignTokens.rhythm[2]`, and the margin as `.padding(DesignTokens.margin)`.

### Inferred rows on free screens

A sketched screen has a free root: its children keep their drawn places. [`SwiftUICodeGenerator+Inference.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Code/SwiftUICodeGenerator+Inference.swift) reads them in reading order and writes a `VStack`. The rules are these:

- Items sort by their top edge. A free group is transparent, so its members join the reading.
- Two items share a row when they don't overlap across and overlap down by at least half the shorter one's height. A row of two or more becomes an `HStack` spaced by its smallest gap.
- A screen's column spacing is 16 pt (`spacing`). A gap 2 pt or more beyond it becomes `.padding(.top, gap - 16)`.
- The side margin is the smallest distance from any item to either edge. The first item's distance below the safe area becomes `.padding(.top, ...)`. With a navigation title, the safe area grows by 96 pt (`navigationBarHeight`).
- When the last row sits within 60 pt of the bottom safe area and more than 32 pt below the row above, a `Spacer()` holds it down. Otherwise the stack ends with `.frame(maxHeight: .infinity, alignment: .top)`.

### Exact Positions

`absolute()` writes a `ZStack(alignment: .topLeading)` that starts with `Color.clear`. Each leaf gets its size from its recipe's `Frame.positioned` and is placed with `.offset(x:y:)`. Leaves sort by top edge. Each card is written as a `RoundedRectangle` fill, placed before the first leaf it holds. Positions come from `TreeIndex`'s host shapes, so a leaf inside a turned container lands where the canvas draws it. The stack ends with `.ignoresSafeArea()`.

### Previews, titles, rotation, tabs, and pins

These options and node features change the output:

- **`#Preview`.** On by default. A standard device writes `#Preview { Name() }`. A custom device frame writes `#Preview(traits: .fixedLayout(width:height:))` at its size.
- **Navigation title.** Off by default. When it's on, `firstTitle(in:)` finds the first title, skipping pinned children, and the screen is wrapped in a `NavigationStack`.
- **Rotation.** A turned leaf is finished, then turned with `.rotationEffect(.degrees(15))`, then placed. A turned container writes `.rotationEffect` after its frames and card background. Angles pass through `Rotation.kept`.
- **Tab bar.** `TabView(selection: .constant(i))` holds one `Tab(title, systemImage:, value:)` per item. The chosen tab holds the screen's content, and every other tab holds `Text(title)`. Symbols pass through `SystemSymbol.resolve`, as the canvas draws them.
- **Pinned children.** Children pinned to the bottom go in `.safeAreaInset(edge: .bottom, spacing:)`. On a column screen they keep the column's alignment, spacing, and margins. On a free screen each keeps its x.

Numbers are rounded to 0.1 pt. Text literals escape quotes, backslashes, and control characters. Each named node gets its name as a `// name` line above its code.

### The Code tab

The **Code** tab sits in the Layers panel beside **Layers**. A menu at its top picks the screen by file name. **Code Options** holds **Layout** (**Structure** or **Exact Positions**), **Include Preview**, and **Title as Navigation Title**, saved in the design's `CodeSettings`. **Copy** puts the source on the pasteboard.

`CodePreview` makes the code at once for a newly shown screen. For the same screen, it waits until the design has stayed the same for 300 ms (`CodePreview.settle`), so a drag doesn't regenerate code every frame. [`SwiftHighlighter`](https://github.com/AngKS/Layer/blob/main/Layer/Code/SwiftHighlighter.swift) colours each line by token: 13 keywords, capitalised words as types, strings, numbers, and calls after a dot as methods. `CodeView` shows the lines with line numbers in a 12.5 pt monospaced font.

### The Share menu

The **Share** menu offers code for the selected screen, or the first screen when none is selected:

- **SwiftUI Code** is a `ShareLink` over `SharedSwiftUICode`, a `Transferable`. The source is written when you share, not when the design changes.
- **A2UI JSON** writes `<Name>.a2ui.json` from `A2UIExporter.document(for:surfaceID:)`.
- **SwiftUI Files for All Screens** appears when the design has more than one screen. `CodeFiles.write` puts every file from `files(for:settings:)` in a temporary `SwiftUI-<UUID>` folder, removed when the share sheet closes.

### The compile check

[`scripts/check-generated-swiftui.sh`](https://github.com/AngKS/Layer/blob/main/scripts/check-generated-swiftui.sh) proves the generated code compiles:

1. It runs `GeneratedCodeExportTests` with `TEST_RUNNER_LAYER_CODE_OUT` set to a temporary folder. The suite is skipped unless that variable is set.
2. The test writes every fixture design (at least 12) in both layouts, with and without a navigation title, and with and without a preview. It writes each design's files together and each screen alone, plus `ViewTypes.swift` from hand-made recipes that use every view type. It expects at least 100 files.
3. The script runs `xcrun swiftc -typecheck -target arm64-apple-ios27.0-simulator` on each folder, six at a time, and prints `<n> files typecheck`.

Set `LAYER_SIMULATOR` and `LAYER_DERIVED_DATA` to your own simulator and build folder. The defaults name a simulator from the semantic-tree work.

### A2UI export

[`Layer/A2UI/A2UIExporter.swift`](https://github.com/AngKS/Layer/blob/main/Layer/A2UI/A2UIExporter.swift) writes the same tree as A2UI 1.0 messages: a `createSurface` with Layer's catalogue ID and an `updateComponents` with every component. Leaves use each kind's `A2UIMapping` from the catalogue. Stacks become Basic `Row` and `Column`. Grids, overlays, and free containers become Layer's `LayerGrid`, `LayerOverlay`, and `LayerFree`. Every component carries Layer's own look in `@metadata.extensions.layer`: kind, properties, style, sizing, padding, layout, block, pin, and, inside a free parent, frame and rotation. Layer can then read its own export back without loss. Hidden nodes and drawings are left out, as in the SwiftUI export.

## Why it is built this way

### The export follows the tree as nested stacks

Before 2026-11-23, every design was one flat list of elements at absolute frames, and the export guessed rows from overlapping frames (design doc, 2026-11-23). The owner chose to rebuild Layer around a nested `LayerNode` tree ("go with B"), and the export was rewritten to emit nested stacks, grids, overlays, and cards (project notes, 2026-11-23). The first milestone was to sketch a card or a two-column layout and export SwiftUI that contains `Grid` and the card's background (commit [`f36ab30`](https://github.com/AngKS/Layer/commit/f36ab30)). The rewrite landed as commit [`72edd30`](https://github.com/AngKS/Layer/commit/72edd30) on 2026-11-24.

### Sketched screens keep the reading-order inference

A sketched screen has a free root, so it has no stacks to follow. Claude ruled, during plan 3, that free containers in **Structure** keep the older reading-order inference, read from the tree, so a sketched screen's code doesn't regress (design doc, 2026-11-23, plan 3 call 12). The design doc asks that a sketched screen of leaves export byte for byte as before. The golden `Code/sketch-structure.swift.txt` holds it, and no test re-records it.

### Two layout modes, with Structure the default

**Exact Positions** has been in the export since the first days (commit [`458c0ad`](https://github.com/AngKS/Layer/commit/458c0ad), 2026-11-16). The record doesn't say why it was added. A likely reason, which is an inference, is a fallback when the inferred rows misread a layout. The semantic-tree design renamed "Stack" to **Structure** and made it the default (design doc, 2026-11-23, call 11). Old files that say `stack` still decode as `.structure`.

### Leaf bodies come from the catalogue, placement stays in the writers

The component catalogue design moved each leaf's body into a recipe, so the canvas and the code print the same structure (design doc, 2026-11-30). The three writers kept their own placement and frame logic because the placement differs by writer, while the body doesn't. The printer landed with every code golden byte for byte (commit [`70d93c4`](https://github.com/AngKS/Layer/commit/70d93c4)).

### Generated code must compile, and a script proves it

The semantic-tree design lists "generated SwiftUI that doesn't compile" as a failure even if everything works (design doc, 2026-11-23). The check typechecks with `swiftc` rather than reading strings, so a missing argument label fails it (commit [`7a37eb3`](https://github.com/AngKS/Layer/commit/7a37eb3), 2026-11-23). Hand-made recipes for each new view type were typechecked before any kind used them (plan 4, call 25).

### The tab bar exports as a TabView with the Tab API

The component catalogue design asked for `.tabItem { Label(...) }`. Claude ruled to write `Tab(_:systemImage:value:)` instead, because the generated code targets iOS 27 and typechecks without deprecations that way (plan 4, call 9). The **Exact Positions** layout writes a `TabView` too, with the other children at their offsets in the chosen tab.

### A menu picker is written inside LabeledContent

The design doc gave a bare `Picker("Sort by", ...).pickerStyle(.menu)`. Outside a `Form`, a menu picker shows only its value, while the canvas draws the label on the leading side. Claude ruled to wrap it in `LabeledContent` with the picker's label hidden, so the canvas and the code agree (plan 4, call 8).

### Pinned children go in a bottom safe area inset

Tab bars and bottom action bars sit at the bottom of the screen while the rest of the content starts at the top. Claude's call 9 added a `pin` field for children of a screen root, written as `.safeAreaInset(edge: .bottom)`, or as a `TabView` for the tab bar (design doc, 2026-11-30). The inset pads the content to leave the same room the canvas leaves (commit [`9df8b0c`](https://github.com/AngKS/Layer/commit/9df8b0c)).

### Design tokens are named in the code

The owner asked to "support custom device frame components as well for the design tokens" (project notes, 2026-11-23). Claude proposed a per-design `DesignTokens` set and custom device frames, and the export writes them as `DesignTokens.swift` with names such as `DesignTokens.rhythm[2]` and `DesignTokens.margin` (design doc, 2026-11-23, §14). A custom frame's size sets the `#Preview`'s fixed layout. The roadmap's reason is that named tokens in code, rather than literal numbers, are what make a theme change restyle every screen (`magic-pen-expansion.md` §4).

### Code is made when it is looked at

With the **Code** tab open, a 60-frame drag once generated and coloured the code 60 times. After the change, it generated none during the drag and once as it settled (commit [`ed39ccc`](https://github.com/AngKS/Layer/commit/ed39ccc), 2026-11-22). The **Share** menu likewise writes code only when you share, through a `Transferable` (commit [`d692291`](https://github.com/AngKS/Layer/commit/d692291)).

### Text sizes are written as text styles

The export writes text at a standard size by its style name: Large Title 34, Title 28, Title 2 22, Body 17, and Subheadline 15. Any other size is written as `.system(size:)` (commit [`434609a`](https://github.com/AngKS/Layer/commit/434609a), 2026-11-25). Canvas and code then agree whatever a design's own text sizes are.

### The code lives in the Layers panel, as in the reference video

Layer recreates a sketch-to-design concept video. The owner's written spec asked for a code panel, and the owner asked for the video to be recreated "exactly as shown". The video's side panel has a **Layers** tab beside the code, so the **Code** tab sits in the Layers panel (project notes, 2026-11-16).

## Known limits and open questions

As of 2026-12-06:

- Controls are bound to `.constant(...)`. The export writes no state, actions, or navigation between screens. Play Mode, actions, and data binding are out of scope (design doc, 2026-11-23).
- A tab bar's other tabs are `Text(title)` placeholders.
- Pictures aren't exported. An image is `Image("<layer name>")`, or `Image("photo")` when unnamed, and the asset isn't in the shared files.
- Colours are literal `Color(red:green:blue:)`, apart from the card's standard fill. Semantic colours and dark mode wait for the design system project.
- **Exact Positions** ignores the safe area and fixes every frame, so its code doesn't adapt to other devices.
- The compile check runs by hand. Xcode Cloud's scripts in `ci_scripts/` don't call it. Its default simulator name points at a simulator from the semantic-tree work, which was deleted after that merge (project notes, 2026-11-25).
- The check proves the code compiles, not that it renders like the canvas. The code goldens and the agreement test cover appearance only for their fixtures.
- `SwiftHighlighter` reads one line at a time and doesn't colour comments.

## Sources

The design docs, plans and benchmarks below were deleted from the repository on 2026-12-06. The links open each one at the last commit that had it. "Project notes" are the notes Claude kept between sessions, which are not in the repository.

- [Semantic tree design doc, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-23-semantic-tree-design.md)
- [Semantic tree plan 3, structured generation](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-23-semantic-tree-3-structured-generation.md)
- [Component catalogue design doc, 2026-11-30](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-30-component-catalogue-design.md)
- [Component catalogue plan 4, components](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-30-component-catalogue-4-components.md)
