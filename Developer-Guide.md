# Developer Guide

This page is the quick technical map for contributors.

## Code Layout
- `freecad/Corridor_Road/init_gui.py`
- `freecad/Corridor_Road/commands/`
- `freecad/Corridor_Road/objects/`
- `freecad/Corridor_Road/ui/`

![High-level code map diagram or folder tree capture](images/wiki-dev-code-layout.png)


## Key Runtime Policy
- Terrain/design/cut-fill runtime uses DEM-style regular XY grid sampling.
- Daylight terrain source in section generation is mesh based.
- Coordinate handling uses project-level local/world transform policy.
- 3D centerline wire is a display object; station-based design logic must not treat its visible wire as the engineering source of truth.
- `HorizontalAlignment` transition curves now prefer BSpline source edges, while `Centerline3DDisplay` defaults to `SmoothSpline` for viewer-facing wire output.
- If the 3D centerline still looks zig-zag or slightly wiggly during zoom/pan, treat that as a display/rendering symptom first, then inspect source/display diagnostics such as `TransitionGeometryMode`, `EdgeTypeSummary`, `DisplayWireMode`, and `ActiveWireDisplayMode`.

## Main Objects
- `HorizontalAlignment`: horizontal geometry + key stations
- `Stationing`: station list generation
- `ProfileBundle` / `VerticalAlignment`: EG/FG data and vertical geometry
- `Centerline3DDisplay`: viewer-facing centerline rendering
- `RegionPlan`: alignment-owned region authoring model with grouped `Base Regions`, `Overrides`, and `Hints`
- `SectionSet`: station resolve + section generation + daylight
- `CorridorLoft`: corridor surface generation from sections
- `DesignTerrain` / `CutFillCalc`: grid sampling based terrain/analysis

Object link chain (typical):
`HorizontalAlignment -> Stationing -> ProfileBundle/VerticalAlignment -> Centerline3DDisplay -> RegionPlan -> SectionSet -> CorridorLoft -> DesignTerrain/CutFillCalc`

## Corridor Stability Notes
- `SectionSet` keeps section frame continuity using previous normal direction.
- Daylight side-width changes are smoothed by `AssemblyTemplate.DaylightMaxWidthDelta`.
- `CorridorLoft.AutoFixSectionOrientation` tries to reverse section point order only when neighboring-section comparison strongly suggests a left/right flip.
- `CorridorLoft.AutoFixedSectionCount` reports how many sections were auto-corrected during build.
- If full loft still fails, adaptive segmented fallback is used and failed ranges are recorded in status.

Role split:
- `DesignGradingSurface` is the section-faithful reference mesh. It connects neighboring section points directly and is the easiest object to compare against generated section lines.
- `CorridorLoft` is the range-aware `Part` result. It should still follow the same section contract, but it also has to preserve corridor span meaning such as `split_only`, `skip_zone`, and notch-aware structure handling.
- If the two outputs disagree visually, first confirm whether the issue is true section-contract drift or a corridor-span/range behavior difference.

Quick comparison:
- `CorridorLoft`: keep corridor span meaning and downstream `Part` shape identity.
- `DesignGradingSurface`: show the most section-faithful strip-style reference surface.

Connectivity strategy:
- legacy `loft` behavior means handing section wires to a loft engine and letting it infer point correspondence
- preferred section-strip behavior means consuming the ordered points from `SectionSet` and connecting adjacent stations point-to-point
- `CorridorLoft` should add corridor span packaging on top of that section contract, not replace it with a different connectivity rule

Practical debugging order:
1. Inspect section wires before inspecting loft output.
2. Reduce section density before changing corridor connectivity strategy.
3. Separate base corridor issues from daylight-induced issues.
4. Use ruled surface during diagnosis, then relax settings if stable.

## UI Entry Points
- `cmd_new_project.py`
- `cmd_edit_alignment.py`
- `cmd_generate_stations.py`
- `cmd_generate_centerline3d.py`
- `cmd_generate_sections.py`
- `cmd_generate_corridor_loft.py`
- `cmd_import_pointcloud_dem.py`

