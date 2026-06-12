# Cortex design system v1 Design System

Cortex design system v1 is a reusable Open Design design-system package for web product surfaces. It provides canonical rules, CSS tokens, focused review previews, and an applied app UI kit for future Cortex-flavored projects.

## Product Overview

Source-backed context is intentionally limited. The setup evidence names the system as `Cortex design system v1` and links the local source folder `/Users/chalantorn/Documents/CORTEX Design System`. The required local intake command ran against that folder and reported that no design-relevant evidence was selected. Manual inventory found only Git metadata and no checked-out README, package manifest, tokens, CSS, component source, logo, icon, runtime build asset, or font files.

The package supports responsive web applications, workspace shells, operational dashboards, review queues, and assistant-style chat/composer surfaces. It provides token reuse, focused preview review, documented provenance, and a runnable modular app kit. Because no source UI was recoverable, these are practical Cortex defaults; replace or extend them when real source tokens, components, or assets are later captured.

Source records:

- `context/source-context.md`
- `context/local-code/CORTEX-Design-System.md`
- `context/local-code/CORTEX-Design-System/files/local-folder-inventory.md`

## Package Contents

- `DESIGN.md` - canonical design rules for product context, foundations, layout, components, motion, voice, and anti-patterns.
- `colors_and_type.css` - reusable Cortex color, type, spacing, radius, shadow, and component utility tokens.
- `preview/` - focused HTML cards for reviewing tokens, typography, spacing, components, and asset handling.
- `assets/` - package utility assets. No recovered source assets were available.
- `source_examples/` - reserved for preserved original source examples. Currently contains a no-source note.
- `ui_kits/app/` - runnable React/Babel app kit that composes modular Cortex workspace components.
- `context/` - source and intake provenance. Keep this with the package.

No `build/` or `fonts/` directory is included because no runtime icons or font files were captured from evidence.

## Source Context

The source-backed facts are:

- Product/system name: `Cortex design system v1`.
- Source folder: `/Users/chalantorn/Documents/CORTEX Design System`.
- Intake result: no design-relevant local evidence selected.
- Snapshot record: `context/local-code/CORTEX-Design-System/files/local-folder-inventory.md`.

## Preview Manifest

- `preview/colors-primary.html` - Inspect the primary Cortex palette, semantic roles, action color, secondary signal, and status colors from `colors_and_type.css`.
- `preview/colors-theme-light.html` - Inspect light-theme application of canvas, surfaces, borders, text, badges, and module states.
- `preview/colors-theme-dark.html` - Inspect dark-theme token remapping via `[data-theme="dark"]`.
- `preview/typography-specimens.html` - Inspect display, body, mono, label, and numeric typography using the Cortex font stacks.
- `preview/spacing-tokens.html` - Inspect the 4px spacing scale and layout rhythm for panels, rails, and toolbars.
- `preview/spacing-radius.html` - Inspect radius, border, elevation, and focus-state rules.
- `preview/components-buttons.html` - Inspect buttons, fields, status pills, tabs, and compact product controls.
- `preview/components-inputs.html` - Inspect composer, validation, list search, and field-density patterns.
- `preview/brand-assets.html` - Inspect preserved/package assets. It visibly loads `assets/cortex-system-mark.svg` and notes that no source brand assets were recovered.

Keep this manifest synchronized when adding or removing preview files.

## Reuse Workflow

1. Read `README.md` for package scope and source limitations.
2. Read `DESIGN.md` before generating any artifact.
3. Import or paste `colors_and_type.css` before writing product CSS.
4. Review focused cards under `preview/` to understand token usage.
5. Use `ui_kits/app/` as the reference composition for workspace-style product UI.
6. Check `assets/`, `build/`, `fonts/`, and `source_examples/` before assuming whether real source assets or components exist.
7. If new source files become available, rerun the intake command, preserve evidence under `context/`, copy representative assets/source examples outside `context/`, then update this README, `DESIGN.md`, `SKILL.md`, previews, and UI kits together.

## Source Folder Reference

Linked local folder:

```text
/Users/chalantorn/Documents/CORTEX Design System
```

Current intake status: no design-relevant local evidence selected. The package is ready for reuse as a default Cortex web system, with the source limitation documented.

## Provenance

Formalized by Open Design from candidate 91d3d1f2-1630-41cd-bb82-17e0866ee32d.
