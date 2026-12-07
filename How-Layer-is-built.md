Layer was built in three weeks, 2026-11-16 to 2026-12-06, by the owner working with Claude Code: 813 commits, 91 of them merges. The owner decides what to build and approves each design. Claude writes the design docs, plans, code, and tests, often with several subagents working at once. This page describes that process as it was practised, along with the project setup, the lint rules, and the path from a commit to TestFlight. It is for anyone who wants to contribute or to understand why the history looks the way it does.

## How it works

### The project

[`project.yml`](https://github.com/AngKS/Layer/blob/main/project.yml) is the source of the Xcode project. Run `xcodegen generate` after you add or remove files. The generated `Layer.xcodeproj` is committed, so a clone opens without XcodeGen. The file sets these things.

- Four targets: the `Layer` app, the `LayerThumbnails` Quick Look extension, `LayerTests`, and `LayerUITests`.
- iOS 27.0 as the deployment target, iPad only (`TARGETED_DEVICE_FAMILY: 2`), and Swift 6.0 as the language mode, so strict concurrency checking is on everywhere.
- Two packages: A2UI, pinned by revision `07735d6a`, and `SwiftLintPlugins` at exactly 0.65.1. The SwiftLint build plugin runs in all four targets.
- The version: `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION`, shared by the app and the extension. On 2026-12-06 they are 0.3.0 and 6.
- The scheme: Debug for run and test, Release for profile and archive, and the two test plans.

### From idea to main

A feature moves through these steps.

1. The owner asks for something. Claude brainstorms options with them and records the owner's choices.
2. Claude writes a design doc. The owner approves it, often after reading Claude's own calls listed in it.
3. Claude writes one or more plans, task by task, each step test first.
4. Subagents build the plans in lanes. Each lane has its own branch, git worktree under `.claude/worktrees`, simulator named after it (for example "Layer iPad Pro 11 (catalogue)"), and DerivedData folder.
5. Lanes merge into the feature branch. The full UI suite runs once per merge.
6. One review of the whole branch, then a fix wave.
7. With the owner's go, the branch merges into main and is pushed. Testing and installing on the iPad happen from main.
8. Claude deletes the lane's worktree, branch, simulator, and DerivedData.

```mermaid
flowchart LR
	A[Owner's ask] --> B[Design doc approved]
	B --> C[Plans]
	C --> D[Lanes in worktrees]
	D --> E[Feature branch]
	E --> F[Review and UI suite]
	F --> G[Main]
	G --> H[Xcode Cloud and the iPad]
```

The merge commits carry the story. The semantic tree, for example, ran as six plans across lanes named `st2/lane-b` to `st6/lane-c`, and merged as [`8487674`](https://github.com/AngKS/Layer/commit/8487674), version 0.3.0 (6), on 2026-11-25.

### Lint

[`.swiftlint.yml`](https://github.com/AngKS/Layer/blob/main/.swiftlint.yml) covers `Layer`, `LayerTests`, `LayerUITests`, `LayerThumbnails`, `SiriAIPreview`, and `Tools`. It turns on 47 opt-in rules. Lines warn at 160 columns and fail at 250, except string literals of 40 or more characters and raw strings. The size limits sit at the codebase's largest file, type, and function on 2026-12-06: 2,200 lines a file, 1,800 a type body, 150 a function body, complexity 45, and 10 parameters. The custom rule `no_comments` matches any `//` or `/*` comment except `// swift-tools-version`, at error severity. A comment in Swift fails the build.

`swiftlint lint --quiet` at the repo root must print nothing, and builds must show no warnings.

### Xcode Cloud and TestFlight

The Xcode Cloud workflow builds and archives for iOS, and reports to GitHub as check runs. Two scripts in [`ci_scripts`](https://github.com/AngKS/Layer/tree/main/ci_scripts) run there.

- [`ci_post_clone.sh`](https://github.com/AngKS/Layer/blob/main/ci_scripts/ci_post_clone.sh) copies the committed `plugins.json` and `macros.json` into `~/Library/org.swift.swiftpm/security`. They trust A2UI's schema plugin, the swift-json-schema macro, and the SwiftLint build plugin at their pinned commits.
- [`ci_post_xcodebuild.sh`](https://github.com/AngKS/Layer/blob/main/ci_scripts/ci_post_xcodebuild.sh) runs only for an App Store signed build. It deepens the clone by 10 commits and writes `TestFlight/WhatToTest.en-US.txt`: the build number, branch, and short commit, then the subjects of the last 8 commits that are not merges.

## Why it is built this way

### The project file is generated from project.yml

`project.yml` has been there since the first commit ([`2eaf70d`](https://github.com/AngKS/Layer/commit/2eaf70d), 2026-11-16). The record does not say who chose XcodeGen or what else was weighed. A likely reason, and it is an inference: a short YAML file merges cleanly when several lanes add files at once, where a hand-edited `.pbxproj` conflicts. The README asks contributors to regenerate after adding or removing files.

### Swift 6 strict concurrency is on, and its runtime checks bite on a device

The project uses the Swift 6 language mode from the start, so the compiler checks actor isolation and the runtime checks it again. The record does not say who chose it. The runtime check mattered on 2026-11-18, the first time voice mode ran on the iPad. Tapping the phone button crashed the app. A closure written inside a `@MainActor` class and handed to `AVAudioEngine`'s tap was taken for the main actor's, and Swift 6 trapped when the engine called it on its own thread (project notes, 2026-11-18). Claude now builds such closures in a `nonisolated` function and marks them `@Sendable`. The same discipline shows in the Siri code, where `OneAnswer` and `FirstToFinish` guard their state with `OSAllocatedUnfairLock`.

### The owner raised the floor to iOS 27

Documents first used `ReferenceFileDocument` because the minimum was iPadOS 26.6. On 2026-11-17 the owner said "let's target our app for iOS27 from now on" (project notes, 2026-11-17), and the deployment target moved to 27.0 (commit [`6c1cbfc`](https://github.com/AngKS/Layer/commit/6c1cbfc)). Moving to iOS 27's `Document` protocol was left as a separate decision for the owner.

### A design doc comes before the plan, and the plan before the code

Each large feature has a design doc and plans: voice mode, Pencil push-to-talk, rotation, groups and layers, the zoom ruler, the semantic tree, and the component catalogue. Seven design docs and sixteen plans survive in git history before commit [`c631637`](https://github.com/AngKS/Layer/commit/c631637). Each plan opens with the instruction to build it with subagent-driven development. The owner set the order for the semantic tree: design doc, then a plan, then subagent-driven development (project notes, 2026-11-23). The doc lists Claude's own calls, 21 of them for the semantic tree, so the owner can see and overrule them before any code exists.

### Each lane gets its own worktree and simulator

Parallel lanes need isolation. A shared checkout lets one lane's build pick up another's half-written file. A shared simulator lets one test suite's window or document change the next one. So each lane has its own worktree, simulator, and DerivedData. Two things are still shared. Every worktree shares `git stash`, and two lanes once popped each other's stashes, so lanes never use `git stash pop`. The session's scratch folder is shared too, so each lane writes into a subfolder of its own (project notes, 2026-11-26). Timed runs also check a `MEASURING` flag in the same command that starts `xcodebuild`, after one lane printed the flag, built anyway, and spoiled another lane's timing.

### Merge to main before testing or installing

After the voice mode work, the owner said "merge to main before you run any tests/load to ipad" (project notes, 2026-11-18). The record does not give the reason. Since then, fixes merge into main first, and tests and installs run from main. Pushing still waits for the owner's word.

### The overnight audit checked the whole app

On 2026-11-22 the owner asked Claude to "go through the full application, run e2e tests, optimisation checks, vet through all implicit and explicit state machines and iron out any race conditions, performance loss, bad implementations" and to have main ready for the iPad by morning (project notes, 2026-11-22). Claude ran audits by area, then seven fix branches: generation, documents, voice, canvas chrome, two finishing branches, and a pill test. Each branch had its own review and scoped re-reviews. The audit made 56 rulings. Its biggest change was in `DesignStore`: each concurrent edit got its own identity and undo step, so ending a drag never ends a generation. The result was build 0.2.0 (4) at [`525477c`](https://github.com/AngKS/Layer/commit/525477c): 1,009 unit tests green twice, 29 of 31 UI tests passing with the two known failures, and a 65-item device checklist. November 22 has 189 commits, the most of any day.

### Performance is reviewed with numbers, then fixed with counters

There were three performance passes. The first followed an iPadOS audit on day one (commit [`f9feb40`](https://github.com/AngKS/Layer/commit/f9feb40), 2026-11-16). The second, on 2026-11-23, was a read-only code review that ranked findings by what you feel on an iPad mini, plus a benchmark. The benchmark alternated runs of the old and new builds in two detached worktrees, three runs each. The new main used 11.7% less CPU time and 12.2% less clock time (decision log [`2026-11-23-performance-review/benchmark.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/benchmark.md)). Each fix then got a DEBUG counter and a test that failed before the fix. For example, a selected group formed about 100 turn sessions over 50 frames before the fix and 1 after (decision log [`2026-11-23-performance-review/fixes.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/fixes.md)). The third was the semantic tree's sweep, held to budgets such as a p95 under 16 ms for one edit on a 100-node screen (benchmark [`semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md)).

### Speed over ceremony during a build

The subagent ceremony had grown: planner notes, pre-flight scans, a review seat per task, ledger lines, and report files. Mid-build on 2026-11-30, the owner said "please speed up building, and stop writing markdown or adding to progress", then "just keep going, write test, implement and test", and later "just defer benchmark all the way" (project notes, 2026-11-30). Since then a build runs TDD in large batches. Implementers reply with a short status instead of writing reports. There are no ledgers or new plan docs, independent work runs in parallel lanes, and one review of the whole branch comes at the end. The component catalogue was built this way: 84 commits, then a three-part review that led to 23 fixes, merged and pushed as [`4e34359`](https://github.com/AngKS/Layer/commit/4e34359) on 2026-12-01.

### The full UI suite runs once per merge

Running every UI test in every task cost about 18 minutes each time. On 2026-11-24 the owner chose "UI suite at merge" (project notes, 2026-11-24). See [Testing and benchmarks](Testing-and-benchmarks) for how failures are compared.

### Clean code: no comments and no leftover docs

On 2026-12-06 the owner set a rule for Layer: no comments in code or config, no docs nobody asked for, every task's scratch files deleted at the end, and every touched file linted. The owner then asked Claude to delete the old docs, strip every comment, set up a linter, and add a hook (project notes, 2026-12-06). The commits did that in order.

1. [`c631637`](https://github.com/AngKS/Layer/commit/c631637) removed 43 files: benchmark write-ups, decision logs, and the design docs and plans. `docs/automation.md`, `docs/magic-pen-expansion.md`, and the READMEs stayed.
2. [`5900ec3`](https://github.com/AngKS/Layer/commit/5900ec3) and [`0bfb4e7`](https://github.com/AngKS/Layer/commit/0bfb4e7) removed every comment from the Swift sources, scripts, `project.yml`, and `.gitignore`.
3. [`4aa4d59`](https://github.com/AngKS/Layer/commit/4aa4d59) applied SwiftLint's autocorrections and fixed the build where they broke it.
4. [`9cf6d71`](https://github.com/AngKS/Layer/commit/9cf6d71) added `.swiftlint.yml` and the build plugin in all four targets, and trusted the plugin for Xcode Cloud.

`no_comments` is at error severity so a comment can't slip in as a warning. The size limits are set at the largest existing code, so they stop growth without flagging what is there. A local Claude Code hook, not committed, flags comments only on lines added since `HEAD` after each edit and at the end of a turn. A few facts lived only in the removed `project.yml` comments. A2UI is pinned by revision because its Swift API is pre-1.0. Layer imports only `A2UISwiftCore` and `BasicCatalog`. The local network exception in App Transport Security is for LM Studio.

### SwiftLint's autocorrect is checked by building every target

Several autocorrections produced code that does not compile (project notes, 2026-12-06).

- `redundant_self` turned `self.map` on an optional weak `self` into a bare `map`.
- `redundant_type_annotation` removed a `: BlockSpec` that breaks a type inference cycle in the catalogue.
- `empty_count` rewrote `.count == 0` on an actor that is not a collection.
- `redundant_void_return` removed `-> Void` from closures that need it, so it is limited to functions (`include_closures: false`).
- `superfluous_else` wrote `}return ""`, and `self_binding` left a stale name in use.
- `prefer_key_path` inside `#expect(x.f(\.k))` doesn't compile, so such calls move into a local first.

These rules are off or narrowed. After any `swiftlint --fix`, build every target before you trust it.

### Xcode Cloud trusts the plugins instead of skipping validation

Xcode Cloud failed on [`8487674`](https://github.com/AngKS/Layer/commit/8487674) with "Plugin A2UISchemaGeneratorPlugin from package A2UISwiftCore must be enabled before it can be used". No one can click Trust & Enable on a CI machine. The quick fix is a default that skips plugin validation. The owner asked instead, "instead of disabling a check, how can i enable it" (project notes, 2026-11-26). The owner clicked Trust & Enable in Xcode, and Claude copied the two trust files Xcode wrote into `ci_scripts`, where `ci_post_clone.sh` puts them in place (commit [`8d92b8d`](https://github.com/AngKS/Layer/commit/8d92b8d)). The cost is upkeep. When A2UI's revision, swift-json-schema's version, or SwiftLint's version changes, the owner trusts it again in Xcode and the files are copied again.

### TestFlight notes come from commit subjects

The commit subjects in Layer are written as full sentences about behaviour. Claude made `ci_post_xcodebuild.sh` turn the last 8 into TestFlight's "What to Test" notes, so a tester sees what changed with no extra writing (commit [`ad4dffc`](https://github.com/AngKS/Layer/commit/ad4dffc), 2026-11-17).

### Versions live in project.yml and move with each build for the iPad

Both targets read `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` from `project.yml`, so the app and its extension never disagree. The build number has risen with each build meant for a device or TestFlight.

- 0.1.0 (1), 2026-11-16: the first archive. App Store Connect rejected it for trademarks in intent text.
- 0.1.0 (2), 2026-11-17: the trademark fix and Xcode Cloud setup.
- 0.2.0 (3), 2026-11-18: voice mode.
- 0.2.0 (4), 2026-11-22: rotation and the overnight audit.
- 0.2.0 (5), 2026-11-23: groups, the zoom ruler, typed screen edits, and performance fixes.
- 0.3.0 (6), 2026-11-25: the semantic tree. Older `.layer` files are refused, and the minor version moved with it.

### Each branch cleans up after itself

Overnight runs left worktrees, simulators, and test results behind, and each simulator holds 3 to 4 GB. On 2026-11-22 the owner said "make sure to delete downloaded runtimes/build caches/simulatros after each use to prevent space clogs" (project notes, 2026-11-22). When a branch's work is merged, Claude deletes its simulator, its DerivedData, its worktree, the branch, and any scratch result bundles or baseline worktrees, then runs `xcrun simctl delete unavailable`. Claude asks before it removes a simulator runtime it did not download. The clean-code rule of 2026-12-06 extends this to plans, notes, logs, and screenshots.

### Researchers do their own research

On 2026-11-17 a research run used six researchers. One split its topic across seven sub-researchers. Their reports went to the wrong session. The shared web search budget ran out, and two other researchers had their searches blocked (project notes, 2026-11-17). Claude now tells each researcher to do the work itself and keeps the number of web-heavy researchers small.

## Known limits and open questions

These items are open as of 2026-12-06.

- The Xcode Cloud workflow builds and archives but runs no tests, per the record of 2026-11-25. The `CI` test plan exists for local runs and scripts.
- The full unit suite is never all green on main. Every full run fails 3 to 7 timing tests that pass alone.
- Command-line builds on a new Mac stop at the plugin trust prompt until each plugin is trusted. The README's `-skipPackagePluginValidation` gets past it locally.
- Bumping A2UI, swift-json-schema, or SwiftLint breaks Xcode Cloud until the trust files are copied again.
- The no-comments hook is local to the owner's machine. On another machine only the SwiftLint rule enforces the rule.
- The deleted design docs, plans, benchmarks, and decision logs exist only in git history before [`c631637`](https://github.com/AngKS/Layer/commit/c631637).
- Moving documents from `ReferenceFileDocument` to iOS 27's `Document` protocol is still the owner's call to make.

## Sources

The design docs, plans and benchmarks below were deleted from the repository on 2026-12-06. The links open each one at the last commit that had it. "Project notes" are the notes Claude kept between sessions, which are not in the repository.

- [Performance review benchmark, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/benchmark.md)
- [Performance review fixes, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/fixes.md)
- [Benchmark `semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md)
