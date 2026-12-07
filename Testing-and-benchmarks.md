Layer is tested at four levels: unit tests hosted in the app, UI tests that drive it in an iPad simulator, macOS command-line tools that measure the language models, and a TLA+ model of voice calls. A short list of things only shows on a real iPad. This page is for engineers who run or change the tests. It explains what each suite covers, how to run it, which failures are old, and why the model benchmarks run outside the simulator.

## How it works

### Unit tests

[`LayerTests`](https://github.com/AngKS/Layer/tree/main/LayerTests) uses Swift Testing. On 2026-12-06 it has 177 Swift files (164 test files at the top level and 13 helpers in `Support`) with 2,723 `@Test` functions in 258 `@Suite`s. 42 of those tests take `arguments:`, so a run executes more cases than that. You can count them yourself:

	find LayerTests -name '*.swift' | wc -l
	grep -rE '^\s*@Test' LayerTests | wc -l
	grep -rE '@Test\(.*arguments' LayerTests | wc -l

The suite has grown with each feature: 86 tests on 2026-11-16, 313 on 2026-11-18, 1,009 after the overnight audit on 2026-11-22, and 1,297 on 2026-11-23 (project notes and the performance review fixes, 2026-11-23).

The tests run inside the app, with `@testable import Layer`. `AppSettings.isRunningUnitTests` checks `XCTestBundlePath`, and the app swaps out side effects under it, such as Spotlight, which becomes `NoSpotlight`. [`LayerTests/Support`](https://github.com/AngKS/Layer/tree/main/LayerTests/Support) holds builders for trees (`TreeBuilders.swift`), a pixel reader (`Picture.swift`), and `IntentMetadata.swift`, which reads the compiled `Metadata.appintents` so a test can check what Siri will see.

### Goldens

[`LayerTests/Goldens`](https://github.com/AngKS/Layer/tree/main/LayerTests/Goldens) holds 86 recorded outputs. They pin the canvas, the code, and the interchange formats.

- `Canvas/*.png`: 63 pictures, one per kind and look, drawn with `ImageRenderer` at scale 1. `RecipeGoldenTests` compares them byte for byte and names the first pixel and channel that differ.
- `Code/*.swift.txt`: generated SwiftUI for the showcase designs, in exact and structure layouts, and `DesignTokens-standard.swift.txt`.
- `DesignLayout-*.json`: Get Design Layout's output, including `DesignLayout-edges.json`, which pins numbers at the edges (±1e12, 1e308, negative zero, NaN, and infinity).
- `A2UI-kinds.jsonl`, `CanvasPicture-kinds.txt`, `ComponentKinds.txt`, `Code-kinds.txt`, `NaturalSizes.txt`, and `SketchReadings.txt`.

To record new goldens, set the matching environment variable to a folder, with xcodebuild's `TEST_RUNNER_` prefix: `LAYER_RECORD_RECIPES`, `LAYER_RECORD_CODE`, `LAYER_RECORD_LAYOUT`, `LAYER_RECORD_PROPERTIES`, `LAYER_RECORD_KINDS`, `LAYER_RECORD_READINGS`, or `LAYER_RECORD_DESIGN`.

### Fixtures

[`LayerTests/Fixtures`](https://github.com/AngKS/Layer/tree/main/LayerTests/Fixtures) holds three kinds of input.

- 188 sketch fixtures, one JSON file per sketch, named by kind and noise: `button_clean_1.json`, `button_jittered_1a.json`, `button_noisy_1.json`, and pairs such as `checkbox_radio_checkbox_1.json` for close calls. `Tools/SketchBenchmarkHarness/run.sh generate` writes them.
- `A2UI/`: the A2UI project's official examples, with their `NOTICE.md`.
- `Designs/`: four whole designs used by the first milestone and structure tests.

### UI tests

[`LayerUITests`](https://github.com/AngKS/Layer/tree/main/LayerUITests) has 60 XCUITest methods in 5 files: `SketchFlowUITests` (46), `VoiceModeUITests` (10), `A2UIImportUITests` (2), `ShareA2UIUITests` (1), and `CanvasBenchmarkUITests` (1). They expect a landscape iPad simulator with the app full screen. Most launch with `-convertsAutomatically NO`, so a test decides when the Magic Pen converts. Some add `-fingerDraws NO`. Two use the demo script in `Layer/Debug`: `-LayerDemo all -LayerDemoEnd code` and `-LayerDemo screen,closeCall`.

`SketchFlowUITests.showsInk(near:)` reads a screenshot's pixels to check where ink is drawn. A tap that finds a drawing does not prove it is drawn there.

### Test plans

The scheme has two test plans in [`TestPlans`](https://github.com/AngKS/Layer/tree/main/TestPlans).

- `Layer.xctestplan` is the default. It runs `LayerTests` and `LayerUITests`.
- `CI.xctestplan` runs `LayerTests` only and sets `LAYER_CI=1`. `SiriIntentsLiveTests` is disabled when `LAYER_CI` is set, because it opens real designs through the document browser and was flaky on CI simulators.

A typical unit run:

	xcodebuild test -project Layer.xcodeproj -scheme Layer -testPlan CI \
		-destination "platform=iOS Simulator,name=<an iPad simulator>"

### Suites that run only when asked

Some suites are off unless an environment variable is set. Pass each with the `TEST_RUNNER_` prefix.

- `LAYER_BENCHMARK=1` turns on `StoreChangeBenchmarkTests`, `PropertyStoreBenchmarkTests`, the drag frame benchmark, and `CanvasBenchmarkUITests.testCanvasWorkout`, which records CPU, memory, and clock over 5 iterations.
- `LAYER_LMSTUDIO=<model id>` turns on the live checks in `HostedModelTests`, `VoiceAgentLiveTests`, and `ScreenGenerationTests`. They call LM Studio at `localhost:1234`.
- `LAYER_CODE_OUT=<folder>` turns on `GeneratedCodeExportTests`, which writes every generated screen as Swift files.

### Benchmark tools on macOS

[`Tools`](https://github.com/AngKS/Layer/tree/main/Tools) holds three benchmark tools, each in a folder named `*Harness`, that compile Layer's own sources for macOS 27 and run them from the command line.

- `SketchBenchmarkHarness/run.sh` compiles `Layer/Sketch`, the tree, and the components with `swiftc -D DEBUG -parse-as-library -target arm64-apple-macos27.0`. `run.sh generate <folder>` writes the fixtures. `run.sh run <folder> [--model]` scores the rules, and with `--model` the rules plus Apple Intelligence.
- `VoiceBenchmarkHarness/run.sh` compiles `VoiceTools.swift`, `VoiceRules.swift`, and `CanvasPicture.swift`, and records which tools the on-device model calls for each spoken command.
- `ScreenBenchmarkHarness` is a Swift package that pins the same A2UI revision as the app. Its `run.sh` copies the tree, A2UI, prompt, and provider sources into the package and runs `check`, `outline [runs]`, `hosted <model> <outline|a2ui|both> [runs]`, or `rescore <log>`.

[`Tools/Shared`](https://github.com/AngKS/Layer/tree/main/Tools/Shared) holds stubs for the app types the benchmark tools leave out: `ModelPreferences.serverURL` (always `http://localhost:1234/v1`), `Rotation`, `SketchConventions`, and `SystemSymbol`.

### Scripts

[`scripts`](https://github.com/AngKS/Layer/tree/main/scripts) holds three checks.

- `check-flat-model.sh` searches `Layer`, `LayerTests`, `LayerUITests`, and `Tools` for names of the old flat model (`DesignElement`, `DesignScreen`, `TreeProjection`, and others). It prints the count and exits 1 if any are left.
- `check-generated-swiftui.sh` runs `GeneratedCodeExportTests` under the CI plan, then type-checks each written folder with `swiftc -typecheck` for the iOS 27 simulator, 6 folders at a time. It prints "N files typecheck".
- `measure-semantic-tree.sh` runs the budget tests and the canvas workout and prints medians. Before each timed step it waits up to 900 s for the 1-minute load to drop under 20 with no other `xcodebuild` running. `--main <worktree>` measures main beside the branch.

### The voice call model

[`Tools/VoiceCallModel`](https://github.com/AngKS/Layer/tree/main/Tools/VoiceCallModel) is a TLA+ model of `VoiceCall` and `VoiceCommandGate`. `check.sh` installs Java (temurin 25) and TLC (tla2tools 1.7.4) with `mise`, runs TLC on `VoiceCall.cfg`, and reports each of 11 invariants as holds or broken. Among them are `OneCommandAtATime`, `CommandsRunInTheOrderGiven`, `StopDropsTheWaitingCommands`, and `StopLeavesLaterCommandsAlone`. The default bounds are 2 spoken commands, 2 listens, and 1 typed change. `KNOWN_FINDINGS` in the script is empty. The `verify-voice-call` skill in `.agents/skills` maps each model step to its Swift code.

```mermaid
flowchart LR
	A[Change on a lane] --> B[Unit suite and touched UI tests]
	B --> C[Merge into feature branch]
	C --> D[Full UI suite once]
	D --> E[Compare with main's baseline]
	E --> F[Merge to main]
	F --> G[Install on the iPad]
	G --> H[Device checklist]
```

## Why it is built this way

### The models are measured natively on macOS

In the iPad simulator, `SystemLanguageModel.default.availability` reports the model ready, but every call fails with `ModelManagerError Code=1026`, and the app log says there are no assets for `com.apple.modelcatalog` (project notes, 2026-11-16). Worse, the call often hangs instead of failing, so each attempt costs its full timeout: 4 s for a sketch and 5 s for a board name. The same code compiled for macOS on the same Mac works. Claude built the benchmark tools on that finding. Their numbers are why the sketch engine lets rules settle clear sketches and asks the model only about close calls.

The first baseline shows what the sketch tool measures. On 156 fixtures, the rules alone read 86.5% correctly and the rules plus Apple Intelligence 88.5%. The model ran only on the 12.2% of sketches that were close calls, at 392 ms p50 and 728 ms p95 (benchmark [`baseline.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/baseline.md)). `Tools/Shared` exists so each tool compiles only the files it needs.

### Live checks run against LM Studio, not in the default suite

Hosted model tests need a server, a loaded model, and minutes per run. They run only with `LAYER_LMSTUDIO` set. The reference setup is LM Studio on the Mac with `google/gemma-4-26b-a4b` (project notes, 2026-11-18). The first run after the model unloads fails with "Model is unloaded". Run it again. The A2UI reliability work used these checks to move hosted A2UI from 11 to 20 valid screens of 24, while the outline format stayed at 24 of 24, so the outline stayed the default (merge [`82f45c0`](https://github.com/AngKS/Layer/commit/82f45c0), 2026-11-26).

### Goldens are recorded before a change, then held byte for byte

Before the component catalogue rebuilt how kinds are drawn, Claude recorded the canvas, code, natural sizes, and Library as goldens on the old code (merge [`7843c54`](https://github.com/AngKS/Layer/commit/7843c54), 2026-11-30). The new code had to match them exactly. The edge-number golden for Get Design Layout was likewise recorded before the performance sweep rewrote the writer (commit [`27a717f`](https://github.com/AngKS/Layer/commit/27a717f), 2026-11-25). When two lanes changed goldens, the merge took the union and re-recorded none (merge [`40adac4`](https://github.com/AngKS/Layer/commit/40adac4)).

### The CI plan skips the live Siri test

`SiriIntentsLiveTests` drives real designs through the document browser. It failed now and then with `couldNotOpen` on main before any change touched it (commit [`6c1cbfc`](https://github.com/AngKS/Layer/commit/6c1cbfc), 2026-11-17). Claude added the CI plan with `LAYER_CI` so a clean machine gets a stable unit run (commit [`ad4dffc`](https://github.com/AngKS/Layer/commit/ad4dffc), 2026-11-17). On 2026-12-06 Claude found that part of the flakiness was cross-talk: the test acted on "the design at the front", which could be another test's fixture. It now names its own design (commit [`f56f026`](https://github.com/AngKS/Layer/commit/f56f026)).

### A TLA+ model checks the voice call's ordering

Voice commands, Pencil listens, typed changes, and "stop" all meet in `VoiceCall` and its gate. Tests sample a few interleavings. TLC checks all of them within the bounds: 885,000 states at 2 listens and 17.9 million at 3 (project notes, 2026-12-06). The model found that a later Pencil listen or typed change could run before a command given earlier, and that "stop" dropped commands sent after it. The fix, with failing tests first, landed in commit [`c891416`](https://github.com/AngKS/Layer/commit/c891416), and all 11 rules now hold (commit [`621ea23`](https://github.com/AngKS/Layer/commit/621ea23)).

### The full UI suite runs once per merge

In subagent builds every task ran the whole UI suite, about 47 tests and 18 minutes on a loaded machine. On 2026-11-24 Claude offered to run it only at merges, and the owner said "yes switch to UI suite at merge" (project notes, 2026-11-24). A task now runs the full unit suite and the UI tests for what it touched. After each merge into the feature branch, the controller runs the full UI suite in a detached worktree at the merge commit and compares its failures with main's. The owner accepted that a UI regression can show up one merge late.

### Only a device shows some failures

The simulator can't exercise every system callback. These findings came from the owner's iPad mini.

- **The phone button crashed on first use** (2026-11-18). A closure written inside a `@MainActor` class and handed to `AVAudioEngine`'s tap is taken for the main actor's, and Swift 6 traps when the engine calls it on its own thread. Nothing in the simulator runs that path. The fix makes such closures in a `nonisolated` function and marks them `@Sendable` (project notes, 2026-11-18).
- **A squeeze handler on `Color.clear` never receives squeezes.** It sits on `Color.black.opacity(0.001)` instead. The simulator's scripted squeeze can't catch the difference.
- **The on-device model ignored `[selected]` in the canvas text.** The prompt now names what the pen points at.
- **Given the other screens, the on-device generator copied them.** It no longer gets the board.
- **A long SwiftUI modifier chain in `CanvasScreen.body` timed out type-checking in Release only.** Build Release before any install.

The overnight audit wrote a device checklist of 65 checks, 8 of them marked priority, for rotation, undo, voice, the canvas, documents, Siri, and performance (decision log [`2026-11-22-audit-device-checklist.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-22-audit-device-checklist.md)). iCloud sync, conflicts, and upload status stay unverified until they run on a device with an iCloud account.

### Failures are compared with main before they are believed

The full unit suite is never all green on main. Every full run fails 3 to 7 timing tests, and each passes alone (project notes, 2026-12-06). Two `OpeningDesignTests` fail every time, and others fail often: `GenerationThroughTheReconcilerTests`, `DesignFileNameTests`, `HostedModelTests`, two `SketchToNodeTests`, and `NewVoiceToolsTests`. The set changes from run to run. So a failure counts as new only after alternating runs (branch, main, branch, main) in a detached worktree of main.

Load makes it worse. With other lanes building (load 80 and up), the CI plan's timing tests failed 9 at a time on main as on the branch (project notes, 2026-11-26). Timed measurements now check a `MEASURING` flag in the same shell command that starts `xcodebuild`, after one lane printed the flag, built anyway, and spoiled another lane's timed run.

## Known limits and open questions

These items are open as of 2026-12-06.

- Two UI tests fail on main: `testMagicPenSketchesBecomeADesignWithCode` and `testTheReferenceDesignFitsTheCanvas`. The cause is not found.
- The two `OpeningDesignTests` timing failures are not investigated.
- XCUITest's `pinch(withScale:velocity:)` never zooms the canvas, and XCUITest can't draw a loop or press two fingers apart. Zoom is tested through the zoom control, and lasso and multi-finger selection through unit tests of the model only.
- After about ten UI suites, or after injected multi-touch, the simulator stops reporting idle and tests wait 60 s per step. Reboot it before debugging the app.
- The first unit run on a freshly erased simulator can time out `eventually` polls, which have a 3 s deadline.
- `check-generated-swiftui.sh` and `measure-semantic-tree.sh` default to simulators named after lanes that cleanup has deleted. Pass `LAYER_SIMULATOR` or `--simulator`.
- No unit test checks intent text for Apple trademarks.
- The benchmark tools have no CI. Their numbers are as fresh as the last time someone ran them, and the owner deferred all timed benchmarks during the component catalogue build.

## Sources

The design docs, plans and benchmarks below were deleted from the repository on 2026-12-06. The links open each one at the last commit that had it. "Project notes" are the notes Claude kept between sessions, which are not in the repository.

- [Audit device checklist, 2026-11-22](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-22-audit-device-checklist.md)
- [Performance review benchmark, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/benchmark.md)
- [Performance review fixes, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/fixes.md)
- [Benchmark `baseline.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/baseline.md)
