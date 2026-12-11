# Stepwise

A reusable, data-driven engine for classic grid-based, first-person, turn-based RPGs, with a pure 2D chunky pixel-art presentation.

**Status: design exploration.** No executable prototype or implementation commission yet.

## Design notebook

- [DESIGN.md](DESIGN.md): agreed direction, candidate architecture, and open decisions.
- [TIMING_DESIGN.md](TIMING_DESIGN.md): continuous initiative and variable action-time scheduling, including the agreed collective movement cost and exploration/combat transition.

- [SPATIAL_COMBAT.md](SPATIAL_COMBAT.md): party and enemy formations, spatial targeting and grouped sprite presentation.

- [ART_PIPELINE.md](ART_PIPELINE.md): interchangeable 2D perspective assets, mixed environments, overlays and proposed Unity capture workflow.

- [UI_DESIGN.md](UI_DESIGN.md): native layout, party panel dimensions, log and tactical regions.

The notebook distinguishes user-confirmed decisions from proposals. Examples are illustrative, not content requirements or final balance values. Update the relevant design document as decisions are made; do not treat an open proposal as an implementation instruction.

## Reference points

Eye of the Beholder for classic 2D first-person presentation; Dungeon Hack for procedural expeditions; Super Sentai as an example of the desired flexibility of party identities, transformations and scale changes. The action scheduler is deliberately turn-based rather than a recreation of those classic games' real-time combat.

The intended mechanical starting point is the CC0 Cities Without Number SRD used in the earlier space-roguelike project, adapted for Stepwise. Exact source/version and adaptation details will be recorded before implementation.

No third-party game artwork or copyrighted setting content is required.
