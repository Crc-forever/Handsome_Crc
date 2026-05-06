---
name: codex-pet-skills
description: Create, validate, package, and document custom Codex desktop pets from character references, screenshots, selfies, generated art, or existing spritesheets. Use when Codex needs to make a Codex-compatible pet, repair a pet atlas, prepare a pet for GitHub distribution, write installation docs, or explain how to use a custom pet package.
---

# Codex Pet Skills

## Overview

Use this skill to turn a character concept or reference image into a publishable Codex pet package. Prefer composing the existing `hatch-pet` and `imagegen` skills for visual generation, then package only the final files needed by users.

## Default Workflow

1. Identify the pet name, slug, visual identity, and reference images.
2. Use `hatch-pet` for the actual pet run whenever available.
3. Generate or approve the base character first.
4. Generate animation rows with grounded references; preserve identity across all rows.
5. Validate the atlas and inspect the contact sheet.
6. Package the pet for local use.
7. If publishing, create a GitHub-ready folder with README and QA artifacts.

## Naming

- Use the user's chosen display name exactly in `displayName`.
- Use a lowercase hyphen slug for `id` and folder names, for example `Handsome Crc` -> `handsome-crc`.
- Keep repository names human-readable. If a host dislikes spaces, prefer the hyphenated form.

## Visual Identity Rules

When deriving a pet from a person or character reference:

- Extract 3-5 durable identity cues: hair shape, glasses, face expression, outfit silhouette, signature colors, accessory shape.
- Simplify into Codex digital pet style: compact chibi body, thick dark outline, readable silhouette, limited palette, flat shading, visible pixel-adjacent edges.
- Avoid over-detailed illustration, glossy rendering, text, logos, shadows, gradients, detached effects, and tiny accessories that disappear at 192x208.
- Keep every animation row recognizably the same pet. Pose changes are allowed; redesigns are failures.

## Required Atlas

The final pet should use the standard Codex atlas:

- atlas: `1536x1872`
- cell: `192x208`
- layout: 8 columns x 9 rows
- output: `spritesheet.webp` with alpha
- manifest: `pet.json`

Animation rows:

| Row | State | Frames |
| --- | --- | --- |
| 0 | idle | 6 |
| 1 | running-right | 8 |
| 2 | running-left | 8 |
| 3 | waving | 4 |
| 4 | jumping | 5 |
| 5 | failed | 8 |
| 6 | waiting | 6 |
| 7 | running | 6 |
| 8 | review | 6 |

## Use Hatch Pet

If `$hatch-pet` is installed, read and follow it. It owns prompt planning, row generation, atlas composition, validation, contact sheets, and packaging.

Key habits:

- Prepare a run folder with `prepare_pet_run.py`.
- Record generated images only with `record_imagegen_result.py`.
- Use subagents for row-strip visual generation when `hatch-pet` requires it and the user permits subagents.
- Mirror `running-left` from `running-right` only when no text, handed prop, asymmetric logo, or side-specific detail would become wrong.
- Finalize with `finalize_pet_run.py`.
- Treat `review.json` errors and `validation.json` errors as blockers.

Do not hand-draw, tile, or synthesize missing visual rows with local scripts as a substitute for image generation.

## Package For Local Use

A minimal usable pet folder contains:

```text
<pet-slug>/
|-- pet.json
`-- spritesheet.webp
```

Minimal `pet.json`:

```json
{
  "id": "pet-slug",
  "displayName": "Pet Name",
  "description": "A short description of the Codex pet.",
  "spritesheetPath": "spritesheet.webp"
}
```

Install paths:

- Windows: `%USERPROFILE%\.codex\pets\<pet-slug>\`
- macOS/Linux: `~/.codex/pets/<pet-slug>/`

If writing to `.codex` is outside the sandbox, create a complete package inside the workspace and tell the user where to copy it.

## GitHub Release Folder

For a shareable repository, use this layout:

```text
.
|-- README.md
|-- LICENSE
|-- FILES.md
|-- pet.json
|-- spritesheet.webp
|-- preview/
|   `-- contact-sheet.png
|-- extras/
|   `-- spritesheet.png
`-- meta/
    |-- review.json
    `-- validation.json
```

README should include:

- pet name and short visual description
- contact sheet image
- what files are required
- Windows and macOS/Linux install commands
- how to select the pet in Codex
- atlas specs and animation row table
- validation summary
- note that the package is community-made and not official

Keep generated run internals out of the release folder unless the user explicitly asks to publish them.

## QA Checklist

Before calling a pet done:

- `pet.json` and `spritesheet.webp` sit together.
- `spritesheetPath` matches the actual filename.
- `validation.json` has no errors.
- `review.json` has no errors.
- Contact sheet shows a consistent identity across rows.
- Used cells contain one complete pet frame.
- Unused cells are transparent.
- No row contains text, UI, guide marks, detached effects, shadows, speed lines, or cropped body parts.

If preview video rendering fails because of local temp permissions, report it as a QA-video-only issue when static validation and contact sheet pass.
