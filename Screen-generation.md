Screen generation turns a sentence such as "a coffee checkout" into an editable screen on the canvas. You type it in the Library search, say it in voice mode or with Squeeze to Talk, or hand Siri a written layout with Build Screen. This page follows the words from the prompt to the model, through the outline or A2UI reader, and into the design's tree. It is for engineers who will change the prompts, the readers, or the way a generated screen lands.

![A screen generated from a typed description](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/screen-generation.gif)

The same video as an [MP4 file](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/screen-generation.mp4).

## How it works

### Where the words come from

Four features take words about a screen. Two of them, the Library search and the voice tool, call `AppModel.generateScreen`:

- **Library search.** A search that matches nothing in any tab shows **Generate Screen** and "Press Return to generate this screen with" the design's model. `AssetLibrary.submitAction(for:firstResult:canGenerate:isGenerating:)` returns `.generate`, and the Library popover calls `AppModel.generateScreen(from:)` ([AssetLibrary.swift](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/AssetLibrary.swift), [TopBar.swift](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/TopBar.swift)).
- **Voice and Squeeze to Talk.** The model calls the `createScreen` tool. `VoiceToolbox.createScreen(name:description:device:)` calls the same `generateScreen(from:named:near:device:)`, waits for it, and reports how many elements it made ([VoiceToolbox+Screens.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceToolbox+Screens.swift)).
- **Siri's Build Screen.** The caller writes the layout itself, as an outline or as A2UI 1.0 JSON. `BuildScreenIntent` parses it with no model and writes it through `GenerationWriter`. With **Rebuild Screen** set, it reconciles over an existing screen and leaves hand-added nodes alone ([ScreenIntents.swift](https://github.com/AngKS/Layer/blob/main/Layer/Intents/ScreenIntents.swift)).
- **Typed screen edits.** The **Describe a change…** field on a selected screen is not screen generation. `ScreenEditor.send(_:to:)` passes the words to the voice agent about that screen, and the agent edits it with voice tools. `createScreen` is taken out of the tool list whenever a screen is in scope ([ScreenEditor.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/ScreenEditor.swift), [VoiceProfile.swift](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceProfile.swift)).

[GenerateScreenPanel.swift](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/GenerateScreenPanel.swift) keeps its old name but no longer holds a panel. It holds `GenerationStatus`, the pill at the bottom of the canvas. The pill says **Thinking…**, then **Writing… 6 elements**, then "Wrote 9 elements" or the failure, with a **Stop** button while the model writes.

### From words to a screen

```mermaid
flowchart LR
    A[Words] --> B[Prompt from the catalogue]
    B --> C[Model]
    C --> D[Outline or A2UI reader]
    D --> E[Fix and one primary action]
    E --> F[Merge and lay out off the main actor]
    F --> G[Screen on the canvas]
```

