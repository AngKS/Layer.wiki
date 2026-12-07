These pages draw on four kinds of source. This page lists them and says where to find each one.

## The code and its history

The repository is the first source. Each page links the files it describes on `main`, and each decision links the commit that made it. To see the merges in order, run:

	git log --first-parent main --merges --format='%h %ad %s' --date=short

## Design docs, plans and benchmarks

The design docs, plans, benchmark reports and decision records were kept in `docs/` while Layer was built. They were deleted on 2026-12-06, in commit [`c631637`](https://github.com/AngKS/Layer/commit/c631637), when the project moved to keeping only working docs. The links below open each one at [`f56f026`](https://github.com/AngKS/Layer/tree/f56f026/docs), the last commit that had it.

A design doc says what to build and why, and lists the options considered. A plan breaks the build into tasks. A benchmark report holds measurements, often before and after a change.

### Design docs

- [`superpowers/specs/2026-11-17-voice-mode-design.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-17-voice-mode-design.md)
- [`superpowers/specs/2026-11-18-groups-layers-design.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-18-groups-layers-design.md)
- [`superpowers/specs/2026-11-18-pencil-ptt-design.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-18-pencil-ptt-design.md)
- [`superpowers/specs/2026-11-18-rotation-design.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-18-rotation-design.md)
- [`superpowers/specs/2026-11-18-zoom-ruler-screen-edits-design.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-18-zoom-ruler-screen-edits-design.md)
- [`superpowers/specs/2026-11-23-semantic-tree-design.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-23-semantic-tree-design.md)
- [`superpowers/specs/2026-11-30-component-catalogue-design.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/specs/2026-11-30-component-catalogue-design.md)

### Plans

- [`superpowers/plans/2026-11-17-voice-mode-pencil-bar-flick.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-17-voice-mode-pencil-bar-flick.md)
- [`superpowers/plans/2026-11-17-voice-mode.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-17-voice-mode.md)
- [`superpowers/plans/2026-11-18-groups-layers.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-18-groups-layers.md)
- [`superpowers/plans/2026-11-18-pencil-ptt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-18-pencil-ptt.md)
- [`superpowers/plans/2026-11-18-rotation.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-18-rotation.md)
- [`superpowers/plans/2026-11-22-zoom-ruler-screen-edits.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-22-zoom-ruler-screen-edits.md)
- [`superpowers/plans/2026-11-23-semantic-tree-1-foundations.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-23-semantic-tree-1-foundations.md)
- [`superpowers/plans/2026-11-23-semantic-tree-2-store-cutover.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-23-semantic-tree-2-store-cutover.md)
- [`superpowers/plans/2026-11-23-semantic-tree-3-structured-generation.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-23-semantic-tree-3-structured-generation.md)
- [`superpowers/plans/2026-11-23-semantic-tree-4-canvas-panels.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-23-semantic-tree-4-canvas-panels.md)
- [`superpowers/plans/2026-11-23-semantic-tree-5-sketch-path.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-23-semantic-tree-5-sketch-path.md)
- [`superpowers/plans/2026-11-23-semantic-tree-6-siri-voice-finish.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-23-semantic-tree-6-siri-voice-finish.md)
- [`superpowers/plans/2026-11-30-component-catalogue-1-properties.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-30-component-catalogue-1-properties.md)
- [`superpowers/plans/2026-11-30-component-catalogue-2-recipes.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-30-component-catalogue-2-recipes.md)
- [`superpowers/plans/2026-11-30-component-catalogue-3-form.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-30-component-catalogue-3-form.md)
- [`superpowers/plans/2026-11-30-component-catalogue-4-components.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/superpowers/plans/2026-11-30-component-catalogue-4-components.md)

### Benchmarks

- [`benchmarks/baseline-report.json`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/baseline-report.json)
- [`benchmarks/baseline.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/baseline.md)
- [`benchmarks/component-catalogue.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/component-catalogue.md)
- [`benchmarks/screen-prompt.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/screen-prompt.md)
- [`benchmarks/semantic-tree.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/semantic-tree.md)
- [`benchmarks/stage0-1-report.json`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage0-1-report.json)
- [`benchmarks/stage0-1.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage0-1.md)
- [`benchmarks/stage1-radio-fix-report.json`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage1-radio-fix-report.json)
- [`benchmarks/stage1-radio-fix.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage1-radio-fix.md)
- [`benchmarks/stage2-glyph-handwriting.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage2-glyph-handwriting.md)
- [`benchmarks/stage2-pk-report.json`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage2-pk-report.json)
- [`benchmarks/stage4-agent-report.json`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage4-agent-report.json)
- [`benchmarks/stage4-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/stage4-agent.md)
- [`benchmarks/voice-agent.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-agent.md)
- [`benchmarks/voice-on-device.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/benchmarks/voice-on-device.md)

### Decision records

- [`decisions/2026-11-22-audit-device-checklist.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-22-audit-device-checklist.md)
- [`decisions/2026-11-23-groups-zoom-perf-rulings.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-groups-zoom-perf-rulings.md)
- [`decisions/2026-11-23-performance-review/benchmark.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/benchmark.md)
- [`decisions/2026-11-23-performance-review/code-review.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/code-review.md)
- [`decisions/2026-11-23-performance-review/fixes.md`](https://github.com/AngKS/Layer/blob/f56f026/docs/decisions/2026-11-23-performance-review/fixes.md)

## Docs still on main

- [`docs/automation.md`](https://github.com/AngKS/Layer/blob/main/docs/automation.md): every Siri and Shortcuts action, its parameters and its text formats.
- [`docs/magic-pen-expansion.md`](https://github.com/AngKS/Layer/blob/main/docs/magic-pen-expansion.md): Claude's notes on extending the Magic Pen, written on 2026-11-16 and last changed on 2026-11-17.

## Project notes

Claude Code keeps notes between working sessions: what the owner decided, what was measured on the iPad, and what was left open. These pages cite them as "project notes". They are not in the repository. Where a page cites project notes, the decision or the number comes from those notes, and no commit or doc records it.

## Issues and pull requests

- [Issue #3](https://github.com/AngKS/Layer/issues/3): the owner's sketch-first architecture, which started the semantic tree.
- [Pull request #4](https://github.com/AngKS/Layer/pull/4): Copilot's draft of a shadow tree. The owner reviewed it, and it stays open as a draft.
