The Magic Pen is the PencilKit tool that turns rough wireframe strokes into real elements: a squiggle near the top of a screen becomes a title, a box with an X becomes an image, a tall box on the open canvas becomes a new screen. This page is for engineers who work on sketch recognition. It walks a sketch from the pen lifting to a node in the design's tree, then explains why each stage is built the way it is.

![The Magic Pen, from a sketched screen to a converted design](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/magic-pen.gif)

The same video as an [MP4 file](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/magic-pen.mp4).

## How it works

### The Magic Pen draws on its own canvas

The Magic Pen is the first item in the PencilKit palette, built by `MagicPen.paletteItems()` in [Layer/Canvas/MagicPen.swift](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/MagicPen.swift). The ordinary pens, the eraser, the lasso and the ruler follow it.

[Layer/Canvas/InkCanvas.swift](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/InkCanvas.swift) stacks two `PKCanvasView`s in one container:

- `documentCanvas` holds the design's own ink, which is saved and undoable.
- `sketchCanvas` is a `SketchCanvasView`, whose `undoManager` is always `nil`. It draws in a 2 pt monoline and only takes touches while the Magic Pen is selected.

Each change to `sketchCanvas` reaches `AppModel.sketchChanged(_:)` as a list of `SketchStroke`s, with points sampled every 3 pt along each stroke.

### A sketch converts when the pen rests

