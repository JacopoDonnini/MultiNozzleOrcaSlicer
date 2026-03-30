# Multi-Nozzle Research (OrcaSlicer)

## Status

Phase 1 complete. This document is the authoritative pre-implementation research note for mixed-nozzle-by-role support.

Current scope of this document:

- architecture and data-flow audit
- code-backed feasibility analysis
- candidate strategy comparison
- v1 recommendation and phased implementation plan

This pass is docs-only. No slicer behavior, GUI behavior, or preset migration has been changed.

## Goal

Evaluate whether OrcaSlicer can support different physical nozzle diameters within one print, starting with this narrow use case:

- smaller nozzle for outer walls
- larger nozzle for sparse infill

The core question is not whether line width can vary. The core question is whether OrcaSlicer can support a coherent backend model where role selection can resolve to different real tools with different `nozzle_diameter` values, and where that selection remains consistent from slicing through G-code emission.

## Executive Summary

The strongest finding from this audit is that OrcaSlicer already has a meaningful backend path for this feature. A prototype of "small nozzle for walls, large nozzle for sparse infill" is already expressible today on a real multi-tool printer profile by using existing role filament settings such as `wall_filament` and `sparse_infill_filament`.

The project therefore looks much more like feature hardening than feature invention.

The core execution path already exists:

`role -> selected tool -> selected tool nozzle_diameter -> Flow -> tool ordering -> G-code tool change`

That path is visible in:

- `src/libslic3r/PrintRegion.cpp::PrintRegion::extruder`
- `src/libslic3r/PrintRegion.cpp::PrintRegion::flow`
- `src/libslic3r/LayerRegion.cpp::LayerRegion::flow`
- `src/libslic3r/Fill/Fill.cpp::group_fills`
- `src/libslic3r/GCode/ToolOrdering.cpp::LayerTools::extruder`
- `src/libslic3r/GCode.cpp::GCode::set_extruder`

However, OrcaSlicer is not fully mixed-nozzle-safe today. Several paths still assume the first nozzle or equal nozzle diameters, especially in:

