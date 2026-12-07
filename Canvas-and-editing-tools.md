The canvas is where you draw with Apple Pencil and edit with a finger: select elements, group them, turn them, put them in order and fine-tune them in the **Format** panel. This page is for engineers who work on the canvas, the selection, or the chrome around it. It covers how the canvas layers fit together, how a touch becomes an edit, and why the main interaction rules are the way they are.

![Selecting, grouping, turning and arranging on the canvas](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/canvas-editing.gif)

The same video as an [MP4 file](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/canvas-editing.mp4).

## How it works

### One touch, from glass to design

A touch takes one of two roads. Pencil ink goes to PencilKit, and `DrawingSync` copies it into the design. Everything else goes through Layer's own recognisers to `AppModel`, which asks `DesignStore` for the change. Every change is one undo step, and the SwiftUI layers redraw from the store.

```mermaid
flowchart LR
	A[Touch on the canvas] --> B{Pencil in Draw?}
	B -->|yes| C[PencilKit ink]
	C --> D[DrawingSync]
	B -->|no| E[Tap, drag, twist and lasso recognisers]
	E --> F[AppModel picks, moves or turns]
	D --> G[DesignStore records one undo step]
	F --> G
	G --> H[Canvas layers and panels redraw]
```

### The canvas is a stack of layers

[`CanvasScreen`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/CanvasScreen.swift) is one `ZStack`. From the back:

1. `LiveCanvasGrid`, the dot or line grid, drawn from a tiled image in [`CanvasEffects.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/CanvasEffects.swift).
2. An `OnCanvas` layer with one `ScreenView` per screen and one `CanvasNodeView` per node on the open canvas. Both live in [`NodeView.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/NodeView.swift). `NodeView` is recursive: a container draws its children, and a leaf draws `ElementView` from [`PhoneScreenView.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/PhoneScreenView.swift). The file keeps its old name, but it no longer holds a `PhoneScreenView` type. Locked drawings are drawn here by [`InkPicture`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/InkPicture.swift), which renders saved ink to an image.
3. [`InkCanvas`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/InkCanvas.swift), a `UIViewRepresentable` with two `PKCanvasView`s. `DocumentCanvasView` holds unlocked drawings and the palette's pens. `SketchCanvasView` holds Magic Pen strokes.
4. A second `OnCanvas` layer for the Magic Pen retrace glow and ghosts. It takes no touches.
5. The editing layers: `SelectionLayer`, `HoverOutline`, `SweepOutline`, `SelectionActions` (the selection popover), `SuggestionPill`, `PenCursor` and `EdgeGlow`.

The chrome sits in overlays above the stack: `TopBar`, the **Layers** panel on the left, the **Format** panel on the right, and `ViewControls` (undo, redo and zoom) in the bottom-left corner.

Because the PencilKit view sits above the element layer, unlocked ink always draws above every element. Layer order applies to everything else.

### The viewport ties SwiftUI to PencilKit

Both PencilKit canvases are scroll views 20,000 by 20,000 points, with zoom from 0.1 to 4 ([`Viewport.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Model/Viewport.swift)). The document canvas leads. `InkCanvas.Coordinator.viewportChanged(by:)` copies its offset and zoom to the sketch canvas and writes `AppModel.viewport`. `AppModel` stores the two halves apart, as `scrollOffset` and `zoomScale`, so a view that needs only the zoom doesn't redraw on a pan.

`Viewport` converts between view points and canvas points with `viewPoint(for:)` and `canvasPoint(for:)`. `OnCanvas` applies the viewport to the element layers with `.scaleEffect` and `.offset`. It renders at the settled zoom's display scale, capped at 2x, and sets `isCanvasZooming` during a pinch so screen shadows drop until the pinch settles.

A programmatic zoom glides. `InkCanvas.Coordinator.zoom(to:)` keeps the middle of the view fixed, and `ZoomAnimation` eases there over 0.3 s on a display link. **Zoom to Fit Content** fits the design into the area below the top bar and above a 92 pt bottom margin.

### Pencil draws, a finger interacts