`AppModel.scheduleConversion()` in [Layer/App/AppModel.swift](https://github.com/AngKS/Layer/blob/main/Layer/App/AppModel.swift) starts a 900 ms timer whenever the pen lifts. Putting the pen down again cancels it. When the timer fires, `convertNow()` reads every group of strokes not yet in flight. The **Convert After a Pause** toggle in the **Magic Pen** tab turns the timer off, and it is on by default.

Three other paths convert without waiting:

- The Siri action **Convert Sketches** calls `convertNow()`. So does the Sketch action with **Convert Now** set ([Layer/Intents/CanvasIntents.swift](https://github.com/AngKS/Layer/blob/main/Layer/Intents/CanvasIntents.swift)). The Sketch action takes strokes written in the small `StrokeScript` language: `box`, `pill`, `circle`, `wave`, `cross`, `tick`, `scribble` and raw points.
- **Convert drawing** in the selection popover reads a selected ordinary drawing with a typed prompt ("What should this be?") through `convertSelection(prompt:)`.
- The debug demo script, `Layer/Debug/DemoScript.swift`, calls `convertNow()` after each step it draws.

### Stroke analysis turns ink into one of six forms

[Layer/Sketch/SketchAnalyzer.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/SketchAnalyzer.swift) does the geometry.

1. `SketchAnalyzer.cluster(_:reach:)` merges strokes whose bounds come within 14 pt of each other, measured as you see them on the display. Each cluster is one sketch.
2. `SketchAnalyzer.observe(_:)` drops anything under 16 pt and reduces the rest to a `SketchObservation.Form`:
	- `enclosure(roundness:inner:)`, a closed outline. Ink must cover at least 85% of 24 angular sectors. `roundness` comes from how far the outline cuts each corner. `inner` is `none`, `cross`, `tick`, `dot` or `other`, and `innerBounds` records where the inner marks sit.
	- `wave(humps:)`, a squiggle at least 1.5 times wider than tall with three or more vertical turns.
	- `stackedLines(count:)`, two or more sideways strokes on separate rows.
	- `line`, one stroke at least 4 times wider than tall whose chord is at least 92% of its length.
	- `scratch(passes:)`, three or more horizontal reversals.
	- `scribble`, anything else.

Two helpers add evidence the shapes alone miss:

- [GlyphMatcher.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/GlyphMatcher.swift) is a $P point-cloud recognizer. It resamples to 32 points and matches against templates in `Layer/Resources/GlyphTemplates.json` (circle, square, tick, cross, dot and plus). Confidence is `1 - distance / 0.6`.
- [HandwritingRecognizer.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/HandwritingRecognizer.swift) wraps PencilKit's `PKStrokeRecognizer`. `SketchEngine` calls it only when `mightBeHandwriting` is true: a wave, a scribble, or an outline with unclassified marks inside. A word it reads becomes the element's text, so "Sign in" written in a box labels the button.

### Rules score every reading

`SketchRequest.scoredReadings` in [Layer/Sketch/ComponentRule.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/ComponentRule.swift) gives each possible reading a score from 0 to 1. The cutoffs live in `SketchConventions` in [SketchInterpreter.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/SketchInterpreter.swift). Smooth gates (`smoothGate`, `smoothRange`) replace hard `if`s, so a shape far from every cutoff scores near 1 and a shape on a cutoff scores near a coin flip.

On a screen, in iPhone points of 393 by 852:

- A scratch is always `scratchOut`, at 1.
- An outline at least 7 times wider than tall and at most 28 pt high is a progress bar.
- An outline narrower than 30% of the screen goes to `smallControlScoredReadings`, which weighs checkbox, radio button, avatar, toggle, image and text field. A radio button must be under `radioFraction` 0.085 of the width, about 33 pt. A tiny control is under 0.12, about 47 pt.
- A larger outline with an X is an image. Otherwise its aspect ratio and roundness split it between image, button and text field, around a wide ratio of 1.8 and a pill roundness of 0.55.
- A larger outline drawn round things already on the screen also reads as a card. Two or more things at least 90% inside score the card 0.95 and halve the other readings. One thing inside scores it 0.6.
- Stacked lines are body text and a straight line is a divider.
- A squiggle up to about 45% of the width leans title, but much less so when the screen already has a title (times 0.15) or when it sits below 40% of the screen's height (times 0.5).
- A broken small outline that reads as a squiggle can still score as a small control when `GlyphMatcher` sees a circle or a square with confidence over 0.5.

On the open canvas the readings are simpler:

- A tall empty outline at least 160 pt high becomes a new screen.
- An outline whose shorter side is at least 60 pt becomes a sticky note. You draw one beside a screen to leave a note on it.
- A wave or stacked lines at least 40 pt wide, or any handwriting, becomes text.

`RuleInterpreter.reading(for:)` in [RuleInterpreter.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/RuleInterpreter.swift) takes the top score. `RuleInterpreter.isCloseCall(_:)` flags a sketch on a screen when the winner scores under 0.65 (`closeCallConfidence`) or the top two sit within 0.15 (`closeCallMargin`).

### SketchEngine decides who reads it

`SketchEngine.outcome(for:)` in [Layer/Sketch/SketchEngine.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/SketchEngine.swift) runs in this order:

1. A request with a typed prompt goes to `readAsked`. A kind named in the prompt ("a button saying Sign up") wins outright. Otherwise the provider chooses from a longer list of options, and the rules are the fallback.
2. Handwriting is read when the form might be words.
3. The rules read the sketch and decide whether it is a close call.
4. A clear sketch settles on the rules' reading. So does a close call when the provider isn't ready, is resting, or the iPad is in Low Power Mode or thermally serious (`isConserving`).
5. Otherwise the provider's interpreter gets `decide(_:)` with a 4-second limit (`readLimit`). Its answer counts only if it is one of the rules' candidates. A timeout, an error or an impossible answer falls back to the rules.
6. Two failures in a row rest the provider for 120 seconds (`failuresBeforeResting`, `rest`). When a provider is chosen, `checkThatProviderAnswers()` asks it for a board title within 6 seconds, and a silent provider rests at once.

The result is a `SketchOutcome`: the reading, a runner-up for close calls, the reading log's entry id, any recognised text, the reading's score, and who decided (`rules`, `handwriting`, `model` or `asked`).

### The interpreters

Every reader conforms to the `SketchInterpreter` protocol: `read(_:)`, `decide(_:)` and `suggestTitle(for:)`. A `SketchProvider` names one and reports its readiness.

- `AppleIntelligenceInterpreter` ([AppleIntelligenceInterpreter.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/AppleIntelligenceInterpreter.swift)) uses the on-device Foundation Models session with greedy sampling and at most 20 response tokens. The prompt is `SketchPrompt.describe(_:)`, a plain-words description of the shape, its place on the screen and what is already there, plus the rules' ranked scores. The answer must fit a `DynamicGenerationSchema` built per call, whose `chosen` and optional `runnerUp` may only name this sketch's candidates.
- `HostedSketchInterpreter` ([HostedSketchInterpreter.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/HostedSketchInterpreter.swift)) sends the same prompt and schema to Anthropic, OpenAI or LM Studio. `SketchProvider.hosted(_:model:)` in `Layer/Providers/ModelChoice.swift` builds it from the design's model choice. It asks Anthropic and OpenAI for temperature 0 and LM Studio for none.

The instructions both send come from `SketchPrompt.instructions`. Their "What designers usually mean" lines are each kind's `sketchHint` in the component catalogue (`Layer/Components/Kinds/*.swift`), for example the radio button's "a tiny circle, under about 33 points across, often with a dot in it".

### A reading lands in the tree

`AppModel.convert(_:zoom:drawing:prompt:)` turns the outcome into a change, as one undo step.

- **On a screen.** `DesignStore.addSketched` calls `SketchedNode.make`, which asks `SketchLanding.of` ([Layer/Tree/SketchLanding.swift](https://github.com/AngKS/Layer/blob/main/Layer/Tree/SketchLanding.swift)) where the sketch goes. It picks the topmost screen under the sketch's centre, then the deepest visible, unlocked container whose shape holds the centre, within the tree's depth limit of 32. In a free container, `ElementLayout.sketched` places the node: the kind's standard size, two half-width columns, text after a neighbour in the same row, and gaps snapped to the design's rhythm. In a row, column or grid it takes the slot nearest where it was drawn. A card takes the siblings it encloses.
- **What the node remembers.** Every sketched node carries a `LayerNode.SketchIntent`, built in [SketchIntent+Making.swift](https://github.com/AngKS/Layer/blob/main/Layer/Tree/SketchIntent%2BMaking.swift): its drawn box (`originalBounds`), that box relative to the screen (`normalizedBounds`), the score, who decided, and a placement intent. The placement intent is the first match of proportional (at least 90% of the content width), centred (centre within 6% of the width of the middle), leading, trailing or fixed. Device changes use it to keep a sketch where you meant it.
- **Marks inside.** `adoptMarks(of:)` reads a toggle's knob side as on or off, a checkbox's tick as checked, and a progress bar's shading as its value in steps of 0.05.
- **Off a screen.** A screen reading calls `DesignStore.addScreen(from:)` with the board's sketch device. A sticky note or text goes through `placeLoose`.

### The structure pass groups what you drew

When the last conversion in flight commits, `endSketchBatch()` runs `structurePass(over:)` in [Layer/App/AppModel+Structure.swift](https://github.com/AngKS/Layer/blob/main/Layer/App/AppModel%2BStructure.swift). It calls `StructureInference.infer` ([Layer/Tree/StructureInference.swift](https://github.com/AngKS/Layer/blob/main/Layer/Tree/StructureInference.swift)) on each free container that received new nodes, looking only near the new nodes.

The thresholds are in [StructureConventions.swift](https://github.com/AngKS/Layer/blob/main/Layer/Tree/StructureConventions.swift):

- **A row** is two or more siblings whose centres share a line within 6 pt, or whose tops or bottoms align within 4 pt, with heights within 2 times of each other and gaps of at most 32 pt.
- **A column** is three or more siblings sharing a leading, centre or trailing edge within 4 pt, with gaps that vary by 4 pt or less.
- **A grid** is at least 2 rows and 2 columns, edges within 4 pt, cell sizes within 20%.

Confidence is alignment times gap regularity times size similarity, each factor clamped between 0.5 and 1. `StructureInference.decide` then chooses:

- At 0.8 or more, when no node moves more than 8 pt with the rhythm's spacing, it applies the structure inside the conversion's undo step.
- At 0.8 or more, when only the exact median gap keeps moves within 8 pt, it applies the structure with that gap.
- From 0.5, or when something would move further, it offers the structure in a pill ("Make a row?") for 8 seconds.
- Below 0.5 it does nothing.

The pass never touches locked, hidden or turned nodes, containers you made, or anything you declined. Dismissing the pill, ungrouping a structure the pass made, or moving a node out of one sets `SketchIntent.structureDeclined`.

### Did you mean

When a close call lands on a screen as a different kind from its runner-up, `AppModel.offer(_:)` shows the `SuggestionPill` ([Layer/Chrome/SuggestionPill.swift](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/SuggestionPill.swift)) under the new element: "Did you mean **Text Field**?". It lasts 8 seconds (`suggestionLifetime`). Tapping it calls `DesignStore.changeKind`, which lays the node out again from its remembered `originalBounds` as the other kind, sets `decidedBy` to `asked`, and records the correction in the reading log. The runner-up is the model's `runnerUp` when it names a candidate, otherwise the rules' next best. The pill works with no model at all. Only one pill shows at a time, and a structure offer waits for "Did you mean" to go.

### The conversion effects

While a sketch is read, `RetraceView` in [Layer/Canvas/CanvasEffects.swift](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/CanvasEffects.swift) re-traces its strokes in the terracotta accent (`Theme.accent`, `#CD6C57`) with a blurred glow and a turning sparkle, over 0.65 seconds. A sketch on a screen that isn't an outline also draws a glowing band across the screen at the sketch's height. `EdgeGlow` lights the canvas edge while any re-trace is running. `convert` holds each reading for at least 750 ms, so the re-trace plays out even when the rules answer in microseconds. The element then appears with a 0.45-second animation.

A group that reads as nothing is rejected. After 4 seconds (longer, up to 30, while the pen is down) `dissolve` removes it, and `GhostView` fades its ink out over 0.6 seconds.

### Scratching out deletes nothing

A zigzag still reads as `scratchOut` with a score of 1, so it is never mistaken for a title or body. Since 2026-11-18 it deletes nothing. The strokes are rejected like any unread group and dissolve after 4 seconds.

### The reading log

`SketchReadingLog` in [SketchReadingLog.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/SketchReadingLog.swift) appends every on-screen reading to `Application Support/SketchLog/readings.jsonl`, excluded from backup. An entry holds the strokes, the neighbours' kinds and frames, the ranked candidates and scores, the choice, whether it escalated and who decided. Deleting the element within 20 seconds sets `correctedAfter`. Taking "Did you mean" sets `correctedTo`. `exportAsFixtures(to:)` writes entries in the benchmark corpus's JSON shape, labelled with the correction or `unknown`.

### The flow at a glance

```mermaid
flowchart LR
	A[Pen rests 900 ms] --> B[Group and observe strokes]
	B --> C[Rules score each reading]
	C --> D{Close call?}
	D -- yes --> E[Model picks among candidates in 4 s]
	D -- no --> F[Node lands in the tree]
	E --> F
	F --> G[Structure pass finds rows and grids]
	F --> H[Did you mean pill]
```

## Why it is built this way

### The Magic Pen has its own canvas with no undo manager

A converted sketch disappears from the canvas. If Magic Pen strokes shared the document's `PKCanvasView`, each one would leave an entry in PencilKit's undo history that points at ink no longer there. An earlier idea of sharing one canvas was rejected for that reason (project notes, 2026-11-16). The note records the choice but not who made it. The cost is a second canvas that `InkCanvas` keeps at the same zoom and offset as the first.

### Rules settle clear sketches, the model only close calls

The owner's goal on 2026-11-16 was Apple Intelligence first, with hosted models later (project notes). Claude measured the on-device model on that day. As the only reader of described sketches it got 6 of 11 ambiguous shapes right, against 11 of 11 for fixed geometric rules. Attaching the sketch as an image added about 0.4 seconds and did not help. On close calls, where context should decide, it picked the likely meaning 7 of 10 times against 5 of 10 for thresholds. So `SketchEngine` lets the rules settle clear sketches and asks a provider only for close calls. The rules cost microseconds (p50 0.0019 ms and p95 0.0147 ms over the corpus, benchmark [`semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md)), so a clear sketch never waits on a model. Claude's note adds that a hosted vision model might warrant a call on every sketch, a one-line change in `SketchEngine`, but nobody has measured one.

The numbers on this page come from 156 synthetic fixtures in `LayerTests/Fixtures`: 16 labels drawn clean, jittered and noisy, plus deliberately confusable pairs. `SketchBenchmarkTests` reads them in the simulator. Apple Intelligence calls fail in the simulator, so the model's numbers come from a macOS build of the sketch sources in `Tools/SketchBenchmarkHarness`, whose `run.sh` also generates the fixtures and the glyph templates (benchmark [`baseline.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/baseline.md)).

### Every reading is scored, and two signals mark a close call

Before 2026-11-17 the rules picked the first match in a hand-ordered `switch`, and a separate hand-written `isCloseCall` decided escalation. The baseline benchmark found that small controls never escalated, because their branch always returned one candidate (benchmark [`baseline.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/baseline.md)). Claude replaced both with one scored table, `ComponentRule`, centred on the same cutoffs (commit [`243c6e2`](https://github.com/AngKS/Layer/commit/243c6e2)). A sketch escalates when the winner scores under 0.65 or the top two sit within 0.15. The 0.65 bound came from a patent cited in Claude's research report, and the 0.15 margin from Claude's expansion notes (`magic-pen-expansion.md`, section 3E).

The first result was worse: top-1 accuracy fell from 86.5% to 84.6% for the rules (benchmark [`stage0-1.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage0-1.md)). Claude kept the table as the base for later stages and traced the loss. The radio cutoff of 0.08 sat inside the range of drawn radio buttons once pen width was counted. The model was also never told a shape's size. Moving the cutoff to 0.085 and describing small outlines as "about N points across" gave 87.8% for the rules and 89.1% with the model, against the baseline's 86.5% and 88.5% (benchmark [`stage1-radio-fix.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage1-radio-fix.md), commit [`e219122`](https://github.com/AngKS/Layer/commit/e219122)). Adding sizes to wide boxes made button versus text field worse, so wide boxes still get no number.

### The model chooses only among the rules' candidates

Once scoring sent it small controls too, the model, still given a description and an open choice, was right on only 42.1% of escalated cases, against 78.9% before. Its fixes and its mistakes cancelled out (benchmark [`stage0-1.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage0-1.md)). Claude turned it into a constrained agent (commit [`3c0da3a`](https://github.com/AngKS/Layer/commit/3c0da3a), benchmark [`stage4-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage4-agent.md)). The model sees the rules' ranked scores and must answer through a per-call schema that lists only this sketch's candidates. That raised its accuracy on escalated cases to 54.5%. Two pieces were built, measured and cut:

- A free-text `reason` field nearly doubled latency (p50 1.78 s) for the same accuracy.
- `SketchContextTool`, which gave the model facts about neighbours, scored lower (85.9% against 87.2%) and ran about 300 ms slower. It was deleted on 2026-11-25 (commit [`e66380a`](https://github.com/AngKS/Layer/commit/e66380a)).

The `runnerUp` field costs about 100 ms and was kept to feed "Did you mean". The owner's instruction for the whole cascade was to keep each stage "if the performance improves" (project notes).

### Glyphs and handwriting are kept, though handwriting is untested

The owner asked for the $P glyph matcher and `PKStrokeRecognizer` (project notes). The glyph matcher rescued jitter-broken radio circles, raising rules-only accuracy from 84.6% to 85.9% at that stage (benchmark [`stage2-glyph-handwriting.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage2-glyph-handwriting.md), commit [`8ee2398`](https://github.com/AngKS/Layer/commit/8ee2398)). The handwriting reader costs under 1.2 ms even when it finds nothing. It recognised nothing on the corpus's synthetic strokes. Constant-speed geometric ink gives it no letters to read, so the result says nothing about real handwriting. It was kept because it causes no regressions and the owner asked for it. `PKStrokeRecognizer` needs iOS 27, and the owner raised the minimum OS to iPadOS 27 the same day (project notes).

### Every sketch hint goes in the instructions

The hints moved into the component catalogue on 2026-11-18. Claude measured two placements: all hints in the instructions, or only the candidates' hints in each message (benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md)). All hints gave 89.1% with the model and 63.2% on escalated cases. Candidate-only hints gave 87.8% and 52.6%. So `.all` is the default, and `LAYER_SKETCH_HINTS=candidates` still selects the other in debug builds.

### LM Studio gets no temperature for sketch reads

When A2UI work started sending temperatures to LM Studio, Claude tested the Magic Pen's own requests on 2026-11-26 (commit [`2dbfa04`](https://github.com/AngKS/Layer/commit/2dbfa04), benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md)). At temperature 0, gemma-4 read one pill-shaped outline with an X as a checkbox 5 times out of 5. With no temperature it read it as an image 4 times out of 5. So LM Studio gets none, and Anthropic and OpenAI still get 0.

### A close call offers its runner-up instead of hiding it

Claude's expansion notes proposed a "Did you mean" pill as the cheapest way to hide most misreads: one tap, undoable (`magic-pen-expansion.md`, section 3G). It shipped on 2026-11-17 (commit [`96ad33f`](https://github.com/AngKS/Layer/commit/96ad33f)). Accepting it is also the log's only true correction signal. Before it existed, a delete within 20 seconds stood in for a correction (commit [`243c6e2`](https://github.com/AngKS/Layer/commit/243c6e2)). On 2026-11-25 the pill started re-laying the node from the sketch it remembers rather than from the pill's own copy (commit [`7ab5472`](https://github.com/AngKS/Layer/commit/7ab5472), plan 5 call 13). The record does not say whether the owner asked for the pill.

### Scratching out stopped deleting

Scratch-out used to delete any unlocked element whose centre it covered, behind a setting that defaulted to on. On 2026-11-18 the owner asked to clean up the board menu. **Convert Sketch Now** and **Discard Sketch** left the **Magic Pen** tab, and scratching out stopped deleting (commit [`83620ab`](https://github.com/AngKS/Layer/commit/83620ab), "As asked"). The scratch reading stays so a zigzag is never read as text. The record does not give the owner's reason beyond the menu clean-up.

### Readings write straight into the tree

The owner chose on 2026-11-23 to rebuild Layer on a nested `LayerNode` tree (GitHub [issue #3](https://github.com/AngKS/Layer/issues/3), project notes). The issue and the design doc both say recognition writes straight into the tree, with no A2UI round trip per stroke, and that model calls happen only for ambiguity. The issue also told the work to preserve the rules-first engine, the 4-second limit and the fallback. The priorities behind the issue put Pencil latency first and recognition accuracy second. The budget for a reading after the pen rests is p95 under 100 ms. After the final performance sweep, the reading with its landing and structure pass measures p95 2.4 ms on a screen of 100 sketched things, and 7.1 ms when the pass must look at the whole screen (benchmark [`semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md)).

### Sketches remember their intent

The issue asked that drawn geometry is never silently overwritten. Each sketched node keeps a `SketchIntent` so device changes, "Did you mean" and the structure pass can go back to what was drawn (design doc, 2026-11-23, section 5). Claude set the placement order (plan 5 call 8): proportional first, because a button drawn between the margins spans 84 to 100% of the content width but only 76 to 90% of the screen. Measured against the screen, almost nothing would count as proportional.

### The structure pass is rules only, with an 8 pt limit

The owner's rule from the issue is to "never destroy the original sketch or rearrange established content". Claude's calls in the design doc, which the owner approved, make the pass deterministic and rules only (design doc My call 6). It applies a structure at confidence 0.8 or more, only when nothing moves more than 8 pt, and offers it between 0.5 and 0.8. No model is used for structure this round, and the pill is the fallback for ambiguity. Plan 5's call 4 picked the confidence formula so that a candidate at the edge of every tolerance scores 0.125 and does nothing. On 32 structure fixtures drawn in the corpus's style, the pass found every structure it should and grouped none of the 8 near misses, with no tuning (benchmark [`semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md)).

### A card is read from what it encloses

Two or more things inside a big outline make a card the likely meaning. One thing inside is as likely a button drawn round its label. Claude set the scores at 0.95 and 0.6 (plan 5 call 6, commit [`418014f`](https://github.com/AngKS/Layer/commit/418014f)). No corpus fixture has anything inside its outline, so no existing reading changed.

### One pill at a time

Two pills over one sketch would cover each other, and what a thing is comes before how it is grouped. Claude ruled that "Did you mean" shows first and a structure offer's 8 seconds start only when it shows (plan 5 call 12).

## Known limits and open questions

The following are open as of 2026-12-06:

- Every accuracy number comes from 156 synthetic fixtures. Real handwriting on an iPad has not been measured.
- `PKStrokeRecognizer` has never been shown to read real handwriting.
- Model latency was measured on a Mac (p50 656 ms, p95 1083 ms). It has not been measured on an iPad. In the simulator, Apple Intelligence calls hang until the 4-second limit.
- Weak pairs, with the model: button versus text field 75%, radio button versus avatar 75%, toggle versus progress bar 50%, image versus text field 50%. A jittered divider reads as body text half the time.
- The model is right on 63% of escalated cases, below the baseline's 79%, although the cases it now sees are harder.
- No hosted model has been run over the corpus.
- Kinds added by the component catalogue, such as the segmented control and the tab bar, can't be sketched. That was Claude's call in that round, and the owner did not object (project notes).
- `SketchRequest.renderImage()` exists, but no interpreter sends the picture.
- Nothing in the app calls `exportAsFixtures`, so logged corrections don't reach the corpus, and the log file has no size cap in the code.
- A learned classifier trained on corrections ("Stage 3") was the next candidate and has not been built.
- Two UI tests that drive the Magic Pen, `testMagicPenSketchesBecomeADesignWithCode` and `testTheReferenceDesignFitsTheCanvas`, fail on main in a fresh simulator, and the cause is not known (project notes).

## Sources

The design docs, plans and benchmarks below were deleted from the repository on 2026-12-06. The links open each one at the last commit that had it. "Project notes" are the notes Claude kept between sessions, which are not in the repository.

- [Semantic tree design doc, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-23-semantic-tree-design.md)
- [Semantic tree plan 5, sketch path](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-23-semantic-tree-5-sketch-path.md)
- [Magic Pen expansion notes](https://github.com/AngKS/Layer/blob/main/docs/magic-pen-expansion.md)
- [Benchmark `baseline.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/baseline.md)
- [Benchmark `screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md)
- [Benchmark `semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md)
- [Benchmark `stage0-1.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage0-1.md)
- [Benchmark `stage1-radio-fix.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage1-radio-fix.md)
- [Benchmark `stage2-glyph-handwriting.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage2-glyph-handwriting.md)
- [Benchmark `stage4-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage4-agent.md)
