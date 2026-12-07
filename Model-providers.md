Layer asks a language model for three things: Magic Pen's close calls and board titles, screen generation, and voice commands, which include Squeeze to Talk and typed screen edits. Apple Intelligence's on-device model is the default. Anthropic, OpenAI and a local LM Studio server can be chosen instead, for new designs or for one design. This page explains how `Layer/Providers` plugs those models into Foundation Models, what each feature asks of a model, and why the temperatures, caps and tests are set as they are.

## How it works

### Who picks the model

Each design picks its own model:

1. `ModelChoice` ([ModelChoice.swift](https://github.com/AngKS/Layer/blob/main/Layer/Providers/ModelChoice.swift)) is a provider id and an optional model id. `ModelChoice.appleIntelligence` has no model id.
2. `ModelPreferences.defaultChoice` is the model for new designs. It lives in user defaults under `defaultModelChoice` and is Apple Intelligence when nothing is saved.
3. A new design saves the default into its file as `CanvasSettings.model` (`LayerDocument.init(model:)`). `CanvasSettings.resolvedModel` falls back to the default when a file has none.
4. `AppModel.modelChoice` reads the open design's resolved model. Magic Pen, screen generation and voice all ask it.

A hosted choice only counts on iPadOS 27.2 or later. `ModelChoice.sketchProvider`, `ScreenGenerator.room(for:)` and `VoiceProfile` each check `HostedLanguageModel.isSupported` and fall back to Apple Intelligence below it.

```mermaid
flowchart LR
    A[Magic Pen, screens or voice] --> B[The design's model choice]
    B --> C[Apple Intelligence on this iPad]
    B --> D[HostedLanguageModel]
    D --> E[HostedModelClient]
    E --> F[Anthropic, OpenAI or LM Studio]
    C --> G[Answer streamed into the session]
    F --> G
```

### Apple Intelligence on the iPad

The on-device model is Foundation Models' `SystemLanguageModel.default`. `AppleIntelligenceInterpreter.readiness` turns its availability into words such as "Apple Intelligence is turned off in Settings." or "The Apple Intelligence model is still downloading." ([AppleIntelligenceInterpreter.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/AppleIntelligenceInterpreter.swift)). `WarmSessions` keeps a prewarmed session for sketches and one for titles.

### Hosted models through Foundation Models

`HostedLanguageModel` ([HostedLanguageModel.swift](https://github.com/AngKS/Layer/blob/main/Layer/Providers/HostedLanguageModel.swift)) is a Foundation Models `LanguageModel` with two capabilities, guided generation and tool calling. A `LanguageModelSession` built on it works like an on-device session, so the same `respond`, `streamResponse` and tool calls reach Anthropic, OpenAI or LM Studio.

The app targets iPadOS 27.0, and models of an app's own need 27.2. The app imports Foundation Models with `@_weakLinked`, and `HostedLanguageModel.isSupported` is `true` only on 27.2 or later.

`HostedModelExecutor.respond(to:model:streamingInto:)` does the translation:

1. It reads the key from `APIKeyStore` and throws `HostedModelError.missingKey` when a provider needs one and has none.
2. `conversation(from:)` turns the session's transcript into a `HostedConversation`: a system text, user and assistant messages, tool calls and tool results.
3. A `GenerationSchema` becomes JSON Schema, and each enabled tool becomes a tool definition.
4. It calls `HostedModelClient.stream` with the session's `maximumResponseTokens` and `temperature`.
5. It forwards answer text as response text and the model's thinking as reasoning, so thinking never lands in a screen's outline.
6. It passes on only the first tool call of an answer. Before handing it on, `readingValuesAsText` rewrites a number or a true or false given for an argument the schema says is text, so `"spacing": 24` reads as `"24"`.

`HostedModelClient.streamingRequest` ([HostedModelClient.swift](https://github.com/AngKS/Layer/blob/main/Layer/Providers/HostedModelClient.swift)) builds one of two request shapes:

| | Anthropic | OpenAI and LM Studio |
|---|---|---|
| Endpoint | `/v1/messages` | `/v1/chat/completions` |
| Key | `x-api-key`, with `anthropic-version: 2023-06-01` | `Authorization: Bearer` |
| Length | `max_tokens`, the caller's cap or 1,024 | `max_completion_tokens`, only when the caller sets a cap |
| Temperature | sent, clamped to 0 to 1 | LM Studio only, when asked |
| Structured answer | a forced tool named `respond` | `response_format` of type `json_schema`, not strict |
| Tools | `disable_parallel_tool_use` | `parallel_tool_calls: false` |

Both stream server-sent events, read by `StreamParser`. Each request has a 60-second timeout, which only fires when the stream goes quiet. Listing models has a 20-second timeout.

Some OpenAI models refuse tools while they reason. When OpenAI answers 400 with a message about `reasoning_effort` and `'none'`, the client asks again with `reasoning_effort: "none"` and remembers that model for the rest of the run.

Failures come back as `HostedModelError`, each with a plain sentence:

- 401 and 403 become `keyRejected`, and 429 becomes `rateLimited`.
- LM Studio that can't be reached becomes `serverUnreachable`, which names its address.
- An LM Studio 4xx that mentions tools becomes `toolsUnsupported`: "This model can't take voice commands. Choose another in Settings."
- A reply stopped at a cap the caller set becomes `replyCutOff`. Anthropic signals it with `stop_reason: "max_tokens"`, the others with `finish_reason: "length"`.

### The three providers

`HostedProvider` ([HostedProvider.swift](https://github.com/AngKS/Layer/blob/main/Layer/Providers/HostedProvider.swift)) has three cases:

- **Anthropic** at `https://api.anthropic.com/v1`, with a key.
- **OpenAI** at `https://api.openai.com/v1`, with a key.
- **LM Studio** at an address you set, `http://localhost:1234` by default. `ModelPreferences.serverURL(for:)` adds `http://` and `/v1` when you leave them out. A key is optional, for servers that ask for one.

`HostedModelClient.models(for:key:)` fetches each provider's model list when you save a key and each time Settings opens. Anthropic's list asks for up to 100 models and shows their display names. OpenAI's list keeps chat families (`gpt-`, `o1`, `o3`, `o4`, `chatgpt-`), drops audio, realtime, image, embedding and similar models, and puts the newest first. LM Studio's list drops embedding models. The lists are kept in user defaults under `knownModels.<provider>`.

LM Studio runs on your own computer over plain HTTP. `Info.plist` allows that only on the local network, with `NSAppTransportSecurity` and `NSAllowsLocalNetworking`. `NSLocalNetworkUsageDescription` tells you why: "Layer connects to LM Studio on your computer when you choose one of its models."

### Keys in the Keychain

`APIKeyStore` ([APIKeyStore.swift](https://github.com/AngKS/Layer/blob/main/Layer/Providers/APIKeyStore.swift)) keeps one generic-password item per provider:

- The service is `kahshin.Layer.model-provider`, and unit tests use a service of their own so they never touch the app's keys.
- The account is the provider's raw value: `anthropic`, `openai` or `lmstudio`.
- Items are `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` and not synchronizable, so they don't sync to iCloud or move to a new device in a backup.
- Saving a blank key removes it.

### What each feature asks of a model

| Feature | Call | On-device options | Hosted options |
|---|---|---|---|
| Magic Pen close call | `decide`: guided generation with one choice from the candidates, and an optional runner-up | greedy, 20 tokens | temperature 0, none for LM Studio |
| Board title | `suggestTitle`: two to four words | greedy, 16 tokens | as Magic Pen |
| Screen generation | streamed text in the outline | compact prompt, default sampling | full prompt, default sampling, 0.5 for A2UI |
| Voice | one tool call at a time through a `DynamicProfile` | compact rules, fewer tools, 200 tokens, greedy, last 2 commands kept | full rules, every tool, last 6 commands kept, 8,192 tokens or 1,024 for Anthropic |

Magic Pen asks a model only when the rules call a sketch close, and gives it 4 seconds (`SketchEngine.readLimit`). A title gets 5 or 6 seconds. A failure or a timeout falls back to the rules' own reading. Screen generation and voice have no time limit of their own beyond the request timeout. See [Screen generation](Screen-generation) for the prompts and readers.

### Temperatures, by provider

Temperatures differ because the providers and features fail in different ways:

| Request | Apple Intelligence | Anthropic | OpenAI | LM Studio |
|---|---|---|---|---|
| Magic Pen and titles | greedy | 0 | never sent | not sent |
| Screen, outline | default | not sent | never sent | not sent |
| Screen, A2UI | not used | 0.5 | never sent | 0.5 |
| Voice | greedy | not sent | never sent | not sent |

### Settings

`ModelSettingsView` ([ModelSettingsView.swift](https://github.com/AngKS/Layer/blob/main/Layer/Chrome/ModelSettingsView.swift)) opens from the gear that `SettingsButton` adds to the document browser's toolbar. It has three kinds of section:

- **Model for New Designs**, a `ModelChoicePicker` menu. It lists Apple Intelligence, then each configured provider's models.
- **Voice**, with the **Squeeze to Talk** toggle and **Show Words in the Pencil Bubble**.
- One section per provider, with LM Studio's server address, a key field, the fetched models and any error. Below iPadOS 27.2 these give way to one line: "Models from Anthropic and OpenAI need iPadOS 27.2 or later."

A design's own model is changed with the same `ModelChoicePicker` in the Magic Pen tab of the Format panel.

### Adding a provider

From the code, a new provider takes one of two routes:

- **Any model for every feature.** Add a `HostedProvider` case with its `name`, `baseURL`, `requiresKey`, `symbol`, `keyPlaceholder` and `keyPage`. Then route it through `HostedModelClient`'s switches: `models(for:key:)`, `authorize`, `streamingRequest`, `StreamParser.events(forLine:)` and the error mapping. An OpenAI-compatible server can share the `.openAI, .lmStudio` branches. The settings section and the picker list every case on their own. Because `HostedLanguageModel` is a `LanguageModel`, the new provider then serves Magic Pen, screens and voice. `HostedProvider.usesOpenAIFormat` exists but nothing reads it, so the switches are where the route is chosen.
- **A sketch reader only.** Conform to `SketchInterpreter` ([SketchInterpreter.swift](https://github.com/AngKS/Layer/blob/main/Layer/Sketch/SketchInterpreter.swift)) with `read(_:)`, `decide(_:)` and `suggestTitle(for:)`, and wrap it in a `SketchProvider` with a `readiness` check and a `makeInterpreter` closure. Such a provider reaches Magic Pen only. Screen generation and voice open a `LanguageModelSession`, so they need a `LanguageModel`.

`HostedModelTests` and `HostedToolCallingTests` check requests and replies against stubbed responses. Tests marked live run against a real LM Studio model when you set `TEST_RUNNER_LAYER_LMSTUDIO=<model id>`.

### Testing Apple Intelligence on a Mac

In the iPadOS Simulator, `SystemLanguageModel.default.availability` reports available, but every call fails with `ModelManagerServices.ModelManagerError Code=1026`. The same code works compiled natively for macOS. So every model measurement runs on a Mac, from three folders under [Tools](https://github.com/AngKS/Layer/tree/main/Tools):

- `Tools/SketchBenchmarkHarness/run.sh` compiles the app's sketch, tree and catalogue sources with `swiftc -target arm64-apple-macos27.0` and scores Magic Pen on the sketch fixtures, with or without the model.
- `Tools/ScreenBenchmarkHarness` is a Swift package. Its `run.sh` copies the app's tree, A2UI, prompt and hosted client sources into the package, links the A2UI SDK, and scores screens on-device or through `HostedModelClient` to LM Studio.
- `Tools/VoiceBenchmarkHarness/run.sh` puts typed commands to the on-device model through the voice rules, tools and canvas picture, with a recorder standing in for the app.

`Tools/Shared` holds stand-ins for the few types the Mac builds can't compile, such as `SystemSymbol`, which needs UIKit.

## Why it is built this way

### Apple Intelligence comes first, and hosted models are optional

The owner's goal from the first day was Apple Intelligence first, with room to add third-party model APIs by key later (project notes, 2026-11-16). The on-device model needs no account, sends nothing off the iPad, and costs nothing per call. A new design uses it unless you choose otherwise, and every feature falls back to it when a hosted model isn't supported.

### Rules settle clear sketches, and the model only close calls

Claude measured the on-device model natively on 2026-11-16 (project notes). As the only reader of sketches described in words, it got 6 of 11 ambiguous shapes right against the fixed rules' 11 of 11, even when given a list of candidates. Attaching the sketch as an image added about 0.4 s and didn't help. On close calls, where a shape sits near a threshold and the screen should decide, it picked the likely meaning 7 of 10 times against the thresholds' 5 of 10. Each call took about 0.3 to 0.45 s. So `SketchEngine` reads every sketch by rules and asks the model only when `isCloseCall` says the top readings are near: confidence under 0.65 or a margin under 0.15 (`SketchConventions`). Claude's note is that a hosted vision model might earn a question on every sketch, but nobody has measured one.

### Hosted providers plug into Foundation Models rather than beside it

Claude built each hosted provider as a Foundation Models `LanguageModel` (commit [`301f51c`](https://github.com/AngKS/Layer/commit/301f51c), 2026-11-17). Everything the app does with the on-device model then works unchanged with a hosted one: sessions, streaming, guided generation and tools. `HostedSketchInterpreter` is the on-device interpreter's prompt and schema with a different model. The cost is the OS version: the framework's executor calls are missing from the iPadOS 27.0 runtime, so hosted models are offered only on 27.2 and later (commit [`301f51c`](https://github.com/AngKS/Layer/commit/301f51c)).

### Each design keeps the model it was made with

The model is saved in the design's file (`CanvasSettings.model`), and a new design starts with the default (commit [`301f51c`](https://github.com/AngKS/Layer/commit/301f51c)). A design with no saved model, such as one made before the setting existed, uses the default. Changing the default later leaves designs that saved a model alone. The Magic Pen tab shows the design's model and changes it, and the sketch engine switches provider while the design is open.

### Keys live only in the Keychain, on this device

Keys never go in user defaults, plists or design files, and they are stored this-device-only, neither synced nor backed up (commit [`301f51c`](https://github.com/AngKS/Layer/commit/301f51c)). A design file shared with someone else carries the model's name but no key.

### LM Studio runs over plain HTTP, on the local network only

LM Studio joined Anthropic and OpenAI on 2026-11-17 as an OpenAI-compatible server at an address you set, with no key needed (commit [`695030a`](https://github.com/AngKS/Layer/commit/695030a)). Its server speaks plain HTTP. The app allows that only on the local network (`NSAllowsLocalNetworking`), so every other request still needs HTTPS. LM Studio is also the test bench for every hosted measurement: it is local, needs no keys, and the voice benchmarks ran on it first (design doc, semantic tree, call 17). Every hosted number in the benchmarks is from `google/gemma-4-26b-a4b` on LM Studio.

### OpenAI is never sent a temperature

OpenAI's reasoning models refuse any temperature but their own, so the client never sends one (commit [`301f51c`](https://github.com/AngKS/Layer/commit/301f51c), in the original code comment). OpenAI is also the provider whose models can refuse tools while reasoning. The refusal surfaced on an iPad, where every voice command to `gpt-6-luna` came back refused, so the client now retries once with reasoning off and remembers the model (commit [`2937001`](https://github.com/AngKS/Layer/commit/2937001), 2026-11-18).

### Magic Pen asks LM Studio for no temperature, and Anthropic for 0

LM Studio used to receive no temperature at all. When the A2UI work began sending one on 2026-11-26, Claude sent Magic Pen's exact requests five times each, at 0 and with none (benchmark [`screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md)). One close call got worse at 0: a pill-shaped outline with an X, which the corpus labels an image, read as a checkbox 5 times out of 5. With no temperature it read as an image 4 times out of 5. Titles were the same either way. So Magic Pen sends LM Studio no temperature, and Anthropic still gets 0 (commit [`2dbfa04`](https://github.com/AngKS/Layer/commit/2dbfa04)).

### A2UI screens are asked for at 0.5

gemma-4 samples at 1.0 by default. At that temperature about one A2UI line in two hundred still broke, and a JSON slip is a sampling slip, so an A2UI screen is asked for at 0.5 (commit [`cc14865`](https://github.com/AngKS/Layer/commit/cc14865)). The first run at 0.5 was 8 of 8 valid against 7 of 8 at the model's own temperature. The outline is asked for with default options, because every outline was already valid.

### On-device voice and Magic Pen are greedy

On the voice benchmark, the model's own sampling gave different answers from run to run, while always taking the likeliest answer gave the same ones every time and scored 28 of 30 against 27 of 30 (benchmark [`voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md), 2026-11-17). Magic Pen used greedy sampling from its first measurements (project notes, 2026-11-16). The record gives no reason beyond the voice numbers. A likely one (inference) is that a sketch read two ways on two tries would feel broken.

### Hosted answers pass on one tool call at a time

LM Studio asked for several tools in one answer even when told not to. The session would run those at once, in no fixed order. `HostedModelExecutor` now passes on only the first, and the model asks for the next once it has the first one's result. After that change, two-part commands ran in the order spoken (benchmark [`voice-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-agent.md)).

### Thinking is kept apart from the answer

Models that think before answering, such as gemma, OpenAI-format `reasoning_content` and Anthropic's thinking, have their thinking forwarded to Foundation Models as reasoning (commit [`695030a`](https://github.com/AngKS/Layer/commit/695030a)). The answer text then holds only the answer. Without the split, a screen reader would see the model's thoughts as lines of the outline (inference).

### Only voice has a reply cap

The 60-second timeout stops only a stream that goes quiet. On 2026-11-26 one hosted voice reply streamed for 585 s and 27,603 tokens, going round in its own answer. The owner chose the cap among four proposed next steps (project notes, 2026-11-27). Claude picked the size from 1,456 voice replies in LM Studio's logs. The longest ordinary reply was 5,224 tokens, a request for a profile page that ended in `createScreen`. The cap is 8,192 for LM Studio and OpenAI, 1.57 times that reply. 4,096 would have cut it off. Anthropic stays at 1,024, what voice was always sent there, because it is asked for no reasoning and some older Claude models take no more than 4,096 (benchmark [`voice-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-agent.md), merge [`a20a823`](https://github.com/AngKS/Layer/commit/a20a823)). Screens and Magic Pen send no cap, as before.

### Apple Intelligence is measured on a Mac

Simulator failures say nothing about the model, since every call fails with error 1026 there (project notes, 2026-11-16). Claude found the same code works compiled for macOS, so the benchmarks compile the app's own sources for the Mac rather than copying prompts into a script. `ScreenPromptWordingTests` pins the prompts word for word, so a wording change can't skip the Mac run unnoticed.

## Known limits and open questions

These items are open as of 2026-12-06:

- Anthropic and OpenAI have never had a live run. Their requests, tool calls, caps and cut-offs are checked against stubbed replies only (benchmark [`voice-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-agent.md)).
- Every hosted number comes from one model, `google/gemma-4-26b-a4b` on LM Studio.
- Apple Intelligence can't answer in the simulator, so UI tests never exercise a real model. Model timings come from a Mac.
- Anthropic requests always carry `max_tokens`, so Magic Pen and screens on Anthropic stop at 1,024 tokens. A screen cut off there ends without an error (inference from `HostedModelClient`).
- Hosted screens have no cap. A runaway screen reply would run until the model stops or the stream goes quiet for 60 seconds (inference from the code).
- Hosted models need iPadOS 27.2. Below it, every feature uses Apple Intelligence, and a design set to a hosted model shows its name but reads sketches on-device.
- Live audio to OpenAI's Realtime API is not started. Voice turns speech into text on the iPad first (project notes).
- Whether a hosted vision model should read every sketch, not only close calls, is unmeasured.
- `HostedProvider.usesOpenAIFormat` is declared and never read.

## Sources

The design docs, plans and benchmarks below were deleted from the repository on 2026-12-06. The links open each one at the last commit that had it. "Project notes" are the notes Claude kept between sessions, which are not in the repository.

- [Semantic tree design doc, 2026-11-23](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-23-semantic-tree-design.md)
- [Benchmark `screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md)
- [Benchmark `voice-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-agent.md)
- [Benchmark `voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md)