- `src/libslic3r/PrintObject.cpp::PrintObject::detect_overhangs_for_lift`
- `src/libslic3r/GCode/ToolOrdering.cpp::ToolOrdering::generate_first_layer_tool_order`
- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::split_top_surfaces`
- `src/libslic3r/Support/TreeSupport.cpp::TreeSupport::detect_overhangs`
- `src/libslic3r/Support/TreeSupport.cpp::TreeSupport::draw_circles`
- `src/libslic3r/GCode/WipeTower.cpp::WipeTower::WipeTower`
- `src/libslic3r/GCode/WipeTower2.cpp`

Recommended direction for v1:

- do not fake the feature with width-only tricks
- reuse the existing role-to-tool backend path
- keep v1 backend-first and narrow
- harden or guard the unsafe sites instead of inventing a new top-level abstraction immediately

## Implementation Principle

The v1 design should follow OrcaSlicer's existing execution model instead of inventing a parallel abstraction:

`role -> selected tool -> selected tool nozzle_diameter -> Flow -> tool ordering -> G-code tool change`

In concrete Orca terms:

- role selection happens through region/process settings such as `wall_filament`, `sparse_infill_filament`, and `solid_infill_filament`
- tool selection by role is implemented in `src/libslic3r/PrintRegion.cpp::PrintRegion::extruder`
- nozzle diameter is then read from the selected tool in `src/libslic3r/PrintRegion.cpp::PrintRegion::flow`
- the resulting `Flow` object drives width and spacing
- layer and tool planning is handled by `src/libslic3r/GCode/ToolOrdering.cpp`
- final tool changes are emitted in `src/libslic3r/GCode.cpp::GCode::set_extruder`

This means the project is primarily about hardening and constraining an existing backend path, not replacing it.

## Direct Answer: Is The Feature Already Partly Expressible Today?

Yes, partially.

A prototype of "small nozzle for walls, large nozzle for sparse infill" is already achievable today if all of the following are true:

- the printer profile is a real multi-tool profile with multiple `nozzle_diameter` entries
- walls and infill are assigned to different tools with existing settings such as `wall_filament` and `sparse_infill_filament`
- the print avoids unsupported or unsafe subsystems such as mixed-nozzle wipe tower and mixed-nozzle tree support

Code-backed basis:

- `src/libslic3r/PrintConfig.cpp` defines `wall_filament`, `sparse_infill_filament`, `solid_infill_filament`, and `nozzle_diameter`
- `src/libslic3r/PrintRegion.cpp::PrintRegion::extruder` maps wall, sparse infill, and solid infill roles to different configured tools
- `src/libslic3r/PrintRegion.cpp::PrintRegion::flow` reads the nozzle diameter from the selected tool and builds the corresponding `Flow`
- `src/libslic3r/GCode/ToolOrdering.cpp::ToolOrdering::collect_extruders` and `src/libslic3r/GCode.cpp::GCode::set_extruder` already propagate those tool choices into printing order and emitted G-code

What fails today is not the existence of this path. What fails today is robustness around code sites that still assume:

- nozzle 0
- wall nozzle for non-wall geometry calculations
- equal nozzle diameters in wipe tower logic
- tree support line width derived from the first nozzle

## Repository And Architecture Map

### Main modules relevant to this feature

Config and profile handling:

- `src/libslic3r/PrintConfig.cpp`
- `src/libslic3r/PrintConfig.hpp`
- `src/slic3r/GUI/ConfigManipulation.cpp`
- `resources/profiles/`

Slicing pipeline:

- `src/libslic3r/Print.cpp::Print::process`
- `src/libslic3r/PrintObjectSlice.cpp::PrintObject::slice`
- `src/libslic3r/PrintObject.cpp::PrintObject::make_perimeters`
- `src/libslic3r/PrintObject.cpp::PrintObject::prepare_infill`
- `src/libslic3r/PrintObject.cpp::PrintObject::infill`
- `src/libslic3r/PrintObject.cpp::PrintObject::generate_support_material`

Perimeters:

- `src/libslic3r/Layer.cpp::Layer::make_perimeters`
- `src/libslic3r/LayerRegion.cpp::LayerRegion::make_perimeters`
- `src/libslic3r/PerimeterGenerator.cpp`

Infill:

- `src/libslic3r/PrintObject.cpp::PrintObject::prepare_infill`
- `src/libslic3r/PrintObject.cpp::PrintObject::infill`
- `src/libslic3r/Layer.cpp::Layer::make_fills`
- `src/libslic3r/Fill/Fill.cpp::group_fills`

Extrusion entities and roles:

- `src/libslic3r/ExtrusionEntity.hpp`

Tool and nozzle handling:

- `src/libslic3r/PrintRegion.cpp`
- `src/libslic3r/Flow.cpp`
- `src/libslic3r/GCode/ToolOrdering.cpp`
- `src/libslic3r/GCode.cpp`

Support and tree support:

- `src/libslic3r/Flow.cpp`
- `src/libslic3r/PrintObject.cpp::PrintObject::generate_support_material`
- `src/libslic3r/Support/TreeSupport.cpp`

Tool changes, purge, and wipe tower:

- `src/libslic3r/GCode.cpp`
- `src/libslic3r/GCode/WipeTower.cpp`
- `src/libslic3r/GCode/WipeTower2.cpp`
- `src/libslic3r/GCode/ToolOrdering.cpp`

### Data flow from settings to G-code

1. Machine, process, and object settings are defined in `src/libslic3r/PrintConfig.cpp`, including `nozzle_diameter`, `wall_filament`, `sparse_infill_filament`, and `solid_infill_filament`.
2. Object and region configs are normalized before slicing. Tool lists for each object are collected by `src/libslic3r/PrintRegion.cpp::PrintRegion::collect_object_printing_extruders` and `src/libslic3r/PrintObject.cpp::PrintObject::object_extruders`.
3. Geometry is sliced into layer-region surfaces through `src/libslic3r/PrintObjectSlice.cpp::slice_volumes_inner`, `src/libslic3r/PrintObjectSlice.cpp::slices_to_regions`, and `src/libslic3r/PrintObjectSlice.cpp::PrintObject::slice`.
4. Perimeters are generated by `Print::process -> PrintObject::make_perimeters -> Layer::make_perimeters -> LayerRegion::make_perimeters`.
5. Infill regions are prepared by `Print::process -> PrintObject::prepare_infill`, then toolpaths are generated by `PrintObject::infill -> Layer::make_fills -> Fill::group_fills`.
6. Role-to-tool selection and role-to-flow construction happen via `src/libslic3r/PrintRegion.cpp::PrintRegion::extruder` and `src/libslic3r/PrintRegion.cpp::PrintRegion::flow`.
7. Layer tool usage is collected by `src/libslic3r/GCode/ToolOrdering.cpp::ToolOrdering::collect_extruders`.
8. Real tool changes are emitted during export by `src/libslic3r/GCode.cpp::GCode::set_extruder`, with wipe/nozzle-change integration handled by `src/libslic3r/GCode.cpp::WipeTowerIntegration::append_tcr` and the `WipeTower` code.

## Core Evidence Ledger

### Claim 1: Role-based tool selection already drives flow construction for walls

Evidence:

- `src/libslic3r/PrintRegion.cpp::PrintRegion::extruder`
- `src/libslic3r/PrintRegion.cpp::PrintRegion::flow`
- `src/libslic3r/LayerRegion.cpp::LayerRegion::flow`
- `src/libslic3r/LayerRegion.cpp::LayerRegion::make_perimeters`

Call chain:

`Print::process -> PrintObject::make_perimeters -> Layer::make_perimeters -> LayerRegion::make_perimeters -> LayerRegion::flow -> PrintRegion::flow`

What the code is doing:

- `PrintRegion::extruder` maps `frPerimeter` and `frExternalPerimeter` to `m_config.wall_filament`
- `PrintRegion::flow` selects the width key for the role, then reads `print_config.nozzle_diameter.get_at(extruder(role) - 1)`
- the selected nozzle diameter is passed into `Flow::new_from_config_width`

Confidence:

- High

## Confirmed Facts

- Mixed-nozzle-by-role is already partly expressible today through the existing role-to-tool path.
- The core backend model is `role -> selected tool -> selected tool nozzle_diameter -> Flow -> tool ordering -> G-code tool change`.
- The first safe v1 slice should stay backend-only and explicitly reject unsupported mixed-nozzle combinations instead of trying to partially support them.

## v1 Supported / Unsupported Matrix

| Case | v1 status | Notes |
|---|---|---|
| Real multi-tool printer with different physical nozzle diameters | Supported | Core target |
| Outer walls on smaller nozzle, sparse infill on larger nozzle | Supported | Primary first use case |
| Existing role filament settings as control plane | Supported | Reuse `wall_filament`, `sparse_infill_filament`, `solid_infill_filament` |
| Backend-only execution using current config model | Supported | Preferred v1 path |
| Single physical nozzle pretending to be multiple nozzle sizes | Unsupported | Not a v1 goal |
| GUI-first workflow | Unsupported in v1 | Backend first |
| Profile migration / automatic preset conversion for the feature | Unsupported in v1 | Manual setup only at first |
| Mixed-nozzle with prime tower / wipe tower | Unsupported in v1 | Rejected in `Print::validate` |
| Mixed-nozzle tree support | Unsupported in v1 | Rejected in `Print::validate` |
| Mixed-nozzle support with `support_filament == 0` or current-tool ambiguity | Unsupported or guarded in v1 | Still needs later audit |

## First Implementation Slice

The first implementation slice is intentionally narrow:

- backend only
- no GUI changes
- no profile migration
- no wipe tower mixed-nozzle support
- no tree support mixed-nozzle support

This slice is only meant to harden the existing backend wall/infill path and to gate obviously unsafe combinations before slicing proceeds.

## Implementation Update: Milestone 1

### Files changed

- `src/libslic3r/Print.cpp`
- `docs/multi_nozzle_research.md`

### Exact code site changed

- `src/libslic3r/Print.cpp::Print::validate`

### Rationale

This milestone is deliberately limited to validation and feature gating. The goal is to define the v1-safe operating envelope without changing geometry generation, tool ordering, or flow construction yet.

### What changed in `Print::validate`

- added a localized check for whether the current print actually uses multiple nozzle diameters across its used extruders
- reject mixed-nozzle prints when prime tower or wipe tower logic is active
- reject mixed-nozzle prints when tree support is active
- keep the existing prime-tower filament-diameter warning path for non-mixed-nozzle cases

### V1 contract now enforced by code

- mixed-nozzle-by-role v1 is only intended for the backend wall/infill path
- mixed-nozzle plus prime tower is rejected
- mixed-nozzle plus Organic or tree support is rejected
- standard single-nozzle prints and standard same-nozzle multi-tool prints continue through the existing validation path

## Implementation Update: Milestone 2

### Files changed

- `src/libslic3r/PrintObject.cpp`
- `src/libslic3r/GCode/ToolOrdering.cpp`
- `docs/multi_nozzle_research.md`

### Exact code sites changed

- `src/libslic3r/PrintObject.cpp::PrintObject::detect_overhangs_for_lift`
- `src/libslic3r/GCode/ToolOrdering.cpp::ToolOrdering::generate_first_layer_tool_order(const Print&)`
- `src/libslic3r/GCode/ToolOrdering.cpp::ToolOrdering::generate_first_layer_tool_order(const PrintObject&)`

### Rationale for each change

`PrintObject::detect_overhangs_for_lift`

- this function is object-level and does not know the exact active wall tool for each island when it computes the auto-lift overhang mask
- the previous `nozzle_diameter.get_at(0)` assumption was unsafe for mixed-nozzle-by-role
- the new code keeps the existing object-level `line_width` behavior, but replaces nozzle 0 with a conservative wall-based fallback: the maximum wall nozzle used by the object's regions

`ToolOrdering::generate_first_layer_tool_order`

- these overloads already iterate `LayerRegion` objects and already know each region's `wall_filament`
- the previous code still derived width from nozzle 0
- the new code computes first-layer width from the wall tool attached to each region, which is the correct existing role/tool source for this path

### Remaining risks or assumptions

- `detect_overhangs_for_lift` still uses an object-wide generic `line_width`, because the function does not have a safe per-island active-tool abstraction at this stage
- the new `detect_overhangs_for_lift` nozzle choice is intentionally conservative: it prefers avoiding under-detection of overhangs in mixed-wall-nozzle cases
- the `PrintObject` overload of `generate_first_layer_tool_order` still follows its existing width-key semantics and does not broaden into a larger first-layer flow refactor

## Implementation Update: Milestone 3

### Files changed

- `src/libslic3r/PerimeterGenerator.cpp`
- `docs/multi_nozzle_research.md`

### Exact code site changed

- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::split_top_surfaces`

