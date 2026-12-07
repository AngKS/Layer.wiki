Layer is an iPad app for wireframing app screens with Apple Pencil. You sketch rough boxes and squiggles, and Layer turns them into real screens, buttons, text and images. You can also describe a screen in words, change it by voice, or build it from Siri and Shortcuts. Every screen exports as SwiftUI code.

This wiki explains how Layer works and why it is built the way it is. It is for engineers who will read or change the code. Each feature page has a short video of the flow, a walk through the code, and the decisions behind it, with links to the commits and design docs they came from.

Layer is written in Swift 6 for iPadOS 27, with SwiftUI and PencilKit. It was built between 2026-11-16 and 2026-12-06 by its owner working with Claude Code.

## The main flows

Each video follows one flow through the code, with screenshots from the app running in the iPad simulator.

| Flow | Video | Page |
| --- | --- | --- |
| Sketch a screen with the Magic Pen | [GIF](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/magic-pen.gif), [MP4](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/magic-pen.mp4) | [Magic Pen](Magic-Pen) |
| Select, group, turn and arrange | [GIF](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/canvas-editing.gif), [MP4](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/canvas-editing.mp4) | [Canvas and editing tools](Canvas-and-editing-tools) |
| Generate a screen from words | [GIF](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/screen-generation.gif), [MP4](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/screen-generation.mp4) | [Screen generation](Screen-generation) |
| Change a design by voice | [GIF](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/voice-squeeze.gif), [MP4](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/voice-squeeze.mp4) | [Voice mode and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk) |
| From a catalogue entry to SwiftUI | [GIF](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/catalogue-to-code.gif), [MP4](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/catalogue-to-code.mp4) | [Component catalogue](Component-catalogue), [SwiftUI code export](SwiftUI-code-export) |
| Edit a design from Siri | [GIF](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/siri-shortcuts.gif), [MP4](https://raw.githubusercontent.com/wiki/AngKS/Layer/videos/siri-shortcuts.mp4) | [Siri and Shortcuts](Siri-and-Shortcuts) |

## Pages

Start with [Architecture](Architecture) for a map of the code. Then read the page for the part you will change.

**Features**

- [Magic Pen](Magic-Pen): how rough strokes become elements, and why rules decide before a model does.
- [Canvas and editing tools](Canvas-and-editing-tools): touch handling, selection, groups, rotation, the panels and the zoom ruler.
- [Screen generation](Screen-generation): from a sentence to an editable screen, through the outline and A2UI readers.
- [Voice mode and Squeeze to Talk](Voice-mode-and-Squeeze-to-Talk): calls, the Pencil Pro squeeze, typed screen edits and the voice agent's tools.
- [Siri and Shortcuts](Siri-and-Shortcuts): the 43 App Intents and how they open and edit designs.

**Systems**

- [Semantic tree and layout engine](Semantic-tree-and-layout-engine): the one nested model every feature reads and writes.
- [Edits and undo](Edits-and-undo): how concurrent edits each become their own undo step.
- [Component catalogue](Component-catalogue): one entry per kind, with its properties and SwiftUI recipe.
- [SwiftUI code export](SwiftUI-code-export): how a screen becomes SwiftUI source that compiles.
- [Model providers](Model-providers): Apple Intelligence, Anthropic, OpenAI and LM Studio.
- [Documents and iCloud](Documents-and-iCloud): the `.layer` package, file names, thumbnails and iCloud.

**Engineering**

- [How Layer is built](How-Layer-is-built): the project setup, the process from idea to main, lint and Xcode Cloud.
- [Testing and benchmarks](Testing-and-benchmarks): the test suites, the model benchmarks and the TLA+ model.

**History**

- [Decision log](Decision-log): every recorded decision by date, with who made it.
- [Timeline](Timeline): builds and merges, day by day.
- [Sources](Sources): the design docs, plans and benchmarks behind these pages.