Command-id note:
- Preferred command id is `CorridorRoad_GenerateCorridor`.
- Legacy alias `CorridorRoad_GenerateCorridorLoft` is intentionally retained for compatibility with older toolbars and macros.
- Project hidden link property is still named `CorridorLoft` for file compatibility; new code should prefer corridor helper functions instead of reading that property name directly.
- Proxy/module names such as `CorridorLoft` also remain internal compatibility names for this cycle; do not start broad internal renames while geometry migration is still active.

## Completion Message Policy
- Stations, 3D Centerline, Sections, and Corridor commands should show completion dialogs on successful run.
- Keep error behavior separate: warnings/errors should not show success dialogs.
- Include simple runtime summary in dialog where possible (count/status).

## Task-Panel Consistency Notes
- `Manage Region Plan` uses `Workflow` as the primary editing surface with grouped `Base Regions`, `Overrides`, and `Hints`.
- `Manage Region Plan > Advanced` is a flat runtime preview/export surface for existing plans.
- Direct flat-row editing is only available while creating a new `RegionPlan`.
- `Seed From Project` must create managed hints first; hints do not silently become confirmed design rows.
- `Station Timeline`, `Base Regions`, `Overrides`, and `Hints` row tinting must stay readable in both FreeCAD light and dark themes.
- `3D Centerline` task panel should keep display wording explicit:
  - optional `RegionPlan` / `StructureSet` source pickers
  - `Wire Display Mode` with `SmoothSpline` as the default user-facing mode and `Polyline` retained for debugging
  - semantic split toggles for region/structure boundaries and transitions
  - boundary-marker child objects under the main centerline object instead of exposing tree-level segment objects as the primary visual model
  - optional endpoint markers for explicit start/end review
  - no user-facing sampling or chord-error tuning; internal display-point generation now stays behind the task-panel UX
  - preferred runtime/result naming is now `Display*`; older `Sampled*` / `Sampling*` compatibility shadows have been removed from `Centerline3DDisplay`
  - property view should also hide raw display-point arrays and internal segmentation row payloads
  - completion/status text reminding users that station-based frames remain the engineering source of truth
  - source/display diagnostics kept distinct so users can tell whether jaggedness comes from source transition geometry or display wire mode

## 3D Centerline Confidence Note
- `Centerline3DDisplay` is a viewer-facing wire and is not the engineering source of truth.
- `HorizontalAlignment` transition spirals now prefer fitted BSpline source edges; `Centerline3DDisplay` adds an independent display-layer `SmoothSpline` / `Polyline` choice on top of that source.
- `Polyline` remains a supported debug/display comparison mode; cleanup work on 3D centerline UX must not remove it.
- `SectionSet`, structure frame placement, and corridor generation continue to evaluate the alignment/profile model at stations rather than inheriting geometric truth from the visible wire.
- A visibly segmented 3D centerline can still make the model look less trustworthy to users even when the station-based calculations are correct.
- Preferred debugging order is:
  - inspect source diagnostics (`TransitionGeometryMode`, `EdgeTypeSummary`)
  - inspect display diagnostics (`DisplayWireMode`, `ActiveWireDisplayMode`)
  - only then inspect internal display-point density if debugging really requires it
- Region/structure semantic segmentation may intentionally create more visible wire splits without changing downstream station-based engineering numbers.

## Test Samples
- Point cloud: `tests/samples/pointcloud_utm_realistic_hilly.csv`
- Alignment: `tests/samples/alignment_utm_realistic_hilly.csv`

## Documentation Update Policy
1. If command behavior changes, update `README.md` and related wiki page together.
2. If CSV schema changes, update `CSV-Format.md` and sample files together.
3. Add `Last verified with commit` to changed wiki pages.
4. When task-panel color or tint behavior changes, verify readability in both FreeCAD light and dark themes and update the related wiki page if user-visible contrast rules changed.

## Recommended Contribution Flow
1. Reproduce issue using sample files.
2. Patch command/object/ui with minimal scope.
3. Verify with real command flow in FreeCAD.
4. Update docs/wiki draft pages under `docs/wiki`.
5. Sync approved pages to GitHub Wiki repo.

## Debug Checklist For Field Issues
1. Capture command click path and timestamp.
2. Save report view/log message text.
3. Capture source object status fields before and after recompute.
4. Attach minimal CSV reproducer when possible.

---
Last verified with commit: `5174237`
