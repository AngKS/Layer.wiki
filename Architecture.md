This page is a map of Layer's code. It names the targets, the frameworks and the folders, shows how one change travels from your hand to the saved file, and explains the few choices that shape every other part. Each section links to the page that covers its part in depth.

## The stack

Layer is one iPad app with one extension and two test bundles. `project.yml` defines them, and XcodeGen makes `Layer.xcodeproj` from it.

| Target | Type | What it is |
| --- | --- | --- |
| `Layer` | Application | The app, iPadOS 27 and later |
| `LayerThumbnails` | App extension | The Quick Look extension that draws a design's thumbnail in Files |
| `LayerTests` | Unit tests | Tests hosted in the app |
| `LayerUITests` | UI tests | Tests that drive the app in an iPad simulator |

The code is Swift 6 with strict concurrency checks. It uses these Apple frameworks:

- SwiftUI for every view, and UIKit where SwiftUI has no equivalent.
- PencilKit for ink and the Magic Pen.
- Foundation Models for Apple Intelligence, and for the hosted models, which plug into the same `LanguageModelSession`.
- Speech and AVFAudio for voice.
- App Intents and Core Spotlight for Siri, Shortcuts and search.
- Core Text to measure text for the layout engine.
- Image Playground to make pictures for image elements.

Two packages come from outside Apple:

- [A2UI](https://github.com/a2ui-project/a2ui), pinned to one commit. Layer uses its `A2UISwiftCore` and `BasicCatalog` products only to read and check A2UI at the import boundary.
- SwiftLintPlugins 0.65.1, which runs SwiftLint in every build.

## One design, one model, one store

Layer is a document-based app. `LayerApp` opens each `.layer` file through a `DocumentGroup` with `LayerDocument`, a `ReferenceFileDocument`. Each open document gets one `AppModel`, made once for the document's window.

`AppModel` ([Layer/App/AppModel.swift](https://github.com/AngKS/Layer/blob/main/Layer/App/AppModel.swift)) holds what the window shows: the tool, the selection, the panels, the conversions under way, and the voice call. It owns one `DesignStore`.

`DesignStore` ([Layer/Model/DesignStore.swift](https://github.com/AngKS/Layer/blob/main/Layer/Model/DesignStore.swift)) owns the design. The design is a `TreeContent`: a list of screens, each with a root `LayerNode`, plus the open canvas and the design's settings. Every write goes through the store, which tidies the tree, lays it out, records an undo step and hands the result to the document to save. [Semantic tree and layout engine](Semantic-tree-and-layout-engine) explains the tree. [Edits and undo](Edits-and-undo) explains the steps.

## How a change travels

Every way of changing a design ends in the same store, so every feature reads the same tree and every change undoes the same way.

```mermaid
flowchart LR
	A[Pencil and finger] --> D[AppModel]
	B[Voice and Squeeze to Talk] --> D
	C[Siri and Shortcuts] --> D
	D --> E[DesignStore]
	E --> F[Tree rules and layout engine]
	F --> G[Canvas, panels and code]
	E --> H[.layer document]
```

- **Pencil and finger.** The Magic Pen's strokes become nodes through `SketchEngine` and `SketchLanding`. Finger drags, turns and taps edit the selection. See [Magic Pen](Magic-Pen) and [Canvas and editing tools](Canvas-and-editing-tools).
- **Voice.** `VoiceAgent` describes the canvas to a model, and the model calls `VoiceToolbox` tools that write through the store. See [Voice mode and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk).
- **Siri and Shortcuts.** An intent finds the design's `AppModel` through `OpenDesigns`, opens it if it is closed, and edits it in one step. See [Siri and Shortcuts](Siri-and-Shortcuts).
- **Generation.** `ScreenGenerator` streams a model's outline, and `GenerationWriter` merges it into the tree with `TreeReconciler`. See [Screen generation](Screen-generation).
- **Out of the store.** The canvas draws each node, the **Layers** panel lists the tree, and `SwiftUICodeGenerator` prints it as code. See [Component catalogue](Component-catalogue) and [SwiftUI code export](SwiftUI-code-export).

## Where the code lives

The app's 251 Swift files sit in these folders under `Layer/`:

| Folder | Files | What it holds |
| --- | --- | --- |
| `Components` | 44 | The component catalogue: each kind's properties and SwiftUI recipe, and the blocks |
| `Tree` | 41 | `LayerNode`, the tree rules, the layout engine, the index, the reconciler and the validator |
| `Model` | 33 | `DesignStore` and its verbs, selection, groups, rotation and the undo history |
| `Chrome` | 26 | The panels and controls around the canvas: top bar, **Format**, **Layers**, **Library**, settings |
| `Voice` | 23 | Microphone, speech recognition, the voice call, the agent and its tools, Squeeze to Talk |
| `Canvas` | 17 | The canvas views, ink, the Magic Pen canvas, selection and gestures |
| `Sketch` | 17 | Stroke analysis, the rules, the model interpreters and screen generation |
| `Intents` | 12 | App Intents, entities, App Shortcuts and Spotlight indexing |
| `App` | 8 | `LayerApp`, `AppModel` and the generation writer |
| `Document` | 7 | `LayerDocument` and the `.layer` package |
| `A2UI` | 6 | A2UI import, export and streaming |
| `Code` | 6 | The SwiftUI code generator and the recipe printer |
| `Debug` | 6 | Launch-argument demos for UI tests and screenshots, in Debug builds only |
| `Providers` | 5 | Hosted model clients, the model choice and the Keychain store for keys |

To count them again:

	for d in Layer/*/; do echo "$(find $d -name '*.swift' | wc -l) $d"; done

Outside `Layer/`, `Tools/` holds macOS command-line harnesses that benchmark the models on sketches, screens and voice, and `Tools/VoiceCallModel` holds the TLA+ model of a voice call. See [Testing and benchmarks](Testing-and-benchmarks).

## Why it is built this way

### One tree that every feature writes

Layer started with a list of elements per screen, then one flat list, and moved to one nested tree on 2026-11-25. The tree holds layout as data, so a row stays a row when the Magic Pen, voice, Siri or a model edits it, and the code export prints the same rows. [Semantic tree and layout engine](Semantic-tree-and-layout-engine) has the history and the measurements.

### Rules decide first, and a model breaks only close calls

Fixed shape rules read a clear sketch in microseconds and were right more often than the on-device model in the first tests. A model is asked only when the rules are unsure: the best reading scores under 0.65, or the next one is within 0.15 of it. The same idea runs through the app: a model never picks a number, and Layer checks and fixes what a model writes. See [Magic Pen](Magic-Pen) and [Screen generation](Screen-generation).

### Components are data, read by every part

Each kind of element declares its properties and its SwiftUI recipe once, in the catalogue. The canvas, the **Format** panel, the code export, the outline, A2UI and Siri all read that entry, and tests check that the canvas and the code agree. See [Component catalogue](Component-catalogue).

### Every input ends as one undo step

A drag, a spoken command, a Siri action and a generation can run at the same time. Each is its own edit and its own named undo step, so Undo takes back one thing you did and nothing else. See [Edits and undo](Edits-and-undo).

### Apple Intelligence first, hosted models as a choice

The on-device model is the default, so Layer works with no account and no network. Anthropic, OpenAI and LM Studio plug into the same Foundation Models session, so each feature asks one kind of session whatever model is behind it. See [Model providers](Model-providers).

### A document per design

Designs are ordinary files that Files, iCloud Drive and Quick Look understand. Siri reaches a closed design by opening it through the same document browser you use. See [Documents and iCloud](Documents-and-iCloud).