1. `AppModel.generateScreen` trims the words and refuses while another screen is being written. It opens one undo step named "Generate Screen", adds an empty screen on the design's sketch device, and describes the board in words with `SketchPrompt.describe(board:)` when the design already has screens ([AppModel.swift](https://github.com/AngKS/Layer/blob/main/Layer/App/AppModel.swift)).
2. It builds a `ScreenGenerator.Request` with the words, the board, the design's `ModelChoice` and its `DesignTokens`, and calls `ScreenGenerator.stream(_:)` ([ScreenGenerator.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/ScreenGenerator.swift)).
3. `ScreenGenerator.room(for:)` picks the prompt size. A hosted provider with a model on iPadOS 27.2 or later gets `.full`. Everything else, Apple Intelligence included, gets `.compact`. `format(for:)` gives `.outline` for compact, and `hostedFormat` for full. `hostedFormat` is `.outline`, so every model writes the outline today. A2UI runs only when a caller asks for it with `stream(_:format: .a2ui)`, as the benchmark and the tests do.
4. `ScreenPrompt.instructions(_:for:)` builds the instructions from four parts: a one-line role, the grammar, the examples, and the rules. `ScreenPrompt.request(_:board:room:)` adds the board to the message for the full room only, cut at 2,000 characters ([ScreenPrompt.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/ScreenPrompt.swift)).
5. `makeSession` opens a Foundation Models `LanguageModelSession`, on-device or over a `HostedLanguageModel`, and streams the answer with `streamResponse`. The outline is asked for with the session's default options. A2UI is asked for at temperature 0.5 (`A2UIPrompt.temperature`).
6. Each snapshot of the answer goes to a `ScreenReader`, either `OutlineStream` or `A2UIStream` ([ScreenStream.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/ScreenStream.swift)). The reader hands on a new root only when it holds more leaves than the last one. The stream yields `.startedWriting` at the first text, `.screen(root)` for each new root, and `.leftOut(diagnostics)` at the end. An answer that yields no screen throws `GenerationError.nothingWritten`.
7. `GenerationWriter.prepare(_:from:)` snapshots the screen's root, its device and the design's settings. In a detached task it merges the new root over the old one with `TreeReconciler` and lays it out with `TreeRules.laidOutReporting`. `commit(_:to:)` then runs on the main actor. If nothing changed meanwhile, it commits the laid-out root as is. If you dragged something during the layout, it merges again over the screen as it is now ([GenerationWriter.swift](https://github.com/AngKS/Layer/blob/main/Layer/App/GenerationWriter.swift)). Each update is one commit, and the whole generation is the one undo step from step 1.
8. When the answer ends, an empty screen is deleted, a failure shows its reason, and a finished pill goes away after 4 seconds.

`GenerationWork` ([GenerationWork.swift](https://github.com/AngKS/Layer/blob/main/Layer/Tree/GenerationWork.swift)) exists in debug builds only. It counts commits per screen and layouts done ahead of a commit, and whether each ran on the main thread. `GenerationThroughTheReconcilerTests` and `BuildScreenTests` read those counts to prove one commit per update and no layout on the main thread.

### The outline

The outline is Layer's own written form of a screen ([Outline.swift](https://github.com/AngKS/Layer/blob/main/Layer/Tree/Outline.swift)). A model, Build Screen and the Library's templates all write it:

	title: Delivery address

	text field: Full name
	row:
	  text field: Postcode
	  text field: City

	row: text: Same address for billing | toggle [on]

	button: Continue to payment

The rules of the form are short:

- Each line is `kind: words [look]`. Kind names and look words come from the component catalogue, so a new kind reaches the prompt and the parser together.
- `row:`, `card:` and `grid 2:` hold the lines indented two spaces under them. A short row can stay on one line, split by `|`.
- A blank line starts a section. A container written straight after a section's lines joins that section.
- `;` counts as a new line. Code fences and `#` headings are skipped. Nesting stops at 30 levels (`Outline.maxNesting`).
- Each node gets a key from its path of kind and ordinal, such as `row:0/text:1`. The reconciler matches nodes across updates by that key.

`OutlineStream` drops the unfinished last line until the answer is complete. It parses with `readsLookNumbers: false`, so a model's text size, radius, border width and opacity are passed over and each kind keeps its token value. A progress bar's `40%` stays, because it is what the bar shows. `TreeValidator.fixGenerated` then flattens anything deeper than the tree allows and cuts the screen at 5,000 nodes (`TreeRules.maximumNodes`).

`Outline.withOnePrimaryAction(_:)` polishes every generated screen, outline or A2UI. If no button is filled, the last bordered one becomes filled. If several are filled, one is kept: the one in a bottom action bar, else the one written `[filled]`, else the first. The others become bordered, or plain inside a row.

### The two prompts

`ScreenPrompt` has two sizes, and the catalogue writes most of both:

| | Compact (on-device) | Full (hosted) |
|---|---|---|
| Examples shown | 1 | 2 |
| Elements asked for | 6 to 12 | 5 to 14 |
| Colour | no colour words unless the description names one | only when asked, red only for something destructive |
| Board of other screens | not sent | sent, up to 2,000 characters |
| Kinds and blocks | those exposed to `.compactScreenPrompt`, without the tab bar or the list section | those exposed to `.screenPrompt`, all five blocks included |

The compact prompt is at most 3,140 characters for any example it shows (commit [`10b2c54`](https://github.com/AngKS/Layer/commit/10b2c54)).

`ScreenPrompt.examples(for:count:)` picks examples by keyword. It counts how many of each example's keywords appear in the lowercased description and takes the highest, ties going to library order. The library has six examples: settings, product, profile, form, empty, and sign in. "Coffee checkout" matches the form's "checkout", so the form example is shown. `A2UIPrompt` picks the same examples and shows their A2UI versions.

`PromptOverrides` ([PromptOverrides.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/PromptOverrides.swift)) lets a debug build read a prompt part from `LAYER_PROMPT_DIR/<key>.txt` in place of the built-in text. The keys are `screen-grammar`, `screen-rules`, `screen-rules-compact`, `sketch-instructions` and `title-instructions`. Release builds ignore it.

### The A2UI path

A2UI is an open protocol for describing an interface as JSON messages. Layer reads it from a model's answer, from a dropped or pasted file, and from Siri, and writes it when you share a screen.

`A2UIPrompt` ([A2UIPrompt.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/A2UIPrompt.swift)) asks for A2UI 1.0, one JSON object per line. The first line is `createSurface`. Each line after it is an `updateComponents` message holding exactly one component, from top to bottom. The root is a `Column` with the id `root`. Ids are words joined by underscores, such as `total_label`. Every icon is a `LayerSymbol` named by its SF Symbol.

`A2UIStream` ([A2UIStream.swift](https://github.com/AngKS/Layer/blob/main/Layer/A2UI/A2UIStream.swift)) reads each finished line on its own:

1. It decodes the line through `A2UIImporter.decodeJSON`, which refuses JSON nested deeper than 64. The line must be one A2UI 1.0 message with a known message name.
2. A line that doesn't decode gets at most two mends, tried in order. The first escapes raw control characters inside strings. The second, the closing-pair mend, takes out one `]}` from a line ending `]}]}}`.
3. An `Icon` named outside A2UI's 59 names becomes the A2UI icon with the same letters (`arrow_back` becomes `arrowBack`), or else a `LayerSymbol` of that name (`A2UIIcons.meant(byIconNamed:)`).
4. A line that still fails is skipped and reported. A later line that writes a different component under an earlier id wins, and a `duplicateID` diagnostic says so.
5. The good lines are joined and imported whole with `A2UIImporter.importJSON(_:tokens:trustsLayerLook: false)`. The root gets `withOnePrimaryAction`, and every node is marked generated.
6. If no line was good once the answer ends, the whole answer is read as one payload, so a pretty-printed answer still gets its screen, only not streamed.

The closing-pair mend is strict. It applies only when the five characters `]}]}}` lie outside every string, when every string in the line reads the same before and after, and when the line then decodes as an `updateComponents` message with a `surfaceId` and at least one component. A line that already reads is never touched. A2UI from a file, a paste or Siri is never mended. The stream records each mend in `mends`.

`A2UIImporter` ([A2UIImporter.swift](https://github.com/AngKS/Layer/blob/main/Layer/A2UI/A2UIImporter.swift)) turns messages into the tree off the main actor. Its limits are constants on the type:

| Limit | Value |
|---|---|
| `maximumBytes` | 16,000,000 bytes, checked before decoding |
| `maximumJSONDepth` | 64 |
| `maximumGraphDepth` | 50 |
| `maximumPathSteps` | 64 |
| `maximumDataModelValues` | 50,000 |
| Nodes per import | 5,000 (`TreeRules.maximumNodes`) |
| `maximumChildRequests` | 50,000 |

The importer parses each message with the SDK's `AgentToRendererMessage.parseAll(_:protocolVersion: .v10)`. It walks from `root` and validates each component it reaches with a `PayloadValidator`, against the Basic Catalog 1.0 or Layer's own catalogue. A component Layer can't use becomes the nearest Layer kind or is left out, and each case adds an `A2UIDiagnostic` ([A2UIDiagnostic.swift](https://github.com/AngKS/Layer/blob/main/Layer/A2UI/A2UIDiagnostic.swift)) with one of 16 reasons. A2UI actions and functions are never run. Their `actionNotRun` diagnostics are dropped from what the pill reports as left out.

`LayerCatalog` ([LayerCatalog.swift](https://github.com/AngKS/Layer/blob/main/Layer/A2UI/LayerCatalog.swift)) has the id `urn:layer:a2ui:catalog:1`. It keeps every Basic Catalog 1.0 component and adds Layer's own: `LayerGrid`, `LayerOverlay`, `LayerFree`, `LayerToggle`, `LayerRadio`, `LayerProgress`, `LayerSymbol`, `LayerShape`, `LayerStepper` and `LayerTabBar`. The stepper's and tab bar's schemas are built from their catalogue properties.

### The official A2UI package

`project.yml` pins `https://github.com/a2ui-project/a2ui` at revision `07735d6a654ae3ba25951a8753ddd57b344b1169`, the tag `v0.11.0+swift`. The app links two products, `A2UISwiftCore` and `BasicCatalog`. Layer uses them only to parse messages, build its catalogue, and validate components. It never links `A2UISwiftUI` or `BasicCatalogSwiftUI`, and never uses the main-actor `MessageProcessor`. The package's build-tool plugin needs Xcode's one-time trust. Xcode Cloud trusts it through `ci_scripts/plugins.json`, keyed to the same revision.

### Symbols a model makes up

Models name SF Symbols that don't exist, such as "Email", "LinkedIn" or "arrow down". `SystemSymbol.resolve(_:)` ([SystemSymbol.swift](https://github.com/AngKS/Layer/blob/main/Layer/Model/SystemSymbol.swift)) finds a real one in this order:

1. The name as written.
2. The name lowercased, with spaces, underscores and hyphens as dots.
3. CamelCase split into words, then shorter dotted prefixes, then the parts joined.
4. An arrow with a direction word becomes `arrow.up`, `arrow.left` and so on.
5. A table of about 50 word groups, such as `email` to `envelope` and `linkedin` to `link`.
6. Any single part that exists, else `square.dashed`.

Answers are cached behind a `Mutex`. The canvas, the Format panel, the Layers panel and the SwiftUI export all draw symbols through it.

## Why it is built this way

### Every model writes the outline, because A2UI lost on validity

The semantic tree design asked for both formats for hosted models and let a benchmark choose (design doc, 2026-11-23). The owner decided A2UI would be the hosted default until it was measured (design doc, 2026-11-23, call 17). Claude set the rule the owner accepted, now `HostedFormatRule` in the screen benchmark: hosted models write A2UI unless it has fewer valid screens than the outline, or its median first content comes more than 25% later (design doc, call 8).

The first full run on LM Studio's `google/gemma-4-26b-a4b` gave A2UI 13 of 24 valid screens against the outline's 24 of 24, with first content 33% later. `hostedFormat` flipped to `.outline` (commit [`cef9c70`](https://github.com/AngKS/Layer/commit/cef9c70), benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md), 2026-11-25). A2UI's quality columns were better in that run: 0 split sections against 5, and 5 copied example lines against 18.

The owner then asked to make hosted A2UI reliable (project notes, 2026-11-26). Four prompt rounds raised it from 11 to 20 of 24 valid, and first content fell from 70 s to 51 s. The outline still won, 24 of 24 and 26% sooner, so the default stayed (merge [`82f45c0`](https://github.com/AngKS/Layer/commit/82f45c0)). The closing-pair mend rescored the final run to 21 of 24, still below the outline (merge [`0e436a4`](https://github.com/AngKS/Layer/commit/0e436a4)). The rule has only been run on gemma-4. The record has no screen benchmark for Anthropic or OpenAI.

### The outline replaced ScreenBlueprint, so every screen arrives as the tree

Before 2026-11-24, a model wrote `ScreenBlueprint` lines, and a top-to-bottom stacker placed them (design doc, 2026-11-23). The design kept none of that layout: every element landed at an absolute frame in one flat list, so a generated screen held no real row, card or grid. When the owner chose to rebuild Layer around a nested `LayerNode` tree, they named the important part: "the screenblueprint removal for a better, more enhanced structural design implementations" (project notes, 2026-11-23). Structured generation moved up to plan 3 for that reason.

The outline kept the blueprint's kinds, look words, tolerant parsing and one-line rows, so Shortcuts written for the blueprint still build (plan 3, test `shortcutsWrittenForTheBlueprintStillBuild`). `ScreenBlueprint`, `writeGenerated` and wholesale replacement of a screen's elements were deleted (commit [`35a3716`](https://github.com/AngKS/Layer/commit/35a3716), 2026-11-24).

### Updates merge off the main actor and commit once

Plan 3's first call was to merge and lay out each update from a snapshot in a detached task, and commit only over that snapshot (plan 3, call 1). The problem it answers is a drag that lands while a layout runs: committing a stale merge would undo the drag. The reconciler also protects your edits. A node you changed since it was written is left alone, a node you deleted is never written again, and hand-added nodes are never touched (design doc, §6). `GenerationThroughTheReconcilerTests` pass with every id stable across updates and no layout on the main thread (benchmark [`semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md)).

### Layer enforces one primary action after the model writes

Before the prompt rework, 2 of 24 on-device screens had more than one filled button. The reworked prompt asks for one, and `withOnePrimaryAction` makes it true on every screen: 24 of 24 after the polish (benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md), 2026-11-18). The polish applies to generated outline and A2UI. It does not apply to A2UI imports, because an import says what its author meant (plan 3, call 11).

### A model never picks a number

The semantic tree design says no model ever picks a number (design doc, §14). Spacing, radius, text size and padding come from the design's tokens. Prompt round 4 stopped teaching text sizes, and round 5 made the reader pass over radius, border width and opacity too (commits [`6340071`](https://github.com/AngKS/Layer/commit/6340071) and [`28bc6aa`](https://github.com/AngKS/Layer/commit/28bc6aa), 2026-11-24). A2UI from a model is read with `trustsLayerLook: false` for the same reason. The flag also drops a model's `LayerGrid` spacing. Files, pastes and Siri keep Layer's look, so Layer to A2UI to Layer loses nothing (plan 3, call 10). None of the measured answers wrote those numbers, so the change moved no score (benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md), round 5).

### Examples are picked by keyword, and none carries a colour

The on-device model copies concrete text it sees. A coffee checkout once came back as the "Delivery address" example (benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md), 2026-11-18). The compact rules now start with "Write words for this exact product", and the rules come after the example. Picking one or two examples by keyword keeps the prompt short and the example close to the brief. Copied example lines still run at 7 to 10 per 24 screens, almost all generic lines such as "text field: Email".

Round 3 found the compact prompt contradicting itself: its settings example had a red button under a rule that banned red. Round 4 made that button plain in the library itself, and `OutlinePromptTests.noExampleCarriesAColour` holds every example to it (benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md), 2026-11-24). `ScreenPromptWordingTests` pins both outline prompts, the A2UI prompt and every example word for word, so any wording change fails a test until it is measured.

### The on-device model is not told the board

On the iPad, the on-device generator, given the other screens as context, copied them instead of writing the screen asked for. Claude reproduced it natively with a probe built like the screen benchmark (project notes, 2026-11-18). Since commit [`0143531`](https://github.com/AngKS/Layer/commit/0143531), only the full prompt carries the board, cut at 2,000 characters. Hosted models still get it so the new screen's words match the design.

### A2UI asks for one component a line, at temperature 0.5

In the 2026-11-26 diagnosis, every broken A2UI line held several components: 102 of 117 multi-component lines were good, against 59 of 59 single-component lines (benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md)). The prompt now asks for one component a message. gemma-4 samples at temperature 1.0 by default, and a JSON slip is a sampling slip, so A2UI is asked for at 0.5 (commit [`cc14865`](https://github.com/AngKS/Layer/commit/cc14865)). Claude tried LM Studio's `response_format` with a JSON schema. Under the schema gemma-4 did no reasoning at all, 0 tokens against 1,555, and wrote nonsense, so constrained decoding is not used (benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md)).

### Only two mends, each proven to change no text

The first mend, escaping raw control characters, came with the 2026-11-26 reliability work (commit [`532e6f9`](https://github.com/AngKS/Layer/commit/532e6f9)). That work ruled out any change to the JSON's structure. The commonest slip left was `}]}]}}` where `}]}}` belongs, 7 of the final run's 9 broken lines. The owner asked for the bracket mend the next day (project notes, 2026-11-27). Claude kept it narrow: one `]` and one `}` outside every string, checked by comparing every string before and after, and only for a model's answer. Rescoring the archived answers raised the final run from 20 to 21 of 24 and round 3 from 20 to 24, and no valid answer became invalid (merge [`0e436a4`](https://github.com/AngKS/Layer/commit/0e436a4)).

### Unknown symbol names fall back to a real symbol

Generated designs named symbols that don't exist, such as 'Email', 'LinkedIn' and 'arrow down', and drew them blank. The owner asked to "add fallback icons for those small bugs" (project notes, 2026-11-22), and `SystemSymbol` followed (commit [`786c3b0`](https://github.com/AngKS/Layer/commit/786c3b0)). For A2UI, 2 of plan 6's 11 invalid screens named an `Icon` with an SF Symbol name (benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md), 2026-11-25). The reader now maps those instead of failing the screen (commit [`532e6f9`](https://github.com/AngKS/Layer/commit/532e6f9)).

### A2UI from outside is capped at 16 MB

Plan 3's final review added the cap, along with reading a file's size first and the file itself off the main actor (commit [`f0386a8`](https://github.com/AngKS/Layer/commit/f0386a8), 2026-11-24). The depth limits came earlier, so that no input can run a thread out of stack (commit [`78b3296`](https://github.com/AngKS/Layer/commit/78b3296)). The record doesn't say why the cap is 16 MB rather than another size.

### Layer uses the SDK's parsing and validation, and nothing else

The design keeps A2UI at the edge of the app: it is never in the per-stroke Pencil path or in the editor's rendering (design doc, 2026-11-23, anti-goals). The SDK's SwiftUI renderer and its `MessageProcessor` run on the main actor, so the design excluded them and kept only the plain, thread-safe parsing and validation (design doc, non-goals). The import can then run off the main actor. The package is pinned by revision because `exact: "0.11.0"` may not resolve against a tag spelled `v0.11.0+swift` (design doc, constraints). The owner prefers trusting the plugin in Xcode Cloud over skipping its checks (project notes).

### Typed generation lives in the Library search

The Generate Screen panel and its magic wand left the top bar when Squeeze to Talk arrived (design doc, pencil push-to-talk, 2026-11-18). The owner chose to move typed generation into the Library search, where a search that finds nothing becomes a request for a screen (project notes, 2026-11-18). Pencils without squeeze and fingers keep the Library's typed generation.

## Known limits and open questions

These items are open as of 2026-12-06:

- The prompts changed on 2026-12-01, when the catalogue began writing them and the full prompt gained the tab bar, the list section and all five blocks. The owner deferred the screen benchmark runs, so the current wording is unmeasured (commit [`165c322`](https://github.com/AngKS/Layer/commit/165c322), project notes).
- Hosted generation was measured only on LM Studio's `google/gemma-4-26b-a4b`. No screen from Anthropic or OpenAI has been scored.
- Anthropic requests always carry `max_tokens`, and screens send no limit, so a screen from Anthropic stops at the client's default of 1,024 tokens. A reply cut off there ends without an error. Whether a long screen ever hits it is unmeasured (inference from `HostedModelClient.streamingRequest`).
- A2UI is 21 of 24 at best. The slips left are one each: a misspelt message name, `"components":{` without its `[`, and a `Button` whose child is a symbol. How often new answers need the closing-pair mend hasn't been measured.
- All generation timings come from a Mac. On-device first content is about 1.1 s at the median, and none was timed on an iPad.
- Telling a hosted model an existing screen as A2UI is not built. Typed edits and voice get the canvas picture in words instead (design doc, amended by plan 6, call 11).
- One screen is written at a time. A second request is refused until the first ends.

## Sources

The design docs, plans and benchmarks below were deleted from the repository on 2026-12-06. The links open each one at the last commit that had it. "Project notes" are the notes Claude kept between sessions, which are not in the repository.

- [Semantic tree design doc, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-23-semantic-tree-design.md)
- [Semantic tree plan 3, structured generation](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-23-semantic-tree-3-structured-generation.md)
- [Benchmark `screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md)
- [Benchmark `semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md)
