# PRD: DXF area-per-layer calculator

> **Version:** v1.0-draft.2 · **Status: Decisions and acceptance cases completed; ready for review, not frozen.**

## 0. Versioning rule

- "Frozen" means **both builds (vibe and engineered) use the same spec version.** The spec version is recorded in the case
  study.
- If a contradiction or mistake turns up, **fix it, bump the version (v1.0 → v1.1), and log the change below.** Both builds
  then target the new version. A known mistake is never kept just because the spec was frozen.
- If a build has already started when a fix lands, the case study records which version each build was run against.

### Change log
| Version | Date | Change | Why |
|---|---|---|---|
| v1.0-draft | 2026-12-03 | Initial template | — |
| v1.0-draft | 2026-12-04 | Completed problem, decisions and acceptance cases; clarified counting and JSON contract | Remove ambiguity before either implementation starts |
| v1.0-draft.2 | 2026-12-04 | Added per-layer `unsupported_types`; errors are codes only, UI owns wording; notes must be prominent in any UI; per-layer overlap detection named as a v2 non-goal | Gaps G1–G3 exposed by the Stitch prototype (docs/prototype-brief.md §5) |

## 1. Problem and user

**User:** someone holding an AutoCAD DXF floor plan who needs the total area of the closed shapes on each layer (e.g.
rooms, zones).
**Problem:** A chatbot can return a plausible area without actually measuring the DXF geometry or explaining its assumptions about units, open boundaries and unsupported entities. The user needs a reproducible calculation with explicit inclusion rules and exclusion counts so they can check what the number represents.

## 2. What v1 does

Input: one ASCII DXF file. Output: for each layer, the summed area of its qualifying shapes, plus a count of everything
that was skipped and why.

## 3. Rules (decided in the approved plan)

| Topic | Rule |
|---|---|
| Counted | `LWPOLYLINE` in **modelspace**, closed flag set, every bulge = 0, ≥ 3 distinct vertices, extrusion (0,0,1) |
| Polygon area | Shoelace formula, absolute value |
| Layer area | Simple sum. **Overlaps not merged. Holes not subtracted.** Both are stated in the output. |
| Self-intersecting | Excluded, reason `self_intersecting` |
| Units | Read `$INSUNITS`. Area in drawing units², plus `area_m2` when units are mm, cm, m, in or ft; otherwise `area_m2: null` |
| Excluded (reason codes) | `open`, `has_bulge`, `unsupported_type` (POLYLINE, HATCH, CIRCLE, SPLINE…), `in_block`, `paperspace`, `degenerate`, `non_default_extrusion`, `self_intersecting` |
| Bad input | Not DXF / binary DXF → **415**. Structure error or audit error → **422** with reason. Over limits → **413** / **422**. **No repair (`recover`) and no partial report on file-level failure.** |

## 4. Decisions for v1

1. **Closed flag only, or also "first point equals last point"?** A polyline whose last vertex sits on its first but isn't
   flagged closed: **exclude it as `open`.** The DXF closed flag is authoritative. Never infer closure or repair geometry.
2. **Distinct-vertex tolerance: 0 drawing units; exact XY equality.** Do not snap or merge nearby points. This deliberately
   avoids a unit-dependent geometry repair rule in v1. For a flagged-closed polyline only, remove one final vertex exactly
   equal to its first before validation; this is a redundant closing marker. Require at least three distinct XY pairs.
   Remaining zero-length edges are `degenerate`. Non-adjacent edges crossing, touching or overlapping make a shape
   `self_intersecting`; adjacent edges may share their common endpoint but must not overlap. Test assertions may use
   numeric tolerances; those do not change this geometry policy.
3. **Rounding: no application rounding in CLI/API output.** Calculate and sum using full available floating-point precision,
   then convert the summed area to m². JSON contains finite numbers, never NaN or Infinity. A future UI may format values
   for display without changing returned data. Numeric acceptance assertions use absolute tolerance `1e-12` and relative
   tolerance `1e-9`; counts, reason codes, nulls and object keys are exact. The absolute tolerance is smaller than the tiny
   triangle's area in section 6, so an incorrect zero does not pass.
