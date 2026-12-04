# Prototype brief: DXF area-per-layer UI (visual prototype only)

> **Purpose:** see the interface so we find missing spec decisions early. **The prototype computes nothing.** Every number
> on screen is labelled sample data. The real geometry, units and limits live in the tested back end (PRD sections 3–5).
> Generated code is reference material; we keep only what survives review.

## 1. Prompt for Stitch (copy and paste)

```
Design a clean, professional web app for engineers called "DXF Area Report".
Purpose: upload an AutoCAD DXF floor plan and see the total area of closed shapes per layer,
with full transparency about which shapes were skipped and why.

Screens/states (one screen each):
1. Empty state: a single drop zone "Drop a .dxf file (ASCII DXF, max 5 MB)" with a file-picker button.
2. Loading state: file name, a progress indicator, "Reading drawing…".
3. Results state:
   - A clear banner at the top: "SAMPLE DATA, not computed".
   - Units bar: "Drawing units: metres (INSUNITS 6)".
   - Notes bar: "Overlapping shapes are summed, not merged. Holes are not subtracted."
   - Table with columns: Layer | Area (drawing units²) | Area (m²) | Shapes counted | Shapes skipped.
     Rows: ROOMS | 84.60 | 84.60 | 6 | 3
           ZONES | 150.00 | 150.00 | 2 | 0
           WALLS | 0.00 | 0.00 | 0 | 42
   - Each "Shapes skipped" cell expands to a breakdown, e.g. ROOMS: "Open shape: 1, Curved segment: 2";
     WALLS: "Unsupported type (LINE): 42".
4. Results state for a unitless drawing: units bar says "Drawing has no units: m² not available";
   the m² column shows "n/a".
5. Error states (three small variants): "Not an ASCII DXF file" (415),
   "Drawing has structural errors and was rejected, not repaired" (422),
   "File too large (max 5 MB)" (413).

Style: minimal, technical, light theme, one primary accent colour, neutral greys, no gradients,
no emojis; use simple line icons. Desktop first but must work on mobile (44px touch targets).
```

## 2. Sample data (matches the PRD section 5 contract)

```json
{
  "_label": "SAMPLE DATA, not computed",
  "units": { "insunits": 6, "name": "m", "m2_factor": 1.0 },
  "notes": ["overlaps_not_merged", "holes_not_subtracted"],
  "layers": {
    "ROOMS": { "area": 84.6, "area_m2": 84.6, "included_count": 6, "excluded": { "open": 1, "has_bulge": 2 } },
    "ZONES": { "area": 150.0, "area_m2": 150.0, "included_count": 2, "excluded": {} },
    "WALLS": { "area": 0.0, "area_m2": 0.0, "included_count": 0, "excluded": { "unsupported_type": 42 } }
  }
}
```

## 3. What each screen element forces us to decide (we go through these together)

| On screen | Spec decision it exposes | PRD ref |
|---|---|---|
| "max 5 MB" in the drop zone | Upload / entity / vertex limits | D4 |
| Area with 2 decimals | Is rounding a **display** choice (UI) or a **contract** choice (JSON)? | D3 |
| WALLS row with 0 area | List layers that have only skipped shapes? | D5 |
| Skipped breakdown | Human-readable labels for each reason code; where paperspace / block items go | D6 + section 3 |
| ZONES = 150 from 2 overlapping shapes | Will users misread a summed overlap as real floor area? Is the notes bar enough? | section 3 |
| No total row (on purpose) | Should there be a grand total? Summing across layers may double-count | **new** |
| Unitless state | Wording when `area_m2` is null | section 3 units |
| Error copy | The message and HTTP status for each reject path | section 3 bad input |
| Row order | Sort by name, by area, or by file order? | **new** |

## 4. Rules for using the prototype

- The UI never recalculates: it renders the API JSON as-is.
- Anything the prototype makes us notice becomes a spec change (bumped version, logged), not a silent UI tweak.
- Export, then review: keep the visual reference; keep code only if it passes review against the contract.

---

## 5. Findings from the Stitch run (2026-12-04, ~02:10)

Project: "DXF Area Report Webapp" in Seon's Stitch account. Five screens: Empty, Loading, Results, Unitless, Errors.

### Matched the brief
SAMPLE DATA banner · units bar · overlap/holes note · table with the exact sample numbers · **no total row** (it followed
the brief) · inline "Skipped breakdown" · unitless screen shows `n/a` with a warning icon · all three error states.

### Added on its own (needs a decision, not silent acceptance)
1. **About 16-colour Material palette**, though the brief asked for one accent. We'll trim it to a few tokens when implementing.
2. **Invented recovery advice** in the error copy: "Run AUDIT or RECOVER in AutoCAD, re-export as ASCII DXF…" and "Purge
   unused blocks or split the drawing…". It's plausible (AUDIT and RECOVER are real AutoCAD commands), but it's product copy
   nobody specified.
3. Invented sample file names and sizes (`floor-plan-level-02.dxf`, `campus masterplan.dxf · 8.4 MB`), plus a "Load another
   file" button. Harmless.

### Spec gaps the prototype exposed (the real value)
- **G1 — The contract can't produce what the UI shows.** The UI says "Unsupported type (LINE): 42", but the PRD contract
  only has `excluded: {"unsupported_type": 42}`, so there's no entity type name. Either add a per-type breakdown (e.g.
  `"unsupported_types": {"LINE": 42}`) or drop the type name from the UI.
- **G2 — The overlap warning is global and easy to miss.** ZONES = 150 gives no sign that it contains overlapping shapes,
  because the back end doesn't detect overlaps, so the UI can't flag rows. Options: keep the global note but make it
  prominent (v1), or add per-layer overlap detection (scope creep → v2).
- **G3 — Error messages:** does the API return user-facing text (`message`, `hint`), or does the UI map `reason` codes to
  text? The contract currently has only `status` and `reason`.
- **G4 — Row order:** file order, by name, or by area? Not specified.
- Plus the open PRD decisions that are now visible on screen: **D3** (2-decimal display: screen or data?) and **D5** (the
  WALLS 0.00 row: list or hide?).

## 6. Export review (2026-12-04, ~05:30)

Exported from Stitch as a .zip: one design-system note plus five `code.html` screens (about 72 KB), stored unmodified in
`prototype/stitch-export/`. Screenshots in `docs/media/` were rendered locally with Playwright at 1440 px.

| Item | Decision |
|---|---|
| Screen layouts, table structure, inline skipped breakdown, unitless `n/a`, three error states | **Keep** as the visual reference |
| Inline JS | **Reviewed:** only a `toggleBreakdown` expand/collapse handler; no network calls, storage or tracking |
| External resources | Tailwind Play CDN and Google Fonts. Acceptable for a static reference; **not** for production |
| About 16-colour Material palette | **Reject.** Trim to 3–5 tokens when building the real UI |
| Three font families (Libre Franklin, Source Sans 3, Source Code Pro) | **Reject.** Our standard is at most two |
| Invented recovery advice in error copy | **Pending.** It's plausible, but nobody approved it. Under spec v1.0-draft.2 the UI owns this wording |
| Overlap note as small grey text | **Outdated.** The export predates spec v1.0-draft.2, which requires the note to be prominent (G2) |
| Invented sample file names and sizes | Harmless; they stay sample data |
