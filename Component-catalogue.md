Every kind of element in Layer, from a title to a tab bar, has one entry in the component catalogue. The entry says what the kind is called, what it holds, how big it starts, and how it looks as SwiftUI. The canvas, the code export, the outline, A2UI, the **Format** panel, the **Library**, Siri, and voice all read the entry instead of deciding kind by kind. This page is for engineers who add a kind, change one, or touch any of those readers. It covers the entry, the recipe that the canvas and the code share, the six components and six blocks added on 2026-12-01, the goldens that pin the output, and the tests that hold compile-time literals to the catalogue.

![One catalogue entry drawn on the canvas, edited in the Format panel and printed as SwiftUI](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/catalogue-to-code.gif)

The same video as an [MP4 file](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/catalogue-to-code.mp4).

## How it works

### One entry per kind

`ElementKind.spec` in [`Layer/Components/Catalogue.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Components/Catalogue.swift) is an exhaustive switch over all 24 kinds. Each case returns a static `ComponentSpec` that lives in its own file under [`Layer/Components/Kinds/`](https://github.com/AngKS/Layer/tree/main/Layer/Components/Kinds), such as `Kinds/SegmentedControl.swift`, as an extension of `enum Catalogue`. A new `ElementKind` case doesn't compile until it has an entry.

[`ComponentSpec`](https://github.com/AngKS/Layer/blob/main/Layer/Components/ComponentSpec.swift) groups its fields by job:

- **Names.** `name`, `symbol`, `promptName`, `writtenNames` (the words the outline and voice accept), `siriName`, and `purposeNames`.
- **Who is told about it.** `exposure`, `modelDescription` (one sentence for models), `screenRule`, and `sketchHint`.
- **What it holds.** `properties: [PropertySpec]`.
- **Size.** `size` when new, `minimumSize`, and `natural: NaturalSizing` for layout.
- **Default look.** `tint`, `fontSize`, `fontWeight`, `textColour`, `cornerRadius`, `textAlignment`, and `traits`, the style controls the **Format** panel offers.
- **Rules.** `minimumFontSize`, `minimumHeight`, `staysPinned`, and `isAskedForOnScreens`.
- **Other readers.** `library: LibraryEntry?`, `a2ui: A2UIMapping?`, and `recipe: Recipe`.

Here is the start of the segmented control's entry:

```swift
static let segmentedControl = ComponentSpec(
	name: "Segmented Control", symbol: "rectangle.split.3x1.fill", promptName: "segmentedControl",
	writtenNames: ["segmented control", "segmented picker", "segments", "segment control"],
	exposure: [.screenPrompt, .hostedVoice, .onDeviceVoice, .siri],
	modelDescription: "A segmented control: two to five segments, one chosen.",
	properties: [
		.texts(.segments, default: ["Day", "Week", "Month"], maximum: 5, label: "Segments", spokenName: "segments",
			   outline: .words),
		.selection(into: .segments, label: "Selected", spokenName: "selected segment", outline: .selected),
	],
	...
)
```

### Properties

A property is what a component holds: its words, its value, its options. Style (fill, border, radius, font, alignment, opacity, shadow) stays in `LayerNode.Style` and is not a property. [`PropertySpec`](https://github.com/AngKS/Layer/blob/main/Layer/Components/PropertySpec.swift) declares each property once:

- `key`, which is also its JSON key on the node,
- `type`, a `PropertyType`,
- `defaultValue` and `placeholder`,
- `label`, its name in the **Format** panel,
- `spokenName`, its name when voice talks about it,
- `outline`, an `OutlineForm` that says how the outline and the canvas picture write it,
- `within`, the two properties a number is kept between,
- `modelDescription`, what a model is told about it.

`PropertyType` has eleven cases: `text`, `bool`, `fraction`, `symbol`, `shape`, `image`, `choice([String])`, `texts(maximum:)`, `items(maximum:)`, `number(range:step:)`, and `index(into:)`. The **Format** panel picks one control per type in [`Layer/Chrome/PropertyControls.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/PropertyControls.swift). A `fraction` gets a percent slider, a `choice` a segmented picker, `texts` and `items` an editable list, an `index` a menu of its list's words, a `number` a number field with a stepper, and a `symbol` the **Library**'s icon search.

