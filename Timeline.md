Layer was built between 2026-11-16 and 2026-12-06, in 813 commits on `main`. This page lists each build number and each feature that merged, by date. The [Decision log](Decision-log) has the choices made along the way.

You can regenerate the merge list from the repository:

	git log --first-parent main --merges --format='%h %ad %s' --date=short

## Builds

| Version | Commit | Date | What it shipped |
| --- | --- | --- | --- |
| 0.1.0 (1) | [`2eaf70d`](https://github.com/AngKS/Layer/commit/2eaf70d) | 2026-11-16 | The first build: Magic Pen, screens, the Format panel, SwiftUI code, documents, and iCloud. |
| 0.1.0 (2) | [`ad4dffc`](https://github.com/AngKS/Layer/commit/ad4dffc) | 2026-11-17 | App Intent text without Apple trademarks after App Store Connect rejected build 1 (ITMS-90626), and the Xcode Cloud test plan. |
| 0.2.0 (3) | [`59821ea`](https://github.com/AngKS/Layer/commit/59821ea) | 2026-11-18 | The one list of elements and voice mode. |
| 0.2.0 (4) | [`525477c`](https://github.com/AngKS/Layer/commit/525477c) | 2026-11-22 | Rotation and the fixes from the overnight audit. |
| 0.2.0 (5) | [`896e4ed`](https://github.com/AngKS/Layer/commit/896e4ed) | 2026-11-23 | Squeeze to Talk setting, symbol fallbacks, zoom ruler, typed screen edits, groups, and the performance review fixes. |
| 0.3.0 (6) | [`8487674`](https://github.com/AngKS/Layer/commit/8487674) | 2026-11-25 | The semantic tree. Files made before it no longer open. |

`project.yml` holds the version. Xcode Cloud builds and archives every push to `main` and sets its own build number for TestFlight.

## Week 1: the app and its first systems

### 2026-11-16

- The first commit, [`2eaf70d`](https://github.com/AngKS/Layer/commit/2eaf70d), builds sketch-to-SwiftUI wireframing for iPad. It has the Magic Pen with shape rules and Apple Intelligence for close calls, documents as `.layer` packages, iCloud, and the Quick Look thumbnail extension.
- Canvas settings, Freeform-style selection, the selection popover, Pencil and finger roles, and number fields that scrub land the same day.
- Siri and Shortcuts arrive with 35 App Intents, Spotlight indexing, and Image Playground ([`2d214ec`](https://github.com/AngKS/Layer/commit/2d214ec)).

### 2026-11-17

- The minimum OS moves to iPadOS 27.
- The sketch cascade merges ([`c9bb088`](https://github.com/AngKS/Layer/commit/c9bb088)): scored rules, the glyph matcher, PencilKit handwriting, and the model choosing among the rules' candidates.
- Voice mode and the one list of elements are built on their own branches.

### 2026-11-18

- The one list of elements merges ([`7f77eee`](https://github.com/AngKS/Layer/commit/7f77eee)). Drawings become elements, ink undo moves into the design, and the lasso selects several things.
- Voice mode merges ([`8c2a99d`](https://github.com/AngKS/Layer/commit/8c2a99d)): a call in the narrow window, with spoken commands carried out by a model calling tools.
- Screen prompts built from parts, and the Library with its tabs, merge ([`a8f5bce`](https://github.com/AngKS/Layer/commit/a8f5bce)).
- Apple Pencil Pro squeeze push-to-talk merges ([`ea34231`](https://github.com/AngKS/Layer/commit/ea34231)).

## Week 2: editing tools, the audit, and the semantic tree

### 2026-11-21

- Squeeze polish merges ([`b745d33`](https://github.com/AngKS/Layer/commit/b745d33)): undo after an empty step, and backdrops that scale with the screen.

### 2026-11-22

- Rotation merges ([`da74d64`](https://github.com/AngKS/Layer/commit/da74d64)).
- The overnight audit merges seven fix branches. It redesigns undo so that each edit has its own step.
- Symbol fallbacks and the Squeeze to Talk setting merge ([`96a4ce0`](https://github.com/AngKS/Layer/commit/96a4ce0)).
- The zoom ruler and typed screen edits merge ([`c6a26f4`](https://github.com/AngKS/Layer/commit/c6a26f4)).

### 2026-11-23

- Groups, layer order, tap-to-add, and the Layers panel tree merge ([`100e54c`](https://github.com/AngKS/Layer/commit/100e54c)).
- The performance review's fixes merge ([`331690c`](https://github.com/AngKS/Layer/commit/331690c)). The canvas workout uses about 12% less CPU than the build before.
- The owner chooses a nested semantic tree ([issue #3](https://github.com/AngKS/Layer/issues/3)), and work starts on six plans.

### 2026-11-25

- The semantic tree merges as 0.3.0 (6) ([`8487674`](https://github.com/AngKS/Layer/commit/8487674)), with a performance sweep. A drag frame on a large design falls from 2.11 ms to 0.59 ms at p50.

### 2026-11-26

- Xcode Cloud trusts A2UI's plugin and macro at their pinned commits ([`8d92b8d`](https://github.com/AngKS/Layer/commit/8d92b8d)).
- One alignment rule for the Format panel, voice, and Siri merges ([`1e01d79`](https://github.com/AngKS/Layer/commit/1e01d79)).
- Hosted A2UI goes from 11 to 20 valid screens of 24 ([`82f45c0`](https://github.com/AngKS/Layer/commit/82f45c0)).
- A better prompt for hosted voice structure tools merges ([`12f1c23`](https://github.com/AngKS/Layer/commit/12f1c23)).

### 2026-11-27

- Hosted voice gets a repeat guard and stops after five calls that change nothing ([`46a9463`](https://github.com/AngKS/Layer/commit/46a9463)).
- Hosted voice reads numbers given for text and caps reply length ([`a20a823`](https://github.com/AngKS/Layer/commit/a20a823)).
- A2UI lines closed with one bracket pair too many are mended ([`0e436a4`](https://github.com/AngKS/Layer/commit/0e436a4)).

## Week 3: the catalogue, verification, and clean code

### 2026-12-01

- The component catalogue merges ([`4e34359`](https://github.com/AngKS/Layer/commit/4e34359)). Each kind declares its properties and SwiftUI recipe once. Six components and six blocks are added.

### 2026-12-06

- A TLA+ model of voice calls is added ([`621ea23`](https://github.com/AngKS/Layer/commit/621ea23)). It found that a later command could run before an earlier one, fixed in [`c891416`](https://github.com/AngKS/Layer/commit/c891416).
- Undo fixes land: "No, that's wrong" checks its own step ([`ee8735f`](https://github.com/AngKS/Layer/commit/ee8735f)), and a drag under way stays above finished app work ([`74c0bb6`](https://github.com/AngKS/Layer/commit/74c0bb6)).
- The Siri live test stops writing into other tests' designs ([`f56f026`](https://github.com/AngKS/Layer/commit/f56f026)).
- Every comment is removed, SwiftLint 0.65.1 runs in every build, and the design docs, plans, and benchmarks are deleted ([`23f65ab`](https://github.com/AngKS/Layer/commit/23f65ab)). [Sources](Sources) links them at their last commit.
