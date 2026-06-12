---
name: cortex-design-system-v1
description: Use the Cortex design system v1 package to generate precise, neutral, work-focused web product surfaces, dashboards, workspace shells, and assistant-style interfaces.
user-invocable: true
---

# Cortex design system v1

## What's inside

This package includes:

- `README.md` for package scope, source records, preview manifest, and reuse workflow.
- `DESIGN.md` for canonical design rules.
- `colors_and_type.css` for reusable color, type, spacing, radius, shadow, state, and utility tokens.
- `preview/` for focused review cards.
- `assets/` for package utility assets.
- `source_examples/` for preserved original components when future evidence provides them.
- `ui_kits/app/` for a runnable applied interface kit with modular React components.
- `context/` for source provenance and intake notes.

No `build/` or `fonts/` directory is currently present because the available evidence did not include runtime assets or font files.

## Source context

Read these files before generating Cortex artifacts:

1. `context/source-context.md`
2. `context/local-code/CORTEX-Design-System.md`
3. `context/local-code/CORTEX-Design-System/files/local-folder-inventory.md`

The linked source folder had no checked-out design-system files during intake. Treat the package as a documented Cortex default system, not a byte-for-byte reconstruction of a source application.

## When to use

Use this skill for Cortex-flavored:

- Responsive web applications.
- Operational dashboards and tools.
- Workspace shells with sidebar/list/main-panel layouts.
- Assistant, chat, composer, or review surfaces.
- Design-system previews or UI kit examples that need the Cortex neutral-plus-blue visual language.

Do not use this skill to claim source logos, custom fonts, runtime icons, or original components unless those files are later captured and preserved in the package.

## How to use

1. Read `README.md` and `DESIGN.md`.
2. Load `colors_and_type.css` into the artifact before custom CSS.
3. Inspect `preview/` cards for palette, typography, spacing, component, and asset treatment.
4. Inspect `assets/`, `build/`, `fonts/`, and `source_examples/` before referencing brand files.
5. Use `ui_kits/app/index.html` and `ui_kits/app/components/` as the applied workspace composition reference.
6. Keep generated UI product-realistic: real navigation, lists, messages, status modules, and input affordances.
7. Preserve source limitations in documentation if no new evidence has been added.

## Design System Highlights

- Neutral product canvas with crisp borders and restrained elevation.
- Primary blue action token, secondary green signal, and explicit status colors.
- System display/body stacks with mono for token names, IDs, and numerics.
- 4px spacing scale with dense but usable product rhythm.
- Sidebar/list/workspace composition for web tools.
- Motion limited to short state transitions and focus clarity.
- Anti-patterns: invented source assets, generic gradients, marketing-first hero pages, fake metrics, disconnected UI kits, and new tokens outside the Cortex semantic set.