### Rationale

This milestone remains intentionally narrow. `split_top_surfaces` already had the information needed for the approved v1 wall-plus-sparse-infill path: it had both `wall_filament` and `sparse_infill_filament`, plus `print_config.nozzle_diameter`. The unsafe part was not the whole function, but the final `fill_clip` width calculation, which derived sparse infill width from the wall tool's nozzle.

`sparse_infill_filament` is not guaranteed to be strictly positive at this call site. The option is defined with default `1` in `src/libslic3r/PrintConfig.cpp`, but region normalization in `src/libslic3r/PrintObject.cpp::region_config_from_model_volume` only clamps out-of-range extruders and does not rewrite `0`. That matches the existing defensive behavior in `src/libslic3r/PrintRegion.cpp::PrintRegion::flow`, which lets `get_at()` fall back to the first nozzle entry when the role extruder id is `0`, and the helper added in `src/libslic3r/GCode/ToolOrdering.cpp` in Milestone 2.

### What changed in `split_top_surfaces`

- kept perimeter and bridge-side calculations bound to the existing wall/perimeter flows
- renamed the wall nozzle lookup to make that role explicit in the bridge margin path
- changed the final sparse-infill-adjacent `fill_clip` calculation to read `nozzle_diameter` from `sparse_infill_filament` instead of `wall_filament`
- added a narrow defensive fallback so `sparse_infill_filament <= 0` resolves to the first nozzle entry, matching the existing role-flow and first-layer-ordering defensive pattern
- kept the existing width-resolution behavior by still using `sparse_infill_line_width` first and only falling back to `Flow::auto_extrusion_width(frInfill, nozzle_diameter)` when needed

### What was fixed

- `split_top_surfaces` no longer blindly uses the wall tool's nozzle when computing the sparse-infill width that contracts `fill_clip`
- the `fill_clip` used later for `top_infill_exp` is now aligned with the sparse infill tool in mixed-nozzle wall-plus-sparse-infill prints

### Remaining risks or assumptions

- the bridge-margin path inside `split_top_surfaces` still uses the wall nozzle, which is consistent with the current perimeter/bridge-side logic and was left untouched for this milestone
- `split_top_surfaces` still does not have a dedicated sparse-infill `Flow` object; this milestone only fixes the nozzle source for the sparse-infill width lookup already present in the function
- solid and top solid infill still share neighboring boundary logic in broader `PerimeterGenerator` paths and remain deferred

## Implementation Update: Milestone 4

### Files changed

- `src/libslic3r/Slicing.cpp`
- `docs/multi_nozzle_research.md`

### Exact code site inspected

- `src/libslic3r/Slicing.cpp::SlicingParameters::create_from_config`
- `src/libslic3r/Slicing.cpp::min_layer_height_from_nozzle`
- `src/libslic3r/Slicing.cpp::max_layer_height_from_nozzle`
- `src/libslic3r/PrintObject.cpp::PrintObject::object_extruders`
- `src/libslic3r/PrintRegion.cpp::PrintRegion::collect_object_printing_extruders`

### Was the bug confirmed?

Yes. The indexing bug in the `object_extruders` path is real.

### Evidence and rationale

- `src/libslic3r/PrintObject.cpp::PrintObject::object_extruders` explicitly documents and returns 0-based extruder indices
- `src/libslic3r/PrintRegion.cpp::PrintRegion::collect_object_printing_extruders` also pushes `extruder_id - 1`, confirming the same 0-based representation
- `src/libslic3r/Slicing.hpp` documents `Slicing::min_layer_height_from_nozzle` and `Slicing::max_layer_height_from_nozzle` as taking 1-based nozzle indices
- the local `PrintConfig` helpers in `src/libslic3r/Slicing.cpp` use `idx_nozzle - 1` when indexing `min_layer_height`, `max_layer_height`, and `nozzle_diameter`
- before this fix, `SlicingParameters::create_from_config` passed each 0-based `object_extruders` entry directly into those 1-based helpers

That meant:

- extruder index `0` mapped to helper input `0`, which falls back to the first nozzle entry
- extruder index `1` also mapped to the first nozzle entry because the helper subtracts `1`
- more generally, every non-zero object extruder was shifted down by one nozzle slot in the layer-height limit path

### What changed

- `src/libslic3r/Slicing.cpp::SlicingParameters::create_from_config` now adds `1` when passing `object_extruders` entries into `min_layer_height_from_nozzle` and `max_layer_height_from_nozzle`
- added a short code comment documenting the representation mismatch:
  - `object_extruders` is 0-based
  - the helpers are 1-based
  - helper input `0` is reserved for the existing first-nozzle fallback

### Why this fix is correct

- it changes only the confirmed bad caller
- it keeps the existing support-filament paths unchanged, because those are already 1-based and were correct
- it keeps the existing `object_extruders.empty()` fallback unchanged
- it preserves the established helper semantics instead of refactoring unrelated slicing code

### Remaining risks or assumptions