4. **Limits: at most 5 MiB (5,242,880 bytes), 10,000 stored graphical entities, 256 vertices per LWPOLYLINE, and 20,000
   LWPOLYLINE vertices in total.** Boundaries are inclusive. Count entities across modelspace, all paperspaces and ordinary
   block definitions, once per stored entity, without expanding INSERTs; exclude tables, headers and structural records.
   Count raw LWPOLYLINE vertices before removing any redundant endpoint, in all those spaces. Size overflow returns
   `413/upload_too_large`; other overflows return `422/entity_limit`, `422/vertex_limit` or `422/total_vertex_limit`.
   Reject the entire file rather than truncate it. These caps bound the first local prototype; they are not a claim that
   arbitrary hostile files are safely sandboxed.
5. **Include every layer with at least one directly stored modelspace entity, even if all its entities are excluded.**
   Such a layer has `area: 0`, `included_count: 0`, its exclusion counts, and `area_m2: 0` when units are supported or `null`
   otherwise. Omit unused layer-table entries and layers appearing only outside modelspace.
6. **Keep outside-modelspace exclusions in a separate top-level bucket:**
   `excluded_outside_modelspace: {"paperspace": 0, "in_block": 0}`. Count graphical entities directly stored in every
   paperspace and ordinary block definition, once each, including unreferenced blocks. A block definition is counted once
   even when inserted multiple times; do not recurse or expand references. Modelspace and paperspace storage blocks must
   not also be counted as ordinary block definitions. A modelspace `INSERT` is itself `unsupported_type` on its own layer;
   its block's stored entities contribute separately to `in_block`. Structural records such as BLOCK/ENDBLK and SEQEND
   are not graphical entities. The bucket counts stored entities, not rendered block instances or their areas.

### Shared classification rules

- Each modelspace entity contributes either one inclusion or exactly one exclusion on its own layer. Outside-modelspace
  entities contribute only to their separate bucket. No entity is counted twice.
- For modelspace exclusions, evaluate in this order: `unsupported_type`, `open`, `has_bulge`,
  `non_default_extrusion`, insufficient distinct vertices or zero-length edges (`degenerate`), `self_intersecting`,
  then zero enclosed area (`degenerate`). In particular, a bow-tie is `self_intersecting`, even when its signed shoelace
  area is zero. Any nonzero bulge is excluded. Widths do not contribute to enclosed boundary area.
- A zero-area simple polygon is excluded. All coordinates and calculation results must be finite; otherwise reject the
  file with `422/non_finite_geometry`. Nonzero constant elevation is allowed: the reported area is planar XY area,
  not a volume, and extrusion must still be exactly `(0,0,1)`.
- Inspect file content, not just its extension or MIME label. A non-DXF payload or binary DXF returns
  `415/unsupported_format`; recognisable ASCII DXF with a structural parsing failure returns `422/invalid_dxf`.
  Audit errors or required audit repairs return `422/audit_errors`; do not return measurements from repaired data.
- If several limits fail, check upload bytes first, then entity count, per-polyline vertices, then total vertices.
- This is a subtotal of supported shapes, never a claim of total usable floor area. Non-goals do not become silently
  supported merely because a file parses.

## 5. Output contract (both builds must produce exactly this)

`area-report <file.dxf>` prints JSON to stdout; `POST /api/area` returns the same JSON.

```json
{
  "units": { "insunits": 6, "name": "m", "m2_factor": 1.0 },
  "notes": ["overlaps_not_merged", "holes_not_subtracted", "supported_modelspace_entities_only"],
  "excluded_outside_modelspace": { "paperspace": 0, "in_block": 0 },
  "layers": {
    "ROOMS": {
      "area": 84.6,
      "area_m2": 84.6,
      "included_count": 6,
      "excluded": { "open": 1, "has_bulge": 2, "unsupported_type": 3 },
      "unsupported_types": { "LINE": 2, "CIRCLE": 1 }
    }
  }
}
```

The example's numbers illustrate the schema; section 6 supplies executable acceptance expectations.

- Unit factors multiply drawing-unit area to produce m²: `mm: 0.000001`, `cm: 0.0001`, `m: 1`, `in: 0.00064516`,
  `ft: 0.09290304`. The corresponding `$INSUNITS` codes are 4, 5, 6, 1 and 2.
- Missing `$INSUNITS` is treated as code 0. Code 0 yields `name: "unitless"` and `m2_factor: null`; any other unsupported
  code yields `name: "unsupported"` and `m2_factor: null`, preserving its original code. Every layer's `area_m2` is then
  null, including zero-area layers. Never assume metres.