A node keeps its property values in a keyed store, `LayerNode.Content`, with typed accessors such as `content.text` and `content.isOn`. The file writes every property as a flat key on the node, under the same names and omissions as before the catalogue existed. A design saved before 2026-12-01 reads and writes byte for byte, and the file stays version 4.

### Recipes

A [`Recipe`](https://github.com/AngKS/Layer/blob/main/Layer/Components/Recipe.swift) is a small tree of SwiftUI views and modifiers held as plain data. It has a root `Step` and a `Frame`.

- A `Step` is a `ViewType`, a list of modifiers, and a `Condition` that says when it is written. `ViewType` has 23 cases, from `text` and `button` to `picker`, `slider`, `stepper`, `labeledContent`, `hStack`, and `tabBar`.
- Each argument is a `Value`. It binds to a property (`.property(.segments)`), the node's resolved style (`.style(.tint)`), the node's name, a literal, or a colour role (`.secondary`, `.tertiary`).
- A `Modifier` has 13 cases, such as `font`, `foregroundStyle`, `tint`, `labelsHidden`, and `lineLimit`. Each carries a `Condition`: `hasOwn(.textColor)`, `differsFromKind(.tint)`, `only([.laidOut])`, `has(key)`, and their `all` and `any`.
- `Frame` says how the inferred and the positioned code writers frame the leaf. The laid-out writer frames it from the tree's sizing.

Two interpreters read every recipe, and both switch exhaustively over `ViewType`:

- [`RecipeView`](https://github.com/AngKS/Layer/blob/main/Layer/Canvas/RecipeView.swift) draws each view type as a stand-in in Layer's palette. `PhoneScreenView` builds it from `node.kind.spec.recipe.root` when the node's view is built, never per frame.
- [`RecipePrinter`](https://github.com/AngKS/Layer/blob/main/Layer/Code/RecipePrinter.swift) writes the SwiftUI source for a leaf's body. The [SwiftUI code export](SwiftUI-code-export) page covers the writers around it.

Both read the node through one [`RecipeReading`](https://github.com/AngKS/Layer/blob/main/Layer/Model/RecipeReading.swift). It resolves a `Value` against the node and the design's tokens. It keeps a `fraction` within 0 to 1, a number within its bounds, a range in order whatever a file says, and an index within its list. It lives in `Layer/Model/` because it needs `LayerNode+Look.swift`, which the macOS benchmark harnesses don't compile. `Recipe` itself stays in `Layer/Components/`, which builds without SwiftUI.

```mermaid
flowchart LR
	K[Kind's catalogue entry] --> P[Properties]
	K --> R[Recipe as data]
	R --> RR[RecipeReading]
	RR --> V[RecipeView draws the canvas]
	RR --> C[RecipePrinter writes SwiftUI]
	P --> F[Format panel, outline, A2UI]
	K --> M[Prompts, Siri, voice, Library]
```

### Who reads the catalogue

Each of these parts of the app reads the entry:

- **Canvas.** `RecipeView`, from the recipe.
- **Code export.** `RecipePrinter`, from the same recipe, inside `SwiftUICodeGenerator`'s three writers.
- **Outline and canvas picture.** `LookWords` builds its tables of kind names and look words from `writtenNames` and each property's `OutlineForm`. A `texts` list is written `segmented control: Day / Week / Month`, and items as `Home (house) / Search (magnifyingglass)`. Look words include `on`, `40%`, `value 3`, `from 1 to 10`, `selected Week`, `bordered`, and `square`.
- **A2UI.** `A2UIMapping` names the A2UI component and maps each property to a field. The exporter and importer both read it. `readsForeign` says whether a component without Layer's metadata becomes this kind.
- **Format panel.** `PropertyControls`, one control per property type, plus the style controls the kind's `traits` allow.
- **Library.** `Catalogue.libraryComponents` sorts each kind's `LibraryEntry` by section (Text, Buttons, Inputs, Controls, Navigation, Media, Notes, Blocks) and position.
- **Siri.** The `ElementKindChoice` enum and the intent descriptions, held to the catalogue by tests.
- **Voice.** The `addElement` tool's kind list, the refusal message, and the look words `styleElement` accepts.
- **Screen prompts.** `ScreenPrompt` lists the kinds and blocks whose `exposure` includes it, with their look words, descriptions, and rules.
- **Layout and validator.** `NaturalSizing`, `minimumFontSize`, and `minimumHeight`.

`Exposure` in [`Layer/Components/Exposure.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Components/Exposure.swift) names five audiences: `screenPrompt` (hosted), `compactScreenPrompt` (on-device), `hostedVoice`, `onDeviceVoice`, and `siri`. The 13 original screen kinds are told everywhere. Sticky note, shape, and drawing go only to Siri. Group and card go to no one. The six new components go to the full screen prompt, both voices, and Siri, but not to the compact prompt.

### Six components and six blocks

The six components added on 2026-12-01 each bring a property type the first 16 kinds lacked:

| Kind | Properties | Written as | A2UI |
|---|---|---|---|
| Segmented control | `segments` (up to 5), `selection` | `Picker` with `.pickerStyle(.segmented)` and `.labelsHidden()` | Basic `ChoicePicker` |
| Slider | `value`, `minimum`, `maximum`, `step` | `Slider(value: .constant(v), in: min...max)` | Basic `Slider` |
| Stepper | `text`, `value`, `minimum`, `maximum`, `step` | `Stepper("Guests: 2", value:in:)` | Layer's `LayerStepper` |
| Picker menu | `text`, `options` (up to 12), `selection` | `LabeledContent` holding a `.menu` `Picker` | Basic `ChoicePicker` |
| List row | `symbol`, `text`, `detail`, `accessory` | `HStack` of `Label`, `Spacer`, detail, chevron | Basic `Row` of parts |
| Tab bar | `items` (up to 5), `selection` | The screen becomes a `TabView` | Layer's `LayerTabBar` |

None of them is read from a sketch: each sets `isAskedForOnScreens: false` and has no shape rule. A tab bar lives only on a screen's root, pinned to the bottom, at most one per screen.

A block is a named composition. [`BlockSpec`](https://github.com/AngKS/Layer/blob/main/Layer/Components/BlockSpec.swift) has names, exposure, a `LibraryEntry`, `BlockProperty` values, and a `template` closure that takes the block's values and the design's `DesignTokens` and returns a `LayerNode`. Each template lives in [`Layer/Components/Blocks/`](https://github.com/AngKS/Layer/tree/main/Layer/Components/Blocks) and builds only from catalogue kinds. `BlockParts.container` marks the container with `source = .template` and the key `block.<id>`, and keeps the block's values among its content. Every node a block places stays an ordinary node you can edit, move, and ungroup.

| Block | What it places | Live properties | Told to |
|---|---|---|---|
| Image gallery | A grid of square images | `columns` 2 to 4 (3), `count` 1 to 24 (6) | Both screen prompts, both voices |
| Profile header | A centred avatar, name, bio, optional buttons | none | Both screen prompts, hosted voice |
| List section | A header over a card of list rows | `count` 1 to 8 (3) | Full prompt, hosted voice |
| Stat row | A grid of values over labels | `count` 2 to 4 (3) | Full prompt, hosted voice |
| Empty state | A centred symbol, title, body, optional button | none | Both screen prompts, hosted voice |
| Bottom action bar | A filled button, optional second, pinned | none | Full prompt, hosted voice |

A live property changes the block after it is placed. Raising a gallery's `count` adds images at the end. Lowering it removes only untouched images from the end. Siri doesn't place blocks.

### Goldens and how to re-record them

Golden files in [`LayerTests/Goldens/`](https://github.com/AngKS/Layer/tree/main/LayerTests/Goldens) pin what the catalogue produces. Each test compares its output with the file, and writes the file instead when its environment variable is set:

| Golden | Test | Variable |
|---|---|---|
| `ComponentKinds.txt`, what every kind answers | `ComponentCatalogueTests` | `LAYER_RECORD_KINDS`, a file path |
| `Canvas/canvas-*.png`, `Code-kinds.txt`, `NaturalSizes.txt` | `RecipeGoldenTests` | `LAYER_RECORD_RECIPES`, a folder |
| `Encoded/*.json`, `A2UI-kinds.jsonl`, `CanvasPicture-kinds.txt` | `PropertyGoldenTests` | `LAYER_RECORD_PROPERTIES`, a folder |
| `Code/*.swift.txt` | `SwiftUIExportTests`, `ComponentCodeTests`, `FormCodeTests` | `LAYER_RECORD_CODE`, a folder |
| `DesignLayout-*.json` | `DesignLayoutTreeTests` | `LAYER_RECORD_LAYOUT`, a folder |

The canvas goldens compare pixel for pixel. The code goldens compare byte for byte. No test records `Code/sketch-structure.swift.txt`, so a sketched screen's code can't move by accident.

To re-record after a deliberate change:

1. Pass the variable through `xcodebuild` with the `TEST_RUNNER_` prefix, which the test runner strips:

	```sh
	TEST_RUNNER_LAYER_RECORD_CODE="$PWD/LayerTests/Goldens/Code" xcodebuild test \
		-project Layer.xcodeproj -scheme Layer -testPlan CI \
		-destination "platform=iOS Simulator,name=<your simulator>" \
		-skipPackagePluginValidation \
		-only-testing:LayerTests/SwiftUIExportTests -only-testing:LayerTests/ComponentCodeTests
	```

2. For a folder variable that writes files living in two places, such as `LAYER_RECORD_RECIPES`, record into a scratch folder and copy each file to where it lives.
3. Read the diff. Every changed line should follow from your change.
4. Run the tests again without the variable. A recording run passes by returning early, so only the second run checks anything.
5. Commit the goldens with the change, and say in the message why they moved, as commit [`cea70b9`](https://github.com/AngKS/Layer/commit/cea70b9) did for three laid-out text lines.

### Compile-time literals, held by tests

Two things can't be read from the catalogue at run time. Siri's kinds are an `AppEnum`, `ElementKindChoice` in [`Layer/Intents/LayerEntities.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Intents/LayerEntities.swift), with 22 hand-written cases and display names. The on-device voice model reads the `@Guide` text on `AddElementTool.Arguments` in [`Layer/Voice/VoiceTools.swift`](https://github.com/AngKS/Layer/blob/main/Layer/Voice/VoiceTools.swift), a literal that lists 19 kinds and the image gallery. Both are fixed when the app is built.

[`LayerTests/CatalogueLiteralTests.swift`](https://github.com/AngKS/Layer/blob/main/LayerTests/CatalogueLiteralTests.swift) reads what Siri and the model actually receive and compares it with the catalogue:

- `siriOffersTheKindsTheCatalogueGivesIt` reads `Metadata.appintents/extract.actionsdata` from the built app and checks the enum's cases and titles against `Catalogue.kinds(exposedTo: .siri)` and `siriDisplayName`.
- `addElementNamesTheKindsSiriCanAdd` and `buildScreenNamesTheKindsAScreenIsWrittenWith` check the kind lists in the intent descriptions (20 and 19 names).
- `siriNamesEveryPropertyLookWord` checks that every look word appears in those descriptions.
- `onDeviceVoiceIsToldTheKindsTheCatalogueGivesIt` reads the `@Generable` arguments' JSON schema and compares the `kind` description with the kinds and blocks exposed to `.onDeviceVoice`.
- `theScreenPromptsAreToldTheKindsTheyList` and `voiceRefusesWithTheKindsItCanAdd` pin the prompt lists and the refusal sentence.

If you add a kind to Siri's exposure and forget the enum case, the build passes and these tests fail.

Two more tests keep the canvas and the code honest. `RecipeAgreementTests.whatAKindShowsReachesTheCanvasAndTheCodeAlike` changes every property, the name, and each style one at a time for every kind. It renders the canvas and runs all three code writers. A change must show on the canvas exactly when it shows in the code, except for a short listed table, such as a toggle's name, which only the code writes. `RecipeTests.aRecipeBindsOnlyWhatItsKindHolds` checks that a recipe binds no property its kind lacks.

## Why it is built this way

### Each kind declares its properties and a SwiftUI recipe once

Before 2026-11-30, the catalogue held names, sizes, and sketch rules. Everything else switched on the kind in its own file: one canvas switch, three code writers, the A2UI exporter and importer, the outline reader, the canvas picture, the **Format** panel, the **Library**'s hard-coded list of 16, Siri's enum, voice's kind list, and natural sizes (design doc, 2026-11-30). Adding a kind meant finding all of them, and nothing made the canvas and the code agree.

The owner asked how to unify the definition "so that all downstream actions from the canvas drawing, code export, outline format, siri and voice can all be pre-defined and looked up to in the catalouge" (design doc, 2026-11-30). Claude offered three approaches:

- A. One type per kind that answers every job. The compiler checks completeness, but drawing and code stay separate and can drift.
- B. Typed properties in the catalogue. The outline, A2UI, voice, and Siri become loops over properties, but drawing and code stay two functions per kind.
- C. B plus a SwiftUI recipe per kind, held as data, which the canvas draws and the export prints.

The owner chose C ("lets do C"), the approach with the most work up front. The design doc gives its case: the canvas and the code agree by construction, and the design system can later plug into the recipe's inputs (design doc, 2026-11-30). It merged to main as [`4e34359`](https://github.com/AngKS/Layer/commit/4e34359) on 2026-12-01 after 84 commits.

### Recipes are plain data, and two interpreters switch over them

`Layer/Tree/` and `Layer/Components/` build on macOS without UIKit or SwiftUI, because the benchmark harnesses compile them (design doc, 2026-11-30). A recipe made of SwiftUI views would break that. So the recipe is an enum tree, and SwiftUI appears only in `RecipeView`. Claude made the call, listed as call 5, and the owner approved the doc.

Both interpreters switch exhaustively over `ViewType`, so a new view type doesn't compile until the canvas and the printer handle it. For the same reason, Claude ruled that a view type arrives with the first kind that uses it (plan 2, call 3). `Picker`, `Slider`, `Stepper`, `Label`, `LabeledContent`, and `TabBar` came with the six components. The `.token` binding the design doc names is still not built, waiting for the design system project.

### The canvas keeps its look while the code moves onto recipes

Claude's call 4 kept every existing kind drawing pixel for pixel (design doc, 2026-11-30). Before anything moved, plan 2 pinned the canvas as PNGs of about fifty variants and the code as one text golden (plan 2, call 1). The recipe printer landed with every code golden byte for byte (commit [`70d93c4`](https://github.com/AngKS/Layer/commit/70d93c4)), and the canvas with every kind drawn pixel for pixel (commit [`9afec86`](https://github.com/AngKS/Layer/commit/9afec86)). New kinds draw stand-ins in Layer's palette, shaped like their iOS controls. Native-looking controls, colour tokens, and dark mode belong to the next project, the design system.

### Canvas and code agreement is tested from the outside

The design doc lists "the canvas and the exported code disagree about any kind" as a failure even if everything works. Claude chose a black-box test over inspecting recipe internals (plan 2, call 8). It changes one input at a time and compares the rendered pixels and the written code. Known differences sit in a table with reasons, and each listed input must still change only one side, so the table can't go stale.

### Properties are flat keys, and the file stays version 4

Claude's call 3 stores properties in a keyed store written as the old flat keys, so a version 4 file reads and writes byte for byte with no migration (design doc, 2026-11-30). The alternative, a typed field on every node for every new property, is the pattern an earlier overview report criticised. An older build keeps unknown keys in `UnknownKeys` and unknown kinds as an `UnreadChild`, so it loses no content. Plan 1 measured a baseline before the change, such as `TreeManifest.decode` at 62.9 ms p50 on a 4,994-node design (benchmark [`component-catalogue.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/component-catalogue.md)). The surviving write-up has no after column filled in, so the record doesn't show the store's cost.

### Six components, each with a new property type

The owner asked for "more swiftUI UI components" and chose a first wave of six ("let's do 2") over none or all 25 from the roadmap (design doc, 2026-11-30). Each brings a property type the 16 kinds lacked: lists of words, titled symbols, bounded numbers, and positions in a list. Reading them from a sketch was left out on purpose. The roadmap in `magic-pen-expansion.md` §2 lists the doodles each would need.

### Blocks place ordinary nodes from Swift templates

The owner reported that "the design layouts still feels very rigid without much form". Asked for a grid gallery below a profile, voice made one image, because `addElement` adds one element per call (design doc, 2026-11-30). The owner chose to build blocks in this project ("lets try out 1"). The six blocks are Claude's proposal (call 6). Templates are Swift functions rather than outline snippets, so they can read the design's tokens and are simple to test (call 8). Blocks place ordinary containers and leaves, because the design doc calls locked lumps a failure.

### Literals stay where Apple needs them, and tests hold them

App Intents needs `AppEnum` cases and display names at build time, and `@Guide` text is fixed in the binary (design doc, 2026-11-30). Claude kept the literals and made tests read what Siri and the model really receive: the app's App Intents metadata and the tool's JSON schema (plan 2, call 14, commit [`8fac597`](https://github.com/AngKS/Layer/commit/8fac597)). The old silent `.text` fallback for an unknown Siri kind became a test failure.

### On-device audiences are chosen by measuring

The on-device model has a tight budget: the compact screen prompt must stay under 4,000 characters, and the on-device voice profile at or under 3,400 tokens. After the change, the compact prompt is at most 3,140 characters (commit [`10b2c54`](https://github.com/AngKS/Layer/commit/10b2c54)). The on-device voice profile is 3,395 tokens, counted natively, after a first wording reached 3,405 (commit [`94a697a`](https://github.com/AngKS/Layer/commit/94a697a)). So the compact prompt is told three blocks (image gallery, profile header, empty state) and none of the six components, and on-device voice is told only the image gallery among blocks. The owner's case needed the gallery first (design doc, call 16).

### Added leaves and text follow their container

Two fixes came from the owner's screenshot. An added image kept the catalogue's 333 pt width in a 353 pt column, and the bio was centred under a leading title (design doc, 2026-11-30). Claude stated both fixes to the owner, who didn't object (project notes, 2026-11-30). A leaf added to a laid-out container now takes the generated sizing. Text in a laid-out container takes the container's alignment, in generated screens too, and the kinds golden moved on purpose (commit [`cea70b9`](https://github.com/AngKS/Layer/commit/cea70b9)).

### One tab bar per screen, merged rather than lost

Claude ruled that a tab bar lives on its screen's root, always pinned, one per screen (design doc, calls 12 and 19). Asking for a second one selects the first and says so. A second one brought by a file, a model, or an import joins the first, up to five tabs, and a diagnostic names any tab dropped (commit [`a303361`](https://github.com/AngKS/Layer/commit/a303361)).

## Known limits and open questions

As of 2026-12-06:

- The timed recipe benchmarks never ran. `RecipeBenchmarkTests` compiles, but the "draw every kind" and "write a large design's code" rows read "not measured". The owner deferred all timed benchmarks, the hosted bake-off, the screen benchmark harness, and the live LM Studio voice check (project notes, 2026-12-01).
- On-device voice has 5 tokens of headroom. One more word in its `@Guide` lists needs a cut elsewhere.
- The six components and six blocks can't be sketched. Each needs new ink analysis from the roadmap.
- The canvas draws stand-ins, not native controls, and the `.token` value binding doesn't exist yet.
- Siri can add the six components but can't place blocks.
- The record shows no device check of the six components and six blocks. The design doc lists one for the owner.
- `PropertySpec` has no "voice may set it" field, though the design doc lists one. Plan 4 left it without a reader.

## Sources

The design docs, plans and benchmarks below were deleted from the repository on 2026-12-06. The links open each one at the last commit that had it. "Project notes" are the notes Claude kept between sessions, which are not in the repository.

- [Component catalogue design doc, 2026-11-30](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-30-component-catalogue-design.md)
- [Component catalogue plan 1, properties](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-30-component-catalogue-1-properties.md)
- [Component catalogue plan 2, recipes](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-30-component-catalogue-2-recipes.md)
- [Component catalogue plan 3, form](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-30-component-catalogue-3-form.md)
- [Component catalogue plan 4, components](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-30-component-catalogue-4-components.md)
- [Magic Pen expansion notes](https://github.com/AngKS/Layer/blob/main/docs/magic-pen-expansion.md)
- [Benchmark `component-catalogue.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/component-catalogue.md)
