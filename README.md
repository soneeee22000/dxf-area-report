# dxf-area-report

A spec-first case study in **AI-assisted engineering versus vibe coding**, built around one CAD calculation: the area
of closed shapes per layer in an AutoCAD DXF drawing.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Status](https://img.shields.io/badge/status-work%20in%20progress-orange)
![Last commit](https://img.shields.io/github/last-commit/soneeee22000/dxf-area-report)

![Results screen of the static prototype](docs/media/results.png)
*Prototype screen generated in Google Stitch. Sample data: nothing is computed yet.*

[Spec](docs/PRD.md) · [Prototype findings](docs/prototype-brief.md) · [Learning log](LEARNING-LOG.md) ·
[Status](#status-and-roadmap)

> **Status:** the specification and a static UI prototype exist. The back end, the area calculation and the comparison
> are **not built yet**. Nothing in this repository computes an area today.

## Why this exists

An AI assistant can return a confident, plausible area for a drawing without measuring anything, and without saying
what it assumed about units, open outlines, curves or blocks. In engineering work, a number that is roughly right but
unexplained is worse than no number.

This repository uses one deliberately narrow calculation to practise, and document, the difference between vibe coding
(prompt, accept, hope) and AI-assisted engineering (a written spec, explicit context, tests that decide, and human
review of every change). The scope is small on purpose, so that every rule can be checked.

## What v1 calculates, and what it refuses to

From [the spec](docs/PRD.md), version v1.0-draft.2:

| Topic | Rule |
|---|---|
| Counted | `LWPOLYLINE` in modelspace, closed flag set, straight segments only (every bulge = 0), at least 3 distinct vertices, default extrusion |
| Polygon area | Shoelace formula, absolute value; vertex order never changes the sign of the result |
| Layer area | Simple sum: **overlaps are not merged, holes are not subtracted**, and the report says so |
| Units | `$INSUNITS` read from the file; m² only for mm, cm, m, in and ft. Unitless never silently becomes metres |
| Excluded, with reason codes | open, curved, self-intersecting, degenerate, non-default extrusion, unsupported types (with a per-type breakdown) |
| Outside modelspace | Paperspace and block-definition entities are counted in a separate bucket, never added to a layer's area |
| Bad input | Wrong format → 415, structural or audit errors → 422, over limits → 413/422. **Rejected, never repaired**, and never a partial report |

**What it is not:** not a product, not DWG support, not an AutoCAD integration, not a measure of usable floor area.
Curves, hatches, circles and block instances are counted as skipped, not measured.

## How it was made

| Step | Tools | Who decided |
|---|---|---|
| Spec, v1.0-draft.2 | Codex as technical lead for the drafting; Claude Code for questioning it and applying versioned changes | Seon reviewed each decision and practised explaining it back |
| UI prototype | Google Stitch, from the written brief in [docs/prototype-brief.md](docs/prototype-brief.md) | Every generated addition got an explicit keep or reject |
| Screenshots | Playwright, rendering the exported HTML locally | — |

The AI tools drafted and typed. The decisions, and the checks that caught their mistakes, are recorded in the
[learning log](LEARNING-LOG.md).

## What the prototype exposed

Prototyping the screens with labelled sample data before writing any back-end code surfaced real spec gaps:

- **G1 — a contract that couldn't produce its own UI.** The screen showed "Unsupported type (LINE): 42", but the JSON
  contract only stored a count, with no type name. Fixed in the spec with a per-layer `unsupported_types` breakdown.
- **G2 — an easy-to-miss warning.** A layer total built from overlapping shapes looked like real floor area. The spec
  now requires the notes to be prominent; per-layer overlap detection is deferred to v2. (The hero image predates that
  rule, which is why its note is still small.)
- **G3 — who owns error wording.** The API returns machine codes only; any UI writes the human text.
- **Unrequested extras from the generator:** a 16-colour palette, three font families and invented error advice. Each
  was rejected or left pending; none was shipped by default.

Earlier, before the prototype: an agent reported "file created successfully" for the spec, but the file on disk was
empty. A second, independent reviewer caught it. "Done" is a claim; the artifact is the evidence.

## Screens

| Empty | Loading |
|---|---|
| ![Empty state](docs/media/empty_state.png) | ![Loading state](docs/media/loading_state.png) |
| **Unitless drawing** | **Error states** |
| ![Unitless drawing](docs/media/unitless_drawing.png) | ![Error states](docs/media/error_states.png) |

Open them yourself through [prototype/index.html](prototype/index.html). The generated HTML is kept unmodified as a
reference; what we kept and rejected is in [§6 of the prototype brief](docs/prototype-brief.md).

## Architecture (planned, not built)

```mermaid
flowchart LR
  A["DXF upload (API) or file path (CLI)"] --> B["Limits and content sniffing<br/>415 / 413 / 422"]
  B --> C["ezdxf load and audit<br/>reject, never recover"]
  C --> D["Classify each modelspace entity<br/>one inclusion or one exclusion"]
  D --> E["Shoelace area per polygon<br/>summed per layer"]
  E --> F["JSON report contract<br/>units, notes, layers"]
  F --> G["UI renders it<br/>and never recalculates"]
```

## The comparison (designed, not run)

- **Same spec for both builds:** one frozen version, with its hash recorded.
- **Vibe build:** a fresh session, the spec pasted as a single prompt, everything accepted, a 45-minute time box.
- **Engineered build:** tests written from the acceptance cases first, small reviewed changes, adversarial review.
- **Same checks for both:** each build runs through the same CLI contract against the spec's acceptance cases and
  boundary checks.
- **Recorded for both:** minutes, prompts, review minutes, lines changed, the pass rate, and every failure classified.
- **Known confounds:** the same agent instructions apply to both sessions, the budgets differ, the acceptance cases are
  visible to both builds (not a held-out set), and n = 1.

It's a **case study, not a benchmark**, and it will be reported as-is, even if the vibe build passes.

## Status and roadmap

| Item | Status |
|---|---|
| Spec v1.0-draft.2 | Done, not yet frozen |
| Static UI prototype (Stitch, sample data) | Done |
| Freeze spec v1.0 | Next. First confirm that a clean ezdxf-generated file audits with zero repairs, or the reject rule would refuse valid fixtures |
| Vibe build | Not started |
| Engineered back end: CLI + `POST /api/area`, Python 3.12, ezdxf, pytest | Not started |
| Comparison write-up | Not started |
| Real UI built against the contract | Later |
| Per-layer overlap detection, curves, block instances | v2 and later |

## Project structure

```
.
├── docs/
│   ├── PRD.md                 # the shared spec (versioned, with change log)
│   ├── prototype-brief.md     # Stitch prompt, sample data, findings, export review
│   └── media/                 # screenshots of the exported prototype
├── prototype/
│   ├── index.html             # links the five screens
│   └── stitch-export/         # generated HTML, unmodified, plus the design-system note
├── LEARNING-LOG.md            # vibe coding vs engineering, one entry per stage
└── LICENSE
```

## Limitations

- No code computes anything yet; every number on screen is labelled sample data.
- The prototype loads Tailwind's Play CDN and Google Fonts. It's a visual reference, not production front-end code.
- The acceptance cases live in the shared spec, so both builds can see them.

## License

[MIT](LICENSE)

## Author

Pyae Sone (Seon): [github.com/soneeee22000](https://github.com/soneeee22000)