- this milestone resolves the confirmed off-by-one in `SlicingParameters::create_from_config`
- the dynamic `Slicing::min_layer_height_from_nozzle` and `Slicing::max_layer_height_from_nozzle` APIs remain 1-based by contract and were not changed

## Checkpoint Update: Deferred `PerimeterGenerator` Sites

### Scope of this checkpoint

This checkpoint is analysis only. No code was changed. The goal was to decide whether the remaining deferred `PerimeterGenerator` sites are actually required for the approved narrow v1 contract:

- real multi-tool printing
- walls on one tool/nozzle
- sparse infill on another tool/nozzle
- backend-only hardening

### Exact code sites inspected

- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_classic`
- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_arachne`
- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::generate_lower_polygons_series`
- `src/libslic3r/LayerRegion.cpp::LayerRegion::make_perimeters`
- `src/libslic3r/Fill/Fill.cpp::group_fills`
- `src/libslic3r/PerimeterGenerator.hpp::PerimeterGenerator`

### Classification summary

| Function | Unsafe assumption found? | Affected role/path | Practical impact on narrow v1 wall + sparse infill path | Classification |
|---|---|---|---|---|
| `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_classic` | Yes | `stInternal` fill-surface boundary generation still uses `solid_infill_flow.scaled_spacing()` | Yes | Required next for v1 correctness |
| `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_arachne` | Yes | `stInternal` fill-surface boundary generation still uses `solid_infill_flow.scaled_spacing()` | Yes | Required next for v1 correctness |
| `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::generate_lower_polygons_series` | Not for the narrow v1 contract | wall overhang detection and perimeter support sampling | No direct sparse-infill impact under the current v1 scope | Deferred future hardening |

### `process_classic`

Evidence:

- `src/libslic3r/LayerRegion.cpp::LayerRegion::make_perimeters` sets `g.solid_infill_flow = this->flow(frSolidInfill)`
- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_classic` reads `solid_infill_spacing` from that `solid_infill_flow`
- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_classic` appends the resulting region to `fill_surfaces` as `stInternal`
- `src/libslic3r/Fill/Fill.cpp::group_fills` later maps `stInternal` to `frInfill`, `layerm.region().extruder(frInfill)`, and sparse-infill flow/spacing

What the code is doing:

- `process_classic` computes `solid_infill_spacing` from `this->solid_infill_flow.scaled_spacing()`
- it then uses that spacing in the generic internal-fill boundary logic:
  - `infill_peri_overlap` and `top_infill_peri_overlap`
  - `min_perimeter_infill_spacing`
  - `infill_exp`
  - `polyWithoutOverlap`
- those polygons are appended as `stInternal`, not `stInternalSolid`

Why this is unsafe:

- `stInternal` is the normal sparse-infill surface type
- the geometry is therefore being shaped with the solid-infill tool/nozzle, then later printed with the sparse-infill tool/nozzle

Concrete failure if left unchanged:

- if the sparse infill nozzle is larger than the solid-infill nozzle, narrow internal regions may survive collapse tests even though the sparse infill tool cannot fit them cleanly
- if the sparse infill nozzle is smaller than the solid-infill nozzle, valid sparse infill regions may be trimmed too aggressively or overlap margins may be oversized
- in both cases, the perimeter-to-sparse-infill boundary is wrong for mixed-nozzle-by-role

Conclusion:

`process_classic` is required next if the narrow v1 contract is meant to be correct on the classic wall generator path.

### `process_arachne`

Evidence:

- `src/libslic3r/LayerRegion.cpp::LayerRegion::make_perimeters` also provides `solid_infill_flow` to the Arachne path
- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_arachne` reads `solid_infill_spacing`
- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_arachne` appends the resulting internal region as `stInternal`
- `src/libslic3r/Fill/Fill.cpp::group_fills` later prints `stInternal` with sparse-infill role/tool/spacing

What the code is doing:

- `process_arachne` computes `solid_infill_spacing` from `this->solid_infill_flow.scaled_spacing()`
- it uses that value in the generic internal-fill geometry:
  - `min_perimeter_infill_spacing`
  - `infill_exp`
  - `polyWithoutOverlap`
- the produced surfaces are appended as `stInternal`

Why this is unsafe:

- the same role mismatch exists here as in `process_classic`: sparse-infill surfaces are being sized with solid-infill spacing
- unlike `split_top_surfaces`, this is not just a top-surface edge case; it affects the main Arachne internal-fill boundary path

Concrete failure if left unchanged:

- sparse infill generated from `stInternal` can be over-trimmed or under-collapsed relative to the actual sparse infill nozzle
- this would show up as incorrect wall-to-infill clearance or survivability of thin sparse regions on Arachne-generated prints

Conclusion:

`process_arachne` is required next if the narrow v1 contract is meant to hold when Arachne is enabled.

### `generate_lower_polygons_series`

Evidence:

- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::generate_lower_polygons_series` reads `nozzle_diameter` from `config->wall_filament`
- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_classic` uses its output to populate:
  - `m_lower_polygons_series`
  - `m_external_lower_polygons_series`
  - `m_smaller_external_lower_polygons_series`
- `src/libslic3r/PerimeterGenerator.cpp::traverse_loops` consumes those series only for perimeter overhang detection and `erOverhangPerimeter` splitting

What the code is doing:

- it builds a small series of lower-layer offsets from the current perimeter width and the wall nozzle diameter
- those sampled polygons are used only to decide how perimeter paths are split into supported and overhang segments

Why this is not currently required for narrow v1:

- under the approved v1 contract, all walls still come from `wall_filament`
- this function does not shape sparse-infill regions or `stInternal` boundaries
- its wall-nozzle assumption only becomes problematic if wall roles themselves are split across different nozzles or if perimeter-only overhang heuristics are expanded later

Concrete failure if left unchanged:

- no direct sparse-infill geometry error is proven for the approved wall-plus-sparse-infill v1 scope
- any remaining issue here is limited to wall overhang sampling, not the sparse infill execution path

Conclusion:

`generate_lower_polygons_series` should stay deferred for now.

### Recommended next backend milestone

The single best next backend milestone is one narrow `PerimeterGenerator` infill-boundary pass covering both:

- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_classic`
- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_arachne`

Target only the geometry that is later appended as `stInternal`, and make that path use sparse-infill spacing instead of solid-infill spacing. Do not widen into overhang-wall sampling, wipe tower, tree support, or broader perimeter refactors in the same milestone.

## Implementation Update: Milestone 5

### Files changed

- `src/libslic3r/PerimeterGenerator.cpp`
- `docs/multi_nozzle_research.md`

### Exact code sites changed

- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_classic`
- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_arachne`
- local helper added in `src/libslic3r/PerimeterGenerator.cpp` for sparse-infill spacing used only by `stInternal` boundary geometry

### Rationale

The previous checkpoint confirmed that both perimeter generators were still shaping geometry later appended as `stInternal` with `solid_infill_flow.scaled_spacing()`. That was a confirmed role mismatch because `src/libslic3r/Fill/Fill.cpp::group_fills` later maps `stInternal` to sparse infill role/tool/flow.

### What changed

- added a small local helper that reconstructs sparse infill spacing from the existing role data already available in `PerimeterGenerator`:
  - `sparse_infill_filament`
  - `sparse_infill_line_width`
  - object `line_width` fallback
  - object nominal `layer_height`
  - `print_config.nozzle_diameter`
- the helper uses the same defensive fallback pattern already established elsewhere in this work:
  - if `sparse_infill_filament <= 0`, use the first nozzle entry
- `process_classic` now uses sparse infill spacing only in the boundary math that later becomes `stInternal`
- `process_arachne` now uses sparse infill spacing only in the boundary math that later becomes `stInternal`

### What was fixed

- `stInternal` boundary geometry in `process_classic` no longer uses solid-infill spacing for:
  - perimeter overlap sizing
  - minimum surviving internal-fill width
  - the resulting `stInternal` fill region
- `stInternal` boundary geometry in `process_arachne` no longer uses solid-infill spacing for:
  - minimum surviving internal-fill width
  - the resulting `stInternal` fill region

### Why this fix is correct for v1

- it changes only geometry later appended as `stInternal`
- it does not alter:
  - gap fill flow selection
  - solid infill or top solid infill behavior
  - wall overhang sampling
  - wipe tower or tree support behavior
- it aligns `PerimeterGenerator` boundary shaping with the sparse infill role/tool that is already used downstream when `stInternal` surfaces are emitted

### Remaining risks or assumptions

- `generate_lower_polygons_series` still uses wall nozzle diameter and remains intentionally deferred because no direct sparse-infill correctness issue is proven there for the current v1 scope
- broader solid/top-solid boundary logic remains outside this milestone

## Readiness Checkpoint: Narrow v1 Backend Path

### Scope of this checkpoint

This is a backend readiness checkpoint for the approved narrow v1 contract only:

- real multi-tool printers
- walls on one tool/nozzle
- sparse infill on another tool/nozzle
- backend-only support
- mixed-nozzle wipe tower and tree support remain unsupported

No code was changed in this checkpoint.

### End-to-end backend path reviewed

The currently hardened backend path is:

- `src/libslic3r/PrintRegion.cpp::PrintRegion::extruder`
- `src/libslic3r/PrintRegion.cpp::PrintRegion::flow`
- `src/libslic3r/PrintObject.cpp::PrintObject::detect_overhangs_for_lift`
- `src/libslic3r/GCode/ToolOrdering.cpp::ToolOrdering::generate_first_layer_tool_order`
- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::split_top_surfaces`
- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_classic`
- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_arachne`
- `src/libslic3r/Slicing.cpp::SlicingParameters::create_from_config`
- `src/libslic3r/Fill/Fill.cpp::group_fills`
- `src/libslic3r/GCode/ToolOrdering.cpp::LayerTools::extruder`
- `src/libslic3r/Print.cpp::Print::validate`