- `notes` always contains the three strings shown above, in that order. Both outside-modelspace counts are always present,
  including zeros. Layer exclusion maps contain only nonzero reason counts, or `{}` when none apply. An empty drawing
  has `layers: {}`. JSON key order and number spelling (`100` versus `100.0`) are not significant.
- Every layer has `unsupported_types`: a map from each unsupported entity's DXF type name (ezdxf `dxftype()`, e.g.
  `"INSERT"`, `"CIRCLE"`) to its count. Its values sum exactly to `excluded.unsupported_type`; it is `{}` when there
  are none. In AC7, `SYMBOLS.unsupported_types = {"INSERT": 2}`; in the CIRCLE boundary check, `{"CIRCLE": 1}`.
- On success, the CLI exits 0 and prints only the report JSON to stdout; the API responds 200 with that same JSON.
  `POST /api/area` accepts one multipart file field named `file`.
- On bad input, the CLI exits 2 and prints only the error JSON to stdout, for example
  `{"error": {"status": 422, "reason": "audit_errors"}}`. The API returns that same body with the matching HTTP status.
  Diagnostics go to stderr, never mixed into JSON. A file-level error contains no `layers` or partial measurements.
- Error bodies carry machine codes only (`status`, `reason`), never human-readable prose. Any UI maps each `reason` to
  its own message and hint.
- Any UI must show the `notes` prominently above the results, not as small secondary text: a layer total may include
  overlapping or nested shapes.

## 6. Acceptance cases

Unless specified otherwise, each case uses a separate valid ASCII DXF with `$INSUNITS = 6` (metres), zero bulges, default
extrusion, and no graphical entities besides those described. Layer and block table records do not count as geometry.
The fixtures must control default paperspace entities, including any viewports, so exclusion counts remain explicit.
Every successful case runs through both CLI and API and must produce equivalent JSON. Expected numbers are independently
derived from the dimensions below, not calculated by calling the production geometry function.

- **AC1 — one square:** Given a flagged-closed LWPOLYLINE with vertices `(0,0), (10,0), (10,10), (0,10)` on `ROOMS`,
  when the report runs, then `ROOMS.area = 100`, `area_m2 = 100`, `included_count = 1`, and `excluded = {}`.
- **AC2 — apparent closure is not the closed flag:** Given vertices `(0,0), (10,0), (10,10), (0,10), (0,0)` on `ROOMS`
  but the closed flag is unset, when the report runs, then `ROOMS.area = 0`, `area_m2 = 0`, `included_count = 0`, and
  `excluded = {"open": 1}`. Repeat without the final `(0,0)` and expect the same report.
- **AC3 — millimetres require squared conversion:** Given a flagged-closed rectangle with vertices
  `(0,0), (2000,0), (2000,3000), (0,3000)` on `ROOMS` and `$INSUNITS = 4`, when the report runs, then
  `units = {"insunits": 4, "name": "mm", "m2_factor": 0.000001}`, `ROOMS.area = 6000000`, `area_m2 = 6`,
  `included_count = 1`, and `excluded = {}`. A length conversion factor of `0.001` is not an area conversion factor.
- **AC4 — curved segment excluded:** Given AC1's square with first-vertex bulge `1` and its closed flag still set, when the
  report runs, then `ROOMS.area = 0`, `area_m2 = 0`, `included_count = 0`, and `excluded = {"has_bulge": 1}`.
- **AC5 — overlapping and nested shapes are summed:** Given two flagged-closed 10 × 10 squares on `ROOMS`, one at
  `(0,0)..(10,10)` and one at `(5,0)..(15,10)`, when the report runs, then `ROOMS.area = 200`, `area_m2 = 200`,
  `included_count = 2`, and `excluded = {}`; the overlap of 50 is not subtracted. In a separate fixture, replace the
  second square with a 2 × 2 square at `(2,2)..(4,4)` wholly inside the first; expect area and area_m2 `104`, count `2`,
  and no exclusions. The inner square is not treated as a hole.
- **AC6 — bow-tie excluded before zero-area classification:** Given a flagged-closed polyline with vertices
  `(0,0), (2,2), (0,2), (2,0)` on `ROOMS`, when the report runs, then `ROOMS.area = 0`, `area_m2 = 0`,
  `included_count = 0`, and `excluded = {"self_intersecting": 1}`. There is no `degenerate` exclusion.