`AppModel.tool` is `.draw` or `.select`. In Draw, `AppModel.fingerDraws` decides whether a finger draws too. It starts true. The first Pencil touch, seen by a window-level `PencilDetector`, calls `pencilTouched(at:)` and switches it off, unless you set **Draw with Finger** yourself in the Magic Pen tab of the board menu.

`InkCanvas.Coordinator.refresh()` turns that state into PencilKit settings:

- The drawing policy is `.pencilOnly` in Draw, or `.anyInput` while a finger draws and the system doesn't prefer Pencil-only drawing.
- In Draw, once a finger no longer draws, the canvas tap and box recognisers take direct touches only, so a finger selects while the Pencil draws.
- In Select, the tap takes a finger, a Pencil or a pointer.
- A Pencil touch in Draw within 8 pt of the selection clears it, so the next stroke is a drawing, not an edit.

### Selecting with taps

A tap on an element reaches `AppModel.targetTapped(_:at:)` from `ElementTargets`, the invisible hit areas `SelectionLayer` builds from `TreeTargets` in Select. A tap on empty canvas reaches `canvasTapped(at:)` from the `InkCanvas` tap recogniser. Both end in `AppModel.pick(_:)`. [`AppModel.swift`](https://github.com/AngKS/Layer/blob/main/Layer/App/AppModel.swift) applies these rules:

- A tap adds a thing to the selection. A tap on a selected thing takes it out (`selection(afterTapOn:from:)`).
- A tap on a member of a container picks the outermost container you haven't gone into (`DesignStore.pickTarget(for:entered:)` in [`Groups.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Model/Groups.swift)).
- A second tap on the same thing within 350 ms (`doubleTapInterval`), pressed for at most 750 ms (`longestTap`), is a double-tap. It is read against the selection from before the first tap and goes one level in (`nextLevel(in:towards:)`). The first tap acts at once, so single taps never wait.
- A tap on empty canvas clears the selection, unless it lands within 8 pt of a selected thing's outline (`nearMiss`). Drawings don't count for the near miss.
- A tap on a screen's empty area clears the selection when something is selected, and selects the screen when nothing is.

`CanvasSelection` is `.element`, `.screen` or `.several(Set)`. Each change made by a tap bumps `tapSelectionChanges`, and `SelectionLayer` plays a selection haptic on it.

`hoverTarget(at:)` finds what a tap or a Pencil hover is over. It checks drawing ink first, within 14 pt on the glass, then top-level canvas nodes, then each screen's targets from front to back, then the screen itself or its name label. In Select, Pencil hover outlines that target and highlights its row in the **Layers** panel.

### Selecting several things, three ways

You can build a multi-selection three ways:

1. **The palette's lasso.** With PencilKit's lasso in hand, `LassoGestureRecognizer` draws the loop. Every other recogniser on the canvases waits for it to fail, PencilKit's own lasso included. On lift, `select(enclosedBy:)` calls `DesignStore.things(enclosedBy:)` in [`Enclosure.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Model/Enclosure.swift). A thing is picked when at least half of it is inside the loop (`Enclosure.share`, 0.5), a drawing by its ink and not its box. A screen needs 90% (`screenShare`). Locked and hidden things are left out, and containers are picked whole.
2. **A box from a resting finger.** A finger held still for 0.4 s and then dragged more than 8 pt pulls out a box (`box`, a `UILongPressGestureRecognizer`). `boxDragged(from:to:)` replaces the selection as the box grows.
3. **Hold and tap.** `RestingFingerDetector` on the window tracks fingers that haven't moved more than 14 pt. When you tap with a finger resting, `pick(_:)` adds the tapped thing to whatever the resting finger holds.

[`SeveralThings.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Model/SeveralThings.swift) moves, aligns, distributes, duplicates, locks and deletes a multi-selection as one undo step.

### Moving, snapping and spacing guides

`CanvasDrags` in [`SelectionLayer.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/SelectionLayer.swift) owns every drag. A drag starts after 3 pt. Its rule depends on the board menu's Canvas tab:

- With **Snap to Grid** on, the element's corner snaps to the grid spacing.
- With **Smart Guides** on, `ElementLayout.snapped(_:to:in:threshold:)` snaps any edge or centre to the edges and centres of the other elements and the screen. The threshold is 6 points on the glass at any zoom. `SnapGuidesOverlay` draws the matched lines dashed. Screens snap to each other within 8 points.
- With **Show Spacing** on (the default), `SpacingOverlay` labels the gap from a dragged element to its nearest neighbour or the screen edge on each side, from `SpacingGuides.measure(_:among:in:)`. It marks the element as centred when it is within 1 pt of the screen's middle.

Guides use the upright box around a turned element, not its slanted edges. A child of a row, column or grid is lifted instead of placed. `LayoutDrag` draws the lifted copy and a 2 pt insertion line where it would land.

### Rotation

A node's angle is `rotation: Double?` on `LayerNode`, in degrees clockwise about the frame's centre, with nil meaning upright. `Rotation.normalized` keeps it in 0..<360. The frame stays the upright box. `TurnedRect` ([`TurnedRect.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Model/TurnedRect.swift)) pairs the frame with the angle for hit tests, corners and the upright bounds. Views draw a turned node as `.frame`, then `.rotationEffect`, then `.offset`, so it turns about its own centre.

You can turn a selection three ways:

- **The knob.** [`RotateKnob`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/RotateKnob.swift) is a 13 pt circle in a 44 pt target (`knobTarget`) on a 28 pt stem (`knobStem`) below the selection's bottom edge, in the selection's own axes. Dragging it calls `beginTurn()`, then `turnSelection(by:snaps:)` on each move, then `endTurn()`. A capsule beside the knob reads the angle. A double-tap on the knob stands the selection upright.
- **A two-finger twist.** [`TwistGestureRecognizer`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/TwistGestureRecognizer.swift) sits on the window, and both canvases' pan and pinch recognisers wait for it to fail. `TwistTracker` needs the first finger on the selection's outline (plus 8 pt) and the second within 0.25 s, also on it. `TwistClassifier.decide(from:to:)` calls it a twist when the fingers turn 8° before their spread changes 8% and before their midpoint travels the larger of 12 pt or 12% of the spread. Otherwise the canvas pans or zooms as usual. A twist can take over a drag already under way, and the undo step is then named "Move and Rotate".
- **The Rotation field** in the **Format** panel. It is a `NumberField` from 0 to 360 that wraps round, at 2 pt of finger per degree or one degree of Pencil barrel per degree, with a tick every 15°.

The knob and the twist snap. `Rotation.snapped` pulls the angle to the nearest multiple of 45° when it is within 4°. `snappedTurn` then changes, and `SelectionLayer` plays an alignment haptic. Grabbing an element that already sits on a 45° mark plays nothing.

Several things turn as one rigid piece. `TurnSession.form(for:in:)` in [`TurnSession.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Model/TurnSession.swift) records the pivot (the centre of the selection's outline) and each member's base pose when the selection forms. Every turn is computed from those bases plus the total turn so far, never from the last rounded result. Locked members stay put. `AppModel` keeps the formed session per selection and `DesignStore.contentVersion`, so reading the outline costs nothing between changes. Each knob drag and each twist is one undo step named "Rotate".

Screens never turn. A selection that holds a screen shows no knob and ignores the twist.

### Groups and layer order

A group is a container node in the design's tree: a `LayerNode` of kind `.group` or `.card` that holds its children. The **Group** button in the popover offers the shapes in `GroupShape`: Group, Row, Column, Grid and Card. `DesignStore.group(_:as:)` in [`GroupAs.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Model/GroupAs.swift) wraps the members and lays a row, column or grid out in reading order. Its limits come from `groupable(_:minimum:refusingAllOfAFreeGroup:)` in `Groups.swift`:

- Members must share one parent. Drawings and locked things are left out.
- Group needs two members, and Card needs one.
- Grouping every member of an existing free group is refused, since it would only rebuild the same group.
- The tree may not pass 32 levels or 5,000 nodes (`TreeRules`).

`ungroup(_:)` unwraps a container and selects its members. `resizeGroup(_:to:from:)` scales the children from the box. Kinds with a fixed height keep it, and no child shrinks below its kind's minimum size.

[`LayerOrder.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Model/LayerOrder.swift) holds **Bring to Front**, **Bring Forward**, **Send Backward** and **Send to Back** (`arrange(_:_:)`). Several things move as one block and keep their own order. Drawings and locked things never move. Inside a row, column or grid, order is the layout's order, so arranging is refused there.

### The Layers panel

[`LayersPanel`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/LayersPanel.swift) has a **Layers** tab and a **Code** tab. `LayersList` shows each screen's heading row, then its rows from `LayerRows.lines(on:in:index:open:)` in [`LayerRows.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Model/LayerRows.swift). Rows run topmost first, except in rows, columns and grids, which list their children in layout order. A container's row has a disclosure arrow, and its children are indented below it. The open canvas has its own section, with drawings under a **Drawings** heading that can't be dragged.

Rows reorder with SwiftUI's iPadOS 27 API: each list is `.reorderable(collectionID:)` inside one `.reorderContainer(for:in:)`. A drop between rows of another list moves the row into or out of a container. A drop on a closed container's row goes through `.dragContainer` and `.dropDestination`, and puts the row at the top of that container (`moveLayerToTop(_:of:)`). `moveLayer(_:to:before:)` refuses a drop on another screen's list, and refuses drawings, locked rows, and a container dropped into itself. VoiceOver gets **Move Up**, **Move Down**, **Move Into** and **Move Out of** actions. A tap on a row follows the canvas rule and adds or removes it (`pickInList(_:)`).

### The Format panel

[`StylePanel`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/StylePanel.swift) is the **Format** panel. It is a 300 pt card at full width and a sheet in narrow windows. It shows one of four views:

- `ElementSettings` for one element: actions, X, Y, W, H, sizing, corner radius, opacity, Rotation, fill, border, shadow, text, and the kind's own properties.
- `ContainerSettings` for a group or card: **Ungroup**, the box's X, Y, W and H, Rotation, and the `LayoutSection`.
- `FrameSettings` for a screen: device, position, scale, and the `LayoutSection` of its root.
- `SeveralSettings` for a multi-selection, titled "N Items": duplicate, lock, arrange, group, align, distribute and the shared styles. Its Rotation field shows the first unlocked member's angle and sets each member's angle about its own centre.

[`PropertyControls`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/PropertyControls.swift) maps each catalogue property type to a control: toggle, percent slider, segmented picker, list, index menu, number, text field, symbol search or items. [`PropertyEditors.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/PropertyEditors.swift) holds the list, number, symbol and item editors. [`LayoutSection`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/LayoutSection.swift) edits a container's stack spacing, alignment and distribution, its grid of 1 to 12 columns, and its padding. `SizingSection` sets width and height sizing for a laid-out child.

Every `NumberField` works the same way. A tap starts typing, and the number applies on Return, on leaving the field, or when the field goes away. A finger held for 0.35 s and dragged sideways scrubs the value at 8 pt per step. With an Apple Pencil Pro, hovering over the field and squeezing brings up the ruler, and rolling the barrel steps it at 10° per step. The `Scrubber` in [`Scrubber.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/Scrubber.swift) runs every ruler in the window.

### The selection popover

[`SelectionActions`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/SelectionActions.swift) floats a bar 16 pt above the selection, measured round the knob too, or below it when there is no room. It moves up out of the keyboard's way and hides while you drag or turn. Its buttons depend on the selection:

- A locked selection shows only **Unlock**.
- A drawing shows a prompt field, **Convert drawing**, **Duplicate**, **Lock**, **Delete** and **Format**.
- Several things show **Group**, **Format**, **Align**, **Duplicate**, **Lock**, **Arrange** and **Delete**.
- One element shows **Format**, **Duplicate**, **Lock**, **Arrange** and **Delete**. It adds **Ungroup** for a container, **Edit text** for text, Image Playground for an image, and **Group** when a shape such as Card is on offer.
- One screen shows the typed change field beside **Format**, **Duplicate**, **Lock** and **Delete**.

The shortcuts are ⌥⌘G for Group, ⌥⇧⌘G for Ungroup, ⌘D for Duplicate, ⌘L for Lock and ⌘⌫ for Delete.

### Typed screen edits

[`ScreenEditField`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/ScreenEditField.swift) is the "Describe a change…" field in a selected screen's popover. It is 96 to 150 pt wide in a narrow window and up to 240 pt otherwise. A tap starts typing. A hold of 0.35 s listens instead, with the Squeeze to Talk bubble at the field, and sends on release. The change goes to the voice agent, scoped to that screen, and lands as one undo step named "Change Screen". Without Apple Intelligence or a hosted model, the field is disabled and says why.

### The zoom ruler

`ZoomControl` in [`StatusChrome.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/StatusChrome.swift) shows the zoom percentage beside undo and redo. A tap opens a popover with 400, 200, 100, 50 and 25%, **Zoom to Fit Content** and **Lock Canvas**. A finger held for 0.35 s and dragged sideways scrubs through the zoom stops in [`ZoomStops.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/ZoomStops.swift): 10, 15, 20, 25, 33, 50, 67, 75, 100, 125, 150, 200, 250, 300 and 400%. Each stop takes 16 pt of finger or 10° of barrel, with a tick. A scrub starts from the stop nearest the current zoom by ratio, and a zoom within 2% of a stop counts as on it. Zooming is not an undo step. VoiceOver steps through the same stops.

### Squeeze routing

SwiftUI calls every visible `.onPencilSqueeze` handler on a squeeze, in no fixed order. Layer therefore shows one handler at a time: `WindowSqueeze` for the window, the panel sheet's own in a narrow window, or `FormSqueeze` in [`FormSqueeze.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/FormSqueeze.swift) while a form with number fields is up. Each handler sits on `Color.black.opacity(0.001)`, because a handler on `Color.clear` gets no squeezes on a device. All of them call [`SqueezeRouter.began(at:azimuth:roll:)`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/SqueezeRouter.swift), which picks one taker:

1. A squeeze that push-to-talk already owns goes to voice.
2. With a ruler up, the squeeze ends the ruler and keeps its value.
3. Over a field or the zoom, the scrubber brings its ruler up.
4. Otherwise, with **Squeeze to Talk** on, voice starts listening.
5. Otherwise nobody takes it. Nobody takes any squeeze while the system's Pencil squeeze is set to Off or a shortcut.

No handler exists while Draw is on, so PencilKit's palette keeps its own squeeze. A squeeze whose end never arrives is dropped after 60 s.

### Narrow, medium and full windows

`TopBar` in [`TopBar.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/TopBar.swift) is a `ViewThatFits`. At full width it shows the title, the tools (**Layers**, **Draw**, **Library** and attachments) and the actions. When those don't fit, the tools fold into one "…" menu and `AppModel.isCompactWidth` turns on. `containerCornerOffset(.leading, sizeToFit:)` keeps the bar clear of the window's controls.

In a compact size class the **Layers** and **Format** panels become sheets, and the PencilKit palette hides while a sheet is up. Below 680 pt of canvas width only one panel stays open at a time. A design opened in a narrow window starts with Draw off. A flick on the pencil bar puts it away (`PaletteFlick`: 50 pt sideways or 40 pt down within 0.6 s). Layer keeps windows at least 360 by 480 pt. The `PaletteToggle` button of the first build is gone. The **Draw** menu item alone now shows and hides the bar (commit [`8aca070`](https://github.com/AngKS/Layer/commit/8aca070)).

### The Library

The **Library** button opens `AssetLibraryView` from [`AssetLibrary.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/AssetLibrary.swift) in a popover with four tabs: Icons, Wireframes, Shapes and Components. A search scores every tab and lists the matches by tab. A tap adds the asset with `AppModel.addAsset(_:)`. A drag drops it where you let go, through `CanvasDrop` in [`CanvasDrop.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/CanvasDrop.swift), which also takes A2UI JSON.

## Why it is built this way

### Apple Pencil draws and a finger selects

On 2026-11-16 the owner tested the first build on an iPad and asked for the Pencil to draw and the finger to select, edit and press buttons, even with the palette up (project notes). Claude built it as `AppModel.fingerDraws`, which turns off at the first Pencil touch, with a manual override (commit [`b24a9f1`](https://github.com/AngKS/Layer/commit/b24a9f1)). Until a Pencil is seen, a finger still draws, so the app works without one. The project notes place the override in the **Format** panel. The code has it in the board menu's Magic Pen tab.

### Controls stay in their corners, even under the palette

The first build lifted the zoom and undo controls above the PencilKit palette. The owner asked for that logic and its "weird margins" to go: the controls sit in their corners with plain margins, and the system palette may cover them (project notes, commit [`b24a9f1`](https://github.com/AngKS/Layer/commit/b24a9f1)). The rotation and groups design docs both list "controls moved around the palette" as an anti-goal (design docs, 2026-11-18).

### Every chrome change is checked at three window widths

On 2026-11-16 the owner shrank the window to about 374 pt and found the interface "very messy and not optimised", because UI work had only been checked full screen (project notes). The owner then asked for the tools to fold into one "…" menu and the zoom and undo controls to merge. Claude recorded its reading of the request as a standing rule: check every chrome change at about 375 pt, 675 pt and full screen. Experiments showed PencilKit's palette style can't be chosen: a compact window always gets the fixed bar. The flick and the **Draw** menu item exist for that reason (commits [`8aca070`](https://github.com/AngKS/Layer/commit/8aca070) and [`cfbe3f5`](https://github.com/AngKS/Layer/commit/cfbe3f5)).

### Guides and distance labels follow the reference video

The owner asked for Layer to recreate a reference demo video "exactly as shown" (project notes). The written spec said "no alignment guides", but the video shows distance labels to neighbours and a dashed centre guide during a drag. The video won, so Smart Guides and Show Spacing exist and Show Spacing is on by default.

### The lasso, a resting finger and hold-and-tap all select several things

On 2026-11-17 the owner asked for multi-object selection "with the lasso select pen from the default pencilkit palette" (project notes). Claude added the resting-finger box and hold-and-tap, Freeform's touch gestures, so a finger can do it without the Pencil (commit [`81796b8`](https://github.com/AngKS/Layer/commit/81796b8)). Claude also chose that the lasso replaces PencilKit's own. It picks whole drawings, never single strokes, and PencilKit's lasso menu is gone. A thing counts when half of it is inside the loop, and a screen at 90%. These were Claude's calls, listed for the owner's review, and the record shows no correction. The lasso, hold-and-tap and the palette's undo have never been checked with a real Pencil: XCUITest can't draw a loop or rest one finger while tapping (project notes).

### A tap adds to the selection, and only empty canvas clears it

The owner asked on 2026-11-18 to "select an element, then select another and another", to "only deselect all if canvas was touched", and for a second tap on a selected element to deselect it (groups design doc, 2026-11-18). Claude added two guards that the owner accepted. A tap within 8 pt of a selected outline is ignored, so a near miss can't wipe a three-thing selection. The first tap of a double-tap acts at once, and the second is read against the selection from before the first, so single taps never wait. The double-tap window was later matched to UIKit's own 0.35 s, timed from the first tap lifting, after the grouping UI test's presses landed 290 to 330 ms apart (commits [`ae471d7`](https://github.com/AngKS/Layer/commit/ae471d7) and [`bd7077d`](https://github.com/AngKS/Layer/commit/bd7077d)).

### A double-tap goes into a group, because a second tap deselects

Tap-to-add uses up "tap again" for removing a thing, so it can't also mean "go inside". Claude proposed a double-tap, or a row in the **Layers** panel, and the owner accepted it (groups design doc, 2026-11-18). A tap on a member picks its outermost group. Hover outlines what a tap would pick, so hover and tap agree (ruling C, rulings of 2026-11-23).

### Turning has three ways in, and two fingers turn before they pinch

The owner asked for object rotation first in the editing round and chose all three ways: "both, handle plus twist plus the field" (rotation design doc, 2026-11-18). For two fingers on a selected object the owner chose "turn first": a turn before a pinch rotates the object, and a pinch first zooms the canvas. Claude set the thresholds at 8° of turn before an 8% change of spread, with 45° snaps within 4° and a haptic, all marked for tuning on the iPad. A later fix made two fingers moving together pan the canvas instead of twisting (commits [`2c6d2e8`](https://github.com/AngKS/Layer/commit/2c6d2e8) and [`8fa1d64`](https://github.com/AngKS/Layer/commit/8fa1d64)). Another stopped two fingers on the **Format** sheet from turning the selection under it (commit [`da4f1e5`](https://github.com/AngKS/Layer/commit/da4f1e5)).

### An angle per node, with the upright frame kept

Claude weighed three ways to store a turn (rotation design doc, 2026-11-18). A full transform per element (B) would allow skew and flips, but every reader of X, Y, W and H would have to unpick a matrix, and SwiftUI has no matrix to export. Folding the turn into the frame (C) loses the real width and height. Claude chose A: an angle beside the upright frame. A matches SwiftUI's `rotationEffect`, Figma and tldraw, and keeps code export and alignment reading the same simple frame. The owner approved the doc ("rotatoin lgtm", project notes).

### Several things turn about a pivot fixed when the selection forms

tldraw, Figma and Excalidraw drift when you turn several things and turn them back, because they recompute the pivot on each gesture (rotation design doc, 2026-11-18). Claude fixed the pivot when the selection forms and computes each turn from the members' starting poses. Turning back then lands everything exactly where it started, even though positions are rounded to whole points. The owner saw the call and did not correct it. A later performance review found the outline rebuilt the whole `TurnSession` on every read, 3 to 5 times per pan frame with a group selected. Claude's fix keeps it per selection and design version (performance review, 2026-11-23, commit [`592da8d`](https://github.com/AngKS/Layer/commit/592da8d)).

### Drawings stay on top of every element

PencilKit draws all unlocked ink in one view, above the element layers. Interleaving drawings with elements would mean splitting that view. On 2026-11-18 the owner chose to keep drawings on top: "drawings are option 1 stays on top" (project notes). Layer order covers everything else, the **Layers** panel lists drawings in their own section, and arranging leaves drawings alone (ruling E, rulings of 2026-11-23).

### Groups became containers in the tree

The groups design of 2026-11-18 stored a group as an item in the one flat list, with members pointing at it. The owner chose that approach ("sounds good lets do A"), and it shipped in build 0.2.0 (5) (merge [`100e54c`](https://github.com/AngKS/Layer/commit/100e54c)). On 2026-11-23 the owner chose to rebuild Layer around a nested `LayerNode` tree ("go with B"), against Claude's recommendation to grow the flat groups instead (project notes). Groups became containers that hold their children, and the code that kept flat groups sound went away. Containers can now lay out as rows, columns, grids or overlays, so the **Group** menu offers Row, Column, Grid and Card (commit [`00b1f7c`](https://github.com/AngKS/Layer/commit/00b1f7c)). Arranging is refused inside a row, column or grid (`isOrderedByItsLayout` in `LayerOrder.swift`). The likely reason, an inference, is that order there is the layout's order. The record does not say who decided it.

### The Layers panel uses SwiftUI's own reordering, tried in a spike first

The owner asked for "proper layering and groupings in the layout section" and chose SwiftUI's iPadOS 27 `reorderable` over a UIKit collection view ("and A", groups design doc, 2026-11-18). A throwaway spike tested it first. Reordering within a list and between lists worked, and a quick swipe still scrolled. A drop on a group's header row worked only with `.dragContainer` and `.dropDestination` added. The panel uses that wiring. The spike did not test a real finger or the system's hold threshold, and the record holds no device result for panel dragging.

### The zoom control became a ruler

The owner asked to remove the zoom's minus and plus buttons and give the zoom "the same ruler treatment as the numerical values" in the **Format** panel, plus the Pencil Pro squeeze and roll, with a tap still opening the zoom menu (zoom ruler design doc, 2026-11-18). Claude chose zoom stops instead of single percents, from research advice that equal finger travel should feel equally dense at any zoom. The plan was to try a Menu with a hold gesture, with a Button and popover as the fallback if the two couldn't coexist (ruling Z3, rulings of 2026-11-23). The code uses the fallback.

### One squeeze handler for the window

SwiftUI fires every visible `.onPencilSqueeze` in no fixed order, so separate handlers for the canvas, the **Format** panel and the zoom could both act on one squeeze. Claude ruled for one router that decides who gets each squeeze (ruling Z1, rulings of 2026-11-23). On 2026-11-22 the owner added the **Squeeze to Talk** setting, on by default, and chose that turning it off stops every squeeze from listening (project notes). Squeezing over a field or the zoom still scrubs. Claude also ruled that the system's Squeeze Off setting keeps rulers away, as Apple's guidance asks (ruling M5, rulings of 2026-11-23).

### Format fields apply a typed number when typing ends

Before build 0.2.0 (5) a typed number applied on every keystroke. Typing 400 into a group's width shrank the group to its minimum on the way. Each keystroke also autosaved and redrew the panel, and in a UI test the panel closed mid-typing (rulings of 2026-11-23). Claude ruled for applying on Return or on leaving the field, as Keynote and Freeform do. Scrubbing still updates live (commit [`fab8247`](https://github.com/AngKS/Layer/commit/fab8247)).

### Typed edits change one screen, and a hold speaks

The owner asked for a text field in a screen's edit menu for "typed generative edits for the screen and all the elements in it", where "press and holding the textfield will trigger voice mode instead" (zoom ruler design doc, 2026-11-18). Claude scoped the agent to that screen, made each change one undo step, and reused push-to-talk's 0.35 s hold threshold. A scoped change never moves your selection (ruling I1, rulings of 2026-11-23). Claude also made the field 96 to 240 pt wide after a fixed 150 pt field overflowed a 381 pt window (rulings of 2026-11-23).

## Known limits and open questions

These were open on 2026-12-06:

- **The touch feel is unchecked on a device.** Device checklists exist for rotation (2026-11-22), groups, and the zoom ruler (2026-11-23). Build 0.2.0 (5) went onto the owner's iPad on 2026-11-23, but the record holds no results. The semantic tree then rebuilt selection, rotation and groups, and the project notes say that build was not on the iPad as of 2026-11-25.
- **Some gestures have no end-to-end test.** Unit tests cover the twist classifier on synthetic touch tracks and the lasso's geometry. No automated test makes a real twist, a snap haptic, a squeeze and roll, a lasso loop, or hold-and-tap, because XCUITest can't.
- **A pan or pinch that starts on the selection can wait** up to 0.25 s or 10 pt while the twist decides (performance review, 2026-11-23). Not measured on a device.
- **Drawings can't sit between elements.** Unlocked ink always draws on top.
- **Several selected things have no resize handles,** and a field shows the first member's value with no mixed state.
- **Guides ignore slanted edges.** A turned element snaps and aligns by its upright box.
- **No flips or skew.**
- **A Pencil squeeze over a Format field does not scrub while Draw is on** (ruling Z4). A very fast squeeze after hovering a field may be missed (ruling Z2).
- **Planned performance work is still open in the code.** `SelectionLayer` reads the whole viewport, so it redraws on every pan frame. The **Layers** panel builds its branches as `AnyView`. The ruler's glass effect and the panels' shadows are unmeasured (performance review, 2026-11-23).
- **Typed edits are for screens only,** not elements or the open canvas.

## Sources

The design docs, plans and benchmarks below were deleted from the repository on 2026-12-06. The links open each one at the last commit that had it. "Project notes" are the notes Claude kept between sessions, which are not in the repository.

- [Rotation design doc, 2026-11-18](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-18-rotation-design.md)
- [Rotation plan, 2026-11-18](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-18-rotation.md)
- [Groups and layers design doc, 2026-11-18](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-18-groups-layers-design.md)
- [Groups and layers plan, 2026-11-18](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-18-groups-layers.md)
- [Zoom ruler and screen edits design doc, 2026-11-18](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-18-zoom-ruler-screen-edits-design.md)
- [Zoom ruler and screen edits plan, 2026-11-22](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-22-zoom-ruler-screen-edits.md)
- [Groups, zoom and performance rulings, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-groups-zoom-perf-rulings.md)
- [Performance review benchmark, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/benchmark.md)
- [Performance review of the code, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/code-review.md)
- [Performance review fixes, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/fixes.md)