### Hard blockers

No remaining hard blocker is currently code-proven for the exact narrow v1 wall-plus-sparse-infill backend path.

Rationale:

- role-to-tool resolution is already in place in `src/libslic3r/PrintRegion.cpp`
- the wall/infill geometry leaks previously identified for the narrow path have been corrected in:
  - `src/libslic3r/PrintObject.cpp::PrintObject::detect_overhangs_for_lift`
  - `src/libslic3r/GCode/ToolOrdering.cpp::ToolOrdering::generate_first_layer_tool_order`
  - `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::split_top_surfaces`
  - `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_classic`
  - `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_arachne`
  - `src/libslic3r/Slicing.cpp::SlicingParameters::create_from_config`
- downstream fill grouping already prints `stInternal` using sparse infill role/tool/flow in `src/libslic3r/Fill/Fill.cpp::group_fills`
- layer/tool routing for wall vs sparse infill already exists in `src/libslic3r/GCode/ToolOrdering.cpp::LayerTools::extruder`

### Non-blocking future hardening

- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::generate_lower_polygons_series`
  - still uses wall nozzle diameter
  - currently affects perimeter overhang sampling, not proven sparse-infill correctness for the narrow v1 contract
- broader solid/top-solid boundary behavior in `PerimeterGenerator`
  - still deserves future audit if v1 expands beyond walls plus sparse infill
- support-material paths beyond the gated tree-support case
  - not part of the approved narrow v1 contract
  - not yet hardened as a mixed-nozzle feature surface

These are worth future work, but they are not currently code-proven blockers for the exact scoped backend mode.

### Unsupported-by-design areas already gated out

- mixed-nozzle plus prime tower / wipe tower
  - rejected in `src/libslic3r/Print.cpp::Print::validate`
- mixed-nozzle plus Organic/tree support
  - rejected in `src/libslic3r/Print.cpp::Print::validate`

These remain outside the narrow v1 contract by design.

### Readiness conclusion

The backend now appears ready for controlled validation on the narrow v1 path.

That conclusion is limited to prints that stay inside the approved contract:

- real multi-tool printer profile
- walls on one nozzle/tool
- sparse infill on another nozzle/tool
- no mixed-nozzle wipe tower
- no mixed-nozzle tree support

### Recommended next phase

Start practical validation / slicing tests.

Why this is the best next step:

- there is no remaining code-proven blocker for the exact narrow backend path
- the next highest-value work is to confirm real slicing output and G-code behavior on representative validation cases
- that validation will tell us whether another backend correction is actually needed before any GUI or profile work

## Follow-Up Sites For The Next Milestone

These remain intentionally deferred after Milestone 5:

- `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::generate_lower_polygons_series`
  - deferred future hardening; no direct sparse-infill correctness issue is proven for the current v1 scope
- `src/libslic3r/Support/TreeSupport.cpp::TreeSupport::detect_overhangs`
- `src/libslic3r/Support/TreeSupport.cpp::TreeSupport::draw_circles`

## Current Recommendation

Keep the next milestone focused on correctness of the existing wall and sparse-infill path. Do not widen the feature surface until the perimeter, first-layer ordering, and local nozzle-lookup assumptions are fixed.

## Controlled Validation Plan: Narrow v1 Backend Path

### Scope

This validation pass is for the approved narrow backend contract only:

- real multi-tool printers
- walls on one tool/nozzle
- sparse infill on another tool/nozzle
- backend-only support
- mixed-nozzle prime tower / wipe tower unsupported
- mixed-nozzle Organic/tree support unsupported

No backend code was changed in this checkpoint.

### Validation harness and practical constraints

Evidence:

- `resources/profiles/Custom/machine/MyToolChanger.json` defines a toolchanger-style machine model with mixed nozzle diameters (`0.4;0.2;0.6;0.8`)
- `resources/profiles/Custom/machine/MyToolChanger 0.4 nozzle.json` and `resources/profiles/Custom/machine/MyToolChanger 0.6 nozzle.json` are shipped instantiated machine presets, but they override all nozzle entries to a uniform value
- `resources/profiles/Custom/process/fdm_process_mytoolchanger_common.json` enables `enable_prime_tower = 1` by default, so validation must explicitly turn the prime tower off
- `src/OrcaSlicer.cpp::CLI::print_help` and `src/OrcaSlicer.cpp::CLI::run` confirm a CLI slicing path with `--load_settings`, `--load_filaments`, `outputdir`, and `slice`

Constraint observed in this workspace:

- there is currently no built `orca-slicer` / `OrcaSlicer` executable under `build/`, so this branch is ready for practical validation but the actual slice runs still require a local build first

### Temporary validation preset recipe

Use the existing Custom toolchanger profiles as the base and apply a temporary local override only for validation. Do not commit a new preset in this phase.

Base references:

- machine base: `resources/profiles/Custom/machine/MyToolChanger 0.4 nozzle.json`
- process base: `resources/profiles/Custom/process/0.20mm Standard @MyToolChanger.json`
- common process defaults: `resources/profiles/Custom/process/fdm_process_mytoolchanger_common.json`

Recommended temporary overrides for the main validation cases:

- `nozzle_diameter = 0.4;0.6;0.4;0.4;0.4`
- `wall_filament = 1`
- `sparse_infill_filament = 2`
- `solid_infill_filament = 1`
- `enable_prime_tower = 0`
- `enable_support = 0`
- `layer_height = 0.20`
- `sparse_infill_density = 15%`
- `sparse_infill_pattern = rectilinear`

This keeps the test inside the current backend contract:

- walls use the smaller of the two active nozzles
- sparse infill uses the larger nozzle
- top and solid infill stay on the wall tool
- unsupported mixed-nozzle paths remain disabled

### Minimal validation matrix

| Case | Model / setup | Primary path under test | What to inspect | Pass condition | Fail condition |
|---|---|---|---|---|---|
| Guard A | `tests/data/20mm_cube.obj` with the mixed-nozzle temporary preset, but `enable_prime_tower = 1` | `src/libslic3r/Print.cpp::Print::validate` | Slice should stop before geometry/G-code export | Validation rejects the job and points at `enable_prime_tower` | Slice continues or fails later in an unrelated way |
| Guard B | `tests/data/cube_with_hole.obj` with the mixed-nozzle temporary preset, but Organic/tree support enabled | `src/libslic3r/Print.cpp::Print::validate` | Slice should stop before geometry/G-code export | Validation rejects the job and points at `support_type` | Slice continues or fails later in tree-support generation |
| Positive 1 | `tests/data/20mm_cube.obj` with the main temporary preset | `src/libslic3r/PrintRegion.cpp::PrintRegion::flow`, `src/libslic3r/Fill/Fill.cpp::group_fills`, `src/libslic3r/GCode/ToolOrdering.cpp::LayerTools::extruder`, `src/libslic3r/GCode.cpp::GCode::set_extruder` | Mid layers in preview and emitted G-code | Walls stay on tool 1, sparse infill is on tool 2, and tool changes appear only at wall/infill transitions | Sparse infill stays on tool 1, walls leak to tool 2, or no tool change appears where sparse infill starts |
| Positive 2 | `tests/data/cube_with_hole.obj` with the main temporary preset | `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::split_top_surfaces`, `process_classic` / `process_arachne`, then `src/libslic3r/Fill/Fill.cpp::group_fills` | Hole-adjacent wall/infill boundaries on middle and top-adjacent layers | Sparse infill near the hole is clipped cleanly against perimeters and top-boundary geometry remains coherent | Sparse infill visibly intrudes into walls, leaves an oversized moat, or narrow hole-adjacent sparse strips survive/disappear inconsistently |
| Positive 3 | `tests/data/two_hollow_squares.obj` with the main temporary preset | `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_classic` / `process_arachne` `stInternal` shaping | Thin internal sparse regions in preview and G-code | Narrow internal regions survive or collapse in a way consistent with the sparse infill nozzle, not the wall/solid nozzle | Tiny internal sparse islands appear that are clearly too small for the 0.6 sparse tool, or valid sparse corridors vanish as if still shaped by the smaller nozzle |
| Positive 4 | `tests/data/2x20x10.obj` plus `tests/data/20mm_cube.obj`, with `bottom_shell_layers = 0` so sparse infill appears on layer 0 | `src/libslic3r/GCode/ToolOrdering.cpp::ToolOrdering::generate_first_layer_tool_order` plus normal wall/infill routing | First layer only | Layer 0 contains both wall and sparse-infill tool usage where expected, and the thin wall object still slices cleanly on the first layer | Thin first-layer wall features disappear, or the expected first-layer wall/infill tool usage is missing or obviously misordered |

### What to inspect in each successful slice

For the positive cases, inspect both the sliced preview and the emitted G-code.

Preview checks:

- confirm that wall paths are still assigned to the wall tool and sparse infill paths to the sparse infill tool
- inspect the wall-to-infill boundary on at least one middle layer where sparse infill is present
- inspect one top-adjacent layer on the hole and thin-region cases to make sure the clip boundary does not look oversized or under-trimmed
- on the first-layer stress case, inspect layer 0 specifically

G-code checks:

- confirm that the file contains real tool-change output when sparse infill begins on layers that include sparse infill
- do not assume a literal `T0` / `T1` syntax; `src/libslic3r/GCode.cpp::GCode::set_extruder` routes through the writer/toolchange machinery, so machine flavor may emit a tool command or equivalent toolchange sequence
- confirm that layers with only walls / solid layers do not insert unnecessary sparse-infill tool changes
- confirm that the sparse-infill tool is used only for sparse infill in this narrow contract, with `solid_infill_filament = 1`

### Why these cases are sufficient for the current branch

- `src/libslic3r/PrintRegion.cpp::PrintRegion::extruder` and `src/libslic3r/PrintRegion.cpp::PrintRegion::flow` already define the role-to-tool-to-nozzle path under test
- `src/libslic3r/Fill/Fill.cpp::group_fills` is the downstream point where `stInternal` becomes sparse infill role/tool/flow
- the recently hardened backend sites are exactly the ones stressed by the matrix above:
  - `src/libslic3r/PrintObject.cpp::PrintObject::detect_overhangs_for_lift`
  - `src/libslic3r/GCode/ToolOrdering.cpp::ToolOrdering::generate_first_layer_tool_order`
  - `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::split_top_surfaces`
  - `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_classic`
  - `src/libslic3r/PerimeterGenerator.cpp::PerimeterGenerator::process_arachne`
  - `src/libslic3r/Slicing.cpp::SlicingParameters::create_from_config`

### Evidence that should trigger another backend patch before GUI

Another backend patch is justified before any GUI or preset work if any of the following is observed on the matrix above:

- the validation guards in `src/libslic3r/Print.cpp::Print::validate` fail to reject mixed-nozzle prime tower or mixed-nozzle Organic/tree support
- sparse infill is still emitted with the wall tool on the positive cases
- wall-to-sparse-infill boundaries around holes or thin corridors are visibly clipped using the wrong spacing
- `stInternal` thin regions survive or collapse in a way that matches the solid-infill or wall nozzle instead of the sparse-infill nozzle
- the first-layer stress case loses thin wall islands or fails to produce the expected first-layer wall/infill tool usage
- a compatible `0.4 wall / 0.6 sparse infill / 0.20 layer height` setup fails due to another nozzle-indexing or layer-height validation bug

### Recommended execution order

1. Run the two negative guard cases first.
2. Run `20mm_cube.obj` as the basic positive control.
3. Run `cube_with_hole.obj` and `two_hollow_squares.obj` as the geometry correctness cases.
4. Run the first-layer stress case last with `bottom_shell_layers = 0`.

This order makes it easy to distinguish:

- validation/gating regressions
- role-routing regressions
- perimeter-to-sparse-infill boundary regressions
- first-layer ordering regressions

## Nozzle-Size Semantics In OrcaSlicer

### Where `nozzle_diameter` is defined and validated

Defined:

- `src/libslic3r/PrintConfig.cpp` adds `nozzle_diameter` as `coFloats`

Validated and used in validation helpers:

- `src/libslic3r/PrintConfig.cpp` checks `cfg.nozzle_diameter.values`
- `src/libslic3r/PrintConfig.cpp` uses `nozzle_diameter` as `ratio_over` for multiple width-related settings

Semantics:

- machine-level
- per tool or extruder
- vector-valued
- not stored directly per role

### Where nozzle diameter is copied into local slicing state

Primary local state carrier:

- `src/libslic3r/Flow.hpp` and `src/libslic3r/Flow.cpp`

Important usage sites:

- `src/libslic3r/PrintRegion.cpp::PrintRegion::flow`
- `src/libslic3r/LayerRegion.cpp::LayerRegion::bridging_flow`
- `src/libslic3r/Flow.cpp::Flow::new_from_config_width`
- `src/libslic3r/Flow.cpp::Flow::auto_extrusion_width`

Code behavior:

- role resolves to tool
- tool resolves to nozzle diameter
- `Flow` stores width, height, spacing, nozzle diameter, and bridge state

### What nozzle diameter influences

Confirmed influences:

- default line width derivation through `Flow::auto_extrusion_width`
- percent-based line width resolution through `Flow::new_from_config_width`
- extrusion spacing through `Flow`
- bridge flow construction through `LayerRegion::bridging_flow`
- support flow construction in `src/libslic3r/Flow.cpp`

### Is `nozzle_diameter` global, per tool, per process, or per role?

Confirmed answer:

- global to the machine config as a vector
- per tool or extruder semantically
- consumed per role only indirectly through role-to-tool selection

## Existing Multi-Tool / Tool-Change / Nozzle-Change Support

### Existing role-to-tool control plane

Config definitions:

- `src/libslic3r/PrintConfig.cpp` defines `sparse_infill_filament`
- `src/libslic3r/PrintConfig.cpp` defines `wall_filament`
- `src/libslic3r/PrintConfig.cpp` defines `solid_infill_filament`
- `src/libslic3r/PrintConfig.cpp` defines `single_extruder_multi_material`

UI exposure:

- `src/slic3r/GUI/ConfigManipulation.cpp` toggles `wall_filament`
- `src/slic3r/GUI/ConfigManipulation.cpp` toggles `sparse_infill_filament`
- `src/slic3r/GUI/ConfigManipulation.cpp` toggles `solid_infill_filament`
- those fields are hidden or constrained in SEMM-related paths

### Existing multi-tool execution support

Evidence:

- `src/libslic3r/GCode/ToolOrdering.cpp::LayerTools::wall_filament`
- `src/libslic3r/GCode/ToolOrdering.cpp::LayerTools::sparse_infill_filament`
- `src/libslic3r/GCode/ToolOrdering.cpp::LayerTools::solid_infill_filament`
- `src/libslic3r/GCode.cpp::GCode::set_extruder`

What this means:

- Orca already knows how to assign different path families to different real tools
- Orca already knows how to emit tool changes accordingly

### Existing nozzle-change support

Evidence:

- `src/libslic3r/GCode.cpp::WipeTowerIntegration::append_tcr`
- `src/libslic3r/GCode/WipeTower.cpp::WipeTower::tool_change`
- `src/libslic3r/GCode/WipeTower.cpp::WipeTower::nozzle_change`

What this means:

- Orca already distinguishes normal tool changes from a nozzle-change-related path in wipe tower integration
- the closest existing abstraction for "different physical deposition capability" is still the multi-tool and wipe/nozzle-change machinery, not a dedicated deposition-profile abstraction

### Existing machine profiles that show multi-nozzle or toolchanger intent

- `resources/profiles/Custom/machine/MyToolChanger.json`
- `resources/profiles/Custom/machine/fdm_toolchanger_common.json`
- `resources/profiles/BBL/machine/Bambu Lab H2D.json`

## H2C / H2D Audit

### Search result summary

Confirmed during source search:

- no `H2C` slicing-core symbols were found in `src/libslic3r`
- no `H2C` execution model was found in wall, infill, flow, or G-code planning code
- `H2D` appears in preset and profile plumbing rather than slicing-core logic

Relevant references:

- `src/libslic3r/PresetBundle.cpp`
- `resources/profiles/BBL/machine/Bambu Lab H2D.json`
- `resources/hms/hms_en_239.json`
- `localization/i18n/ru/OrcaSlicer_ru.po`

What the code and resources are actually doing:

- `PresetBundle.cpp` contains preset-name conversion logic for H2D-specific preset naming
- `Bambu Lab H2D.json` defines a machine profile with multiple nozzle diameters
- HMS and localization files mention H2D and "Toolhead Enhanced Cooling Fan" in hardware messaging

Conclusion:

H2C is not relevant to the slicing-core execution model for this feature. The reusable backend model for v1 is the existing role-to-tool and tool-change path, not an H2C-specific abstraction.

Confidence:

- High

## Role-Based Slicing Path Analysis

### Role taxonomy

Role definitions live in:

- `src/libslic3r/ExtrusionEntity.hpp`

Important role families:

- perimeter roles
- external perimeter roles
- internal infill
- solid infill
- top solid infill
- support and interface roles
- bridge and mixed roles

### Perimeters

Evidence:

- `src/libslic3r/PrintObject.cpp::PrintObject::make_perimeters`
- `src/libslic3r/Layer.cpp::Layer::make_perimeters`
- `src/libslic3r/LayerRegion.cpp::LayerRegion::make_perimeters`
- `src/libslic3r/PrintRegion.cpp::PrintRegion::flow`

Call chain:

`Print::process -> PrintObject::make_perimeters -> Layer::make_perimeters -> LayerRegion::make_perimeters -> PrintRegion::flow`

Assignments:

- tool: `wall_filament`
- width: `outer_wall_line_width` or `inner_wall_line_width`
- spacing: derived by `Flow`
- flow: built from role-selected nozzle diameter
- speed: applied later in G-code generation

Earliest clean intervention point:

- `src/libslic3r/PrintRegion.cpp::PrintRegion::extruder`
- `src/libslic3r/PrintRegion.cpp::PrintRegion::flow`

### Sparse infill

Evidence:

- `src/libslic3r/PrintObject.cpp::PrintObject::prepare_infill`
- `src/libslic3r/PrintObject.cpp::PrintObject::infill`
- `src/libslic3r/Layer.cpp::Layer::make_fills`
- `src/libslic3r/Fill/Fill.cpp::group_fills`

Assignments:

- tool: `sparse_infill_filament`
- width: `sparse_infill_line_width`
- spacing: derived from `params.flow.spacing()`
- flow: `layerm.flow(frInfill, ...)`
- speed: `sparse_infill_speed`

Earliest clean intervention point:

- `src/libslic3r/PrintRegion.cpp::PrintRegion::extruder`
- `src/libslic3r/PrintRegion.cpp::PrintRegion::flow`

### Solid and top solid infill

Evidence:

- `src/libslic3r/Fill/Fill.cpp::group_fills`

Assignments:

- tool: `solid_infill_filament`
- width: `internal_solid_infill_line_width` and `top_surface_line_width`
- spacing: `params.flow.spacing()`
- flow: `layerm.flow(frSolidInfill)` or role-specific variants
- speed: `internal_solid_infill_speed` and `top_surface_speed`

Risk:

- top and solid infill share some boundary logic with perimeter overlap code in `PerimeterGenerator.cpp`, so these roles need slightly more auditing than sparse infill

### Supports

Evidence:

- `src/libslic3r/Flow.cpp`
- `src/libslic3r/PrintObject.cpp::PrintObject::generate_support_material`
- `src/libslic3r/Support/TreeSupport.cpp`

Assignments:

- tool: `support_filament` and `support_interface_filament`
- support flow is role aware in `Flow.cpp`
- tree support still uses first-nozzle shortcuts in important geometry calculations

Conclusion:

Support is not a good first target for v1 mixed-nozzle-by-role.

### Claim 2: Role-based tool selection already drives flow construction for sparse and solid infill

Evidence:

- `src/libslic3r/PrintRegion.cpp::PrintRegion::extruder`
- `src/libslic3r/Fill/Fill.cpp::group_fills`
- `src/libslic3r/Layer.cpp::Layer::make_fills`

Call chain:

`Print::process -> PrintObject::infill -> Layer::make_fills -> Fill::group_fills -> layerm.region().extruder(role) / layerm.flow(role)`

What the code is doing:

- `PrintRegion::extruder` maps `frInfill` to `sparse_infill_filament`
- `PrintRegion::extruder` maps `frSolidInfill` and `frTopSolidInfill` to `solid_infill_filament`
- `Fill::group_fills` stores both `params.extruder` and `params.flow` from the selected role
- lock/skin flow in `Fill::group_fills` also explicitly re-reads `nozzle_diameter` from `layerm.region().extruder(extrusion_role) - 1`

Confidence:

- High

### Claim 3: Nozzle diameter is read from the selected tool, not assumed globally, in the main wall/infill flow path

Evidence:

- `src/libslic3r/PrintRegion.cpp::PrintRegion::flow`
- `src/libslic3r/LayerRegion.cpp::LayerRegion::bridging_flow`
- `src/libslic3r/Flow.cpp::Flow::new_from_config_width`

Call chain:

`PrintRegion::extruder -> PrintRegion::flow -> Flow::new_from_config_width`

What the code is doing:

- `PrintRegion::flow` chooses the tool for the current role
- it then indexes `print_config.nozzle_diameter` with that tool
- `Flow::new_from_config_width` uses that nozzle diameter to derive width and spacing, including auto width resolution and percent-based width resolution

Confidence:

- High

### Claim 4: Existing tool ordering and G-code routing already reuse the same role-to-tool model

Evidence:

- `src/libslic3r/GCode/ToolOrdering.cpp::LayerTools::extruder`
- `src/libslic3r/GCode/ToolOrdering.cpp::ToolOrdering::collect_extruders`
- `src/libslic3r/GCode.cpp::GCode::set_extruder`

Call chain:

`ToolOrdering::collect_extruders -> LayerTools::extruder -> GCode::set_extruder`

What the code is doing:

- `LayerTools::extruder` returns wall, sparse infill, or solid infill filament depending on the extrusion collection contents
- `ToolOrdering::collect_extruders` adds wall and infill extruders to per-layer tool sets
- `GCode::set_extruder` emits real tool changes during G-code generation when the tool changes

Confidence:

- High

### Claim 5: The mixed-nozzle / experimental warning path in `Print.cpp` is real and currently tied to prime tower

Evidence:

- `src/libslic3r/Print.cpp::Print::validate`
- `src/libslic3r/Print.cpp::Print::has_wipe_tower`

Call chain:

`Print::process setup -> Print::validate -> has_wipe_tower check -> compare used extruders' nozzle and filament diameters`

What the code is doing:

- `Print::validate` checks `this->has_wipe_tower()`
- it takes the first used extruder as the comparison baseline
- it compares nozzle and filament diameters across all used extruders
- if they differ, it sets a warning: mixed nozzle and filament diameters with prime tower are "very experimental"

Confidence:

- High