- **AC7 — blocks and paperspace are not modelspace area:** Given an ordinary block `UNIT` containing one flagged-closed
  4 × 4 square on `BLOCK_ONLY`, two modelspace INSERT references to `UNIT` on `SYMBOLS`, and one flagged-closed 3 × 3 square
  in paperspace on `PAPER_ONLY`, when the report runs, then `layers` contains only `SYMBOLS` with `area = 0`, `area_m2 = 0`,
  `included_count = 0`, and `excluded = {"unsupported_type": 2}`. The outside bucket is exactly
  `{"paperspace": 1, "in_block": 1}`. `BLOCK_ONLY` and `PAPER_ONLY` are absent from `layers`; neither 32 nor 9 is added
  to any layer's area. The block definition is not counted twice because it has two references.
- **AC8 — bad input yields errors, not measurements:** Given the five bytes `hello` uploaded as `plan.dxf`, when processed,
  then the API returns 415 and body `{"error": {"status": 415, "reason": "unsupported_format"}}`; CLI exits 2 with the
  same body. Separately, a binary DXF returns that same error. A recognisable ASCII DXF truncated inside an entity so
  parsing fails returns 422 with reason `invalid_dxf`. A parseable DXF whose audit requires a repair or reports an error
  returns 422 with reason `audit_errors`. Every error body contains only `error`, never a partial report.
- **AC9 — unitless does not mean metres:** Given AC1's square with `$INSUNITS = 0`, when the report runs, then
  `units = {"insunits": 0, "name": "unitless", "m2_factor": null}`, `ROOMS.area = 100`, `area_m2 = null`,
  `included_count = 1`, and `excluded = {}`. Repeat with `$INSUNITS` absent and expect the same report. Separately,
  `$INSUNITS = 7` produces `{"insunits": 7, "name": "unsupported", "m2_factor": null}` and still no m² value.
- **AC10 — clockwise vertices still produce positive area:** Given a flagged-closed rectangle on `ROOMS` with clockwise
  vertices `(0,0), (0,2), (3,2), (3,0)`, when the report runs, then `ROOMS.area = 6`, `area_m2 = 6`,
  `included_count = 1`, and `excluded = {}`. Reversing the vertex order produces the same report. The signed shoelace
  result must not leak into the reported area.

### Boundary checks required by the decisions

These are part of the shared contract, not additional functionality. Run them identically against both builds.

| Input | Expected result |
|---|---|
| AC1 with an exact final duplicate `(0,0)` and closed flag set | Area 100, included 1, no exclusions |
| Closed triangle `(0,0), (0.0000000005,0), (0,1)` | Area `0.00000000025`, included 1; nearby vertices are not merged |
| Closed polyline `(0,0), (1,0), (1,0)` | Area 0, included 0, `degenerate: 1` |
| Closed rectangle of width `0.0004` and height `1` | Area and area_m2 `0.0004`, not rounded to 0 |
| One unsupported modelspace CIRCLE on `DETAILS` | `DETAILS` listed with area 0, area_m2 0, included 0, `unsupported_type: 1` |
| Same CIRCLE with unitless input | Same counts, `area_m2: null` |
| Valid empty drawing with unused declared layer `UNUSED` | `layers: {}`, both outside counts 0 |
| 5,242,880 input bytes | No upload-size rejection; content must still pass parsing, audit and other limits |
| 5,242,881 input bytes | `413/upload_too_large` |
| 10,000 stored graphical entities, other limits satisfied | No entity-limit rejection |
| 10,001 stored graphical entities | `422/entity_limit` |
| One polyline with 256 raw vertices, other limits satisfied | No per-polyline vertex-limit rejection |
| One polyline with 257 raw vertices | `422/vertex_limit`, even if it would otherwise be excluded |
| 20,000 total raw polyline vertices, other limits satisfied | No total-vertex-limit rejection |
| 20,001 total raw polyline vertices, each polyline within its cap | `422/total_vertex_limit` |

For supported units not already exercised by AC1 and AC3, a 1 × 1 square must return `area_m2` of `0.0001` for cm,
`0.00064516` for inches, and `0.09290304` for feet. All successful cases also assert that the sum of included and excluded
modelspace counts equals the number of directly stored modelspace graphical entities.

## 7. Non-goals for v1

Measuring curves/arcs, hatches, circles or block instances; subtracting holes; merging overlaps; per-layer overlap
detection or warnings (v2); 3D measurements; binary
DXF; drawing preview; AI chat; DWG or AutoCAD integration; public hosting. Counting unsupported entities is still required.
