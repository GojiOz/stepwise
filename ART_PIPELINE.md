# Stepwise: perspective art and capture pipeline

Status: living design, 2026-12-11. Not an implementation commission.

## Agreed direction

- Pure 2D runtime composition at native 480x270 presentation. The reference first-person viewport and Unity capture target are 320x200 pixels (8:5). See UI_DESIGN.md. Nearest-neighbour scaling to the display.
- Consistent perspective geometry so different environment sets can share the same asset slots, renderer and spatial rules.
- Mix environment sets in a single map: e.g. stone, cave, machinery, urban streets, exterior scenery. Do not bind the entire map to one art set.
- Base surfaces with compositable decorations and fixtures rather than requiring every decoration to be baked into a different full wall. Doors, pipes, windows, switches, grime, banners, cracks and vegetation are examples; interaction state comes from simulation data, not image filenames.
- Owner's initial production approach: use a Unity scene with a game camera capturing at the final viewport dimensions, no antialiasing, suitable lighting and existing art resources. This is an offline asset creation workflow; Stepwise remains pure 2D at runtime. The exact capture rig and workflow are not yet established.

## Proposed shared geometry contract

Use the agreed 320x200 capture dimensions and establish a canonical reference grid before producing final assets. Record a versioned, engine-readable perspective specification shared by the compositor, reference templates and capture tools. Define camera position within a cell, eye height relative to cell size, aspect ratio, projection/FOV convention, horizon, near/far coverage, horizontal cell offsets, wall height, edge planes, canonical floor and ceiling planes, and placement/depth anchors for objects and actors. No values fixed yet. Grid world scale can differ by game (humans versus giant robots) while preserving normalized projection geometry.

Make the initial reference rig a straight corridor, side openings, corner, T-junction, room, end wall and exterior example. Capture reference full views to compare against actual layer composites. Test left/right and all four cardinal facings, nearby and far occlusion, and seams at mixed surfaces. Do not change projection independently between art sets.

## Proposed Unity capture workflow

A reusable Unity scene with grid-snapped test geometry, consistent camera and lighting, and a target texture at the exact native viewport size. Use a perspective camera and no antialiasing, temporal jitter or automatic resolution changes. Consider disabling post effects that soften pixels or make isolated renders inconsistent (motion blur, depth of field, screen-space AO, automatic exposure); lighting and materials remain artistic choices. Preserve a consistent color pipeline and alpha handling. Prefer fixed exposure and lighting direction; avoid baking shadows across independently replaceable pieces unless deliberately supported.

Capture individual slot surfaces/fixtures against transparent backgrounds where feasible. Optionally use full-viewport transparent PNG layers initially: each layer is already registered to the camera, so runtime assembly is pixel-aligned with no manual per-piece offsets. Transparent pixels must not cover other pieces. Test proper alpha with the selected Unity pipeline; if direct transparent capture is not reliable, use an explicit mask or separate color/coverage pass. This is a proposed workflow, not a verified Unity configuration. Later trim transparent borders with generated offset metadata if useful. Export lossless PNG, no runtime perspective warping required for environment pieces. Full views are visual reference images rather than gameplay art for every possible map configuration.

A small capture automation tool could place selected geometry in each required slot, render, name, export and preview the result; initially manual captures and a reference template are sufficient. Prefer an optional Unity-side helper or documented scene recipe rather than requiring Unity for engine builds. Art resources remain replaceable and owner-supplied when desired; Codex should provide initial original placeholders and not depend on owner's asset library.

## Proposed runtime art representation

- Define art by surface/material style plus perspective slot and layer role. Keep art IDs distinct from collision, sight and interaction semantics. Resolve local floor, wall, ceiling, edge/door and fixture styles independently; allow different sides of an edge to display different styles if needed.
- Compositable fixture layers use the same projection and per-slot anchors as their parent surfaces. Overlay occlusion must match the underlying map geometry. Define transparent holes/open doors, opaque blockers and draw order explicitly. Full viewport layers are easy to author but can be trimmed or packed later; no asset optimization requirement yet.
- Separate character/creature images from environment surface pieces. Decide sprite anchor, size categories, per-distance variants vs nearest-neighbour scaling, formation member subpositions, facing and animation frames. Different game scales may use the same projection with different apparent actor sizes.
- Outdoor environments may use sky/backdrop, ground surface, building faces and scenery instead of obligatory ceilings. Optional ambient tint/distance darkness and lighting overlays should not require every art asset to be rendered again, but exact lighting model is open.
- A perspective compositor/debug workbench should preview any selected art set and mixed set combinations, label slots, check missing layers/alpha/size mismatches, and navigate a reference map. Provide an art reference document with exact geometry, filenames/schema, export settings and sample assets once the contract is finalized.

## Open decisions

- Exact internal UI styling and interactions (see UI_DESIGN.md); the reference viewport dimensions are settled.
- Canonical camera projection/FOV, cell/wall/eye-height proportions, visible depth and lateral slots, and occlusion at open rooms and corners.
- Full viewport transparent layers versus cropped assets and metadata, required slot inventory, door animation representation and optional sprite scaling.
- Lighting style, transparency capture method, automated export and workbench scope. Owner's Unity rig is an intended experiment, not something already built or tested.
