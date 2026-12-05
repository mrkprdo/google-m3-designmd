# Material Design 3 — Re-implementation Spec

An implementation-oriented, single-file specification for rebuilding **Material Design 3 (M3)** and **M3 Expressive** on any platform, based on the official guidance at **[m3.material.io](https://m3.material.io/)**.

The goal is practical: tokens you can copy, algorithms you can port, dimensions you can measure against, and quality gates you can test. It is not a replacement for the official spec — see [Accuracy](#accuracy) below.

[![The Material Design 3 homepage at m3.material.io](assets/m3-material-io.png)](https://m3.material.io/)

## Contents

- [What's inside](#whats-inside)
- [Usage](#usage)
- [Implementation guide](#implementation-guide)
- [M3 Expressive at a glance](#m3-expressive-at-a-glance)
- [Accuracy](#accuracy)
- [Official resources](#official-resources)

## What's inside

[`DESIGN.md`](DESIGN.md) is organized as a 16-part reference:

| # | Section | Covers |
|---|---|---|
| 1 | [Design principles](DESIGN.md#1-design-principles) | The five rules, and the constraints components must not break |
| 2 | [Token architecture](DESIGN.md#2-token-architecture) | Reference → system → component tiers, naming, CSS variable mapping |
| 3 | [Color system](DESIGN.md#3-color-system) | HCT, the generation pipeline, role tables, scheme variants, contrast levels, extended colors |
| 4 | [Typography](DESIGN.md#4-typography) | Font tokens, the 15-role type scale, emphasized roles |
| 5 | [Shape](DESIGN.md#5-shape) | Corner scale, component mapping, expressive morphing |
| 6 | [Elevation](DESIGN.md#6-elevation) | Levels, surface-tone rules, shadow recipes |
| 7 | [Interaction states](DESIGN.md#7-interaction-states) | State layers, ripple, focus indicators, disabled, selected |
| 8 | [Motion](DESIGN.md#8-motion) | Easing and duration tokens, spring physics, transition patterns, reduced motion |
| 9 | [Layout & adaptive design](DESIGN.md#9-layout--adaptive-design) | Window size classes, spacing, canonical layouts, insets |
| 10 | [Iconography](DESIGN.md#10-iconography) | Material Symbols, sizing, variable axes |
| 11 | [Accessibility](DESIGN.md#11-accessibility) | Targets, contrast, focus, screen readers, text scaling |
| 12 | [Components](DESIGN.md#12-components) | 28 component families: buttons, fields, chips, cards, navigation, dialogs, sheets, menus, snackbars, tabs, search, pickers, and more |
| 13 | [Theming API](DESIGN.md#13-theming-api) | A platform-agnostic `MaterialTheme` shape, `createTheme()`, CSS custom properties, state-layer implementation |
| 14 | [M3 Expressive additions](DESIGN.md#14-m3-expressive-additions) | What changed in 2025, new and deprecated components, expressive tactics |
| 15 | [Implementation roadmap](DESIGN.md#15-implementation-roadmap--checklist) | Phased plan and per-component quality gates |
| 16 | [Reference implementations](DESIGN.md#16-reference-implementations) | The libraries and tools to verify against |

Everything is in `dp` (1 dp = 1 CSS px on the web). Values marked **(≈)** are approximate or have shifted between spec revisions.

## Usage

`DESIGN.md` is a single file with no dependencies. The fastest way to use it is to put it in the project you want to redesign and let a coding agent work from it.

1. **Download or clone it.**

   [Download DESIGN.md](https://raw.githubusercontent.com/mrkprdo/google-m3-designmd/dev/DESIGN.md) (right-click → **Save link as…**), or:

   ```sh
   git clone https://github.com/mrkprdo/google-m3-designmd.git
   cp google-m3-designmd/DESIGN.md /path/to/your-project/
   ```

   PowerShell:

   ```powershell
   git clone https://github.com/mrkprdo/google-m3-designmd.git
   Copy-Item google-m3-designmd\DESIGN.md C:\path\to\your-project\
   ```

2. **Copy it to the root of your project**, next to your source and package manifest, so agents and tools find it without extra configuration.

3. **Run your agent against it.** Open the project in Claude Code, Cursor, Codex, OpenCode, or any other coding agent and give it a scoped task. For example:

   ```text
   Read DESIGN.md at the project root. Treat it as the design source of truth and
   bring the existing UI in line with it. Start with the token pipeline (§2–§8),
   then update components (§12) to use only system and component tokens. Verify
   the result against the quality gates in §15. Do not hard-code colors, radii,
   or durations.
   ```

4. **Make it stick (optional).** If your agent reads project instructions, reference the spec there so every session follows it. Add a line to `AGENTS.md`, `CLAUDE.md`, or `.cursor/rules`:

   ```text
   Follow DESIGN.md for all color, typography, shape, motion, component, and
   accessibility decisions.
   ```

Review the agent's diff before merging: a spec-compliant refactor should touch tokens first, then components, and leave no literal design values behind.

## Implementation guide

1. **Start with the token pipeline.** Read §2, then §3–§8. Generate one source of truth and emit CSS variables, Compose, Swift, or Dart from it. Components should never hold literal colors, radii, or durations.
2. **Port, don't rewrite, the color math.** Use [`material-color-utilities`](https://github.com/material-foundation/material-color-utilities) for HCT, quantization, scoring, and schemes.
3. **Build components against the §12 token tables**, then hold each one to the [quality gates](DESIGN.md#15-implementation-roadmap--checklist): all states, light/dark/high-contrast, 3+ source colors, 48dp targets, keyboard and screen-reader support, RTL, 200% text scale, reduced motion.
4. **Verify against the source of truth.** When this document and the official spec disagree, follow [m3.material.io](https://m3.material.io/); when it and the Compose Material3 token files disagree, the Compose tokens win (see §16).

The document includes copy-ready CSS custom properties and a `createTheme()` interface in §13, so a web implementation can start without any additional scaffolding.

## M3 Expressive at a glance

M3 Expressive (2025) keeps the token model and adds:

- **Spring-based motion** as the default scheme, with separate spatial and effects springs.
- **A wider shape scale**, including extra-extra-large corners and a morphing shape engine.
- **Size scales** for buttons and icon buttons (XS–XL), plus a square shape option.
- **New components**: button groups, split button, FAB menu, docked/floating toolbars, loading indicator, wavy progress.
- **Reworked components**: flexible app bars and nav bar, expanded nav rail, thick-track sliders, grouped lists and menus.
- **Deprecations**: bottom app bar → docked toolbar, navigation drawer → expanded nav rail, segmented buttons → connected button groups.

See [§14](DESIGN.md#14-m3-expressive-additions) for the full delta table.

## Accuracy

This is an unofficial, community-oriented reference, **not affiliated with or endorsed by Google**. Material Design is a Google trademark, and the canonical specification lives at [m3.material.io](https://m3.material.io/). The document is dated December 2026 and targets that revision of the spec.

To check any value:

- Compare with the per-component token tables on [m3.material.io](https://m3.material.io/components).
- Cross-check against `androidx/compose/material3/tokens/<Component>Tokens.kt` in [Jetpack Compose Material3](https://developer.android.com/jetpack/androidx/releases/compose-material3), which is the most complete and current token source.
- Use the [Material Theme Builder](https://material-foundation.github.io/material-theme-builder/) to compare generated schemes against yours.

Corrections and additional platform notes are welcome — open an issue or a pull request.

## Official resources

| Resource | Link |
|---|---|
| Material Design 3 | <https://m3.material.io/> |
| Component specs and token tables | <https://m3.material.io/components> |
| Styles (color, type, shape, motion) | <https://m3.material.io/styles> |
| Material color utilities | <https://github.com/material-foundation/material-color-utilities> |
| Material Web (Web Components) | <https://github.com/material-components/material-web> |
| Material Symbols | <https://fonts.google.com/icons> |
| Material Theme Builder | <https://material-foundation.github.io/material-theme-builder/> |
| M3 Figma design kit | <https://www.figma.com/community/file/1035203688168086460> |
