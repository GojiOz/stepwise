# Stepwise: living design brief

Status: design exploration, 2026-12-11. This file records discussion, not a Codex commission.

## Confirmed direction

- Working title and repository: Stepwise.
- Grid-based, first-person RPG with discrete movement and true turn-based simulation. The player can think indefinitely without in-game time passing.
- Pure 2D perspective graphics, not a 3D world with a pixel filter. Classic Eye of the Beholder-style low-resolution, chunky pixel art; assembling the viewport should be engine work, not manual compositing for each map location.
- Native presentation is 480x270 pixels (16:9), with exact 4x scaling to 1920x1080 and nearest-neighbour rendering. Reference layout: 320x200 perspective viewport upper left; 320x70 message/combat log below; 160x180 party region upper right (six 80x60 panels in 2x3 reference arrangement); 160x90 tactical region below, tentatively split into two 160x45 panels for navigation/system and contextual information. Dimensions are nominal allocations before internal borders/padding; six slots are a layout example, not a party-size limit. See UI_DESIGN.md.
- Environmental art uses a consistent perspective geometry across games, with mixed environment sets and separately compositable decorations. The owner's initial art-production approach is a Unity capture scene with a camera at the final viewport resolution, antialiasing disabled and suitable lighting. Unity is an offline art tool, not a runtime dependency. See ART_PIPELINE.md.
- Party-based play is essential. Characters have meaningful independent actions and timing. Both the player party and enemy groups can use formations, with multiple enemies sharing one grid cell and threats approaching from different directions. Formation-based protection, positional bonuses and adjacency-based abilities should be supported as optional game mechanics, not mandatory restrictions. Exact party sizes, formation slots and targeting rules remain open.
- Moving one grid step or turning costs 10 TU. In non-combat the party advances directly without individual actor passes; elapsed simulation time still affects poison, torch consumption and other time-based systems. In combat movement/turning delays every party member equally. New combat from non-combat calculates opening initiative; additional threats in an ongoing combat do not reset the schedule. See TIMING_DESIGN.md for confirmed behavior and remaining edge cases.
- Initial initiative considers factors such as surprise and character speed. The chosen action determines how soon that entity can act again. Quick actions can occur more often than slow actions. See TIMING_DESIGN.md.
- Use the existing CC0 Cities Without Number SRD as a mechanical foundation, adapted for the genre. Exact rules, data mappings and balance remain to be designed.
- A purely procedural roguelike in this presentation is a particularly desirable game type, not just a decorative generator demo.
- Handcrafted maps are also of interest. Tiled has not been selected as the editor; discuss the map representation and workflow before committing.
- Aim for enough flexibility to explore unconventional games, not just fantasy dungeons.

## Motivating game examples (not separate commissions)

1. Traditional party-based fantasy dungeon exploration.
2. A pure procedural first-person roguelike, possibly with a solo character option in addition to parties.
3. A Super Sentai-inspired adventure: civilian face portraits in town, helmeted portraits when transformed for combat, then suspend the normal party's direct actions for a giant robot vs dai-kaiju encounter in a grid-based pixel-art city. Return to the original characters afterwards. This is an illustrative desired capability, not an obligation to implement a complete themed game first.

## Candidate technical direction (proposed, not yet ratified for this repository)

Carry over the successful workflow from earlier prototypes: native C# / raylib-cs, Windows-first, .NET 10, headless simulation with deterministic tests, data-driven game content separated from engine code, replaceable original placeholder assets. Support independent game manifests, configurable rules and a reusable core instead of per-game hardcoding. Consider Linux builds; no web or mobile target commitment yet.

Previous C# conventions to retain if confirmed: one class per file by default, folders by responsibility, same-line opening braces, two-space indentation without tabs, fields/properties/constructors above methods, methods alphabetical with overloads grouped. Eventually write AGENTS.md for the actual implementation. No code, dependency versions or milestone scope finalized here.

## 2D perspective rendering (proposed)

- Confirmed native render target: 480x270, 4x at 1920x1080, nearest-neighbour presentation. Integer scaling and aspect-ratio-preserving letterboxing on other displays are proposed. Reference viewport is 320x200 (8:5); see UI_DESIGN.md for surrounding UI.
- A deterministic compositor selects authored perspective slots from grid coordinates relative to the camera/party and facing. Supports near/far and left/center/right visible surfaces, openings, occlusion and back-to-front draw ordering. No 3D meshes, perspective projection or runtime 3D camera required.
- Authored 2D layers for floor, ceiling/sky, front/side walls, doors/openings, edge fixtures, scenery, ground items, entities and effects. Support transparency and optional authored distance variants to preserve pixel art; scaling fallback and palette/light treatment to be decided.
- Keep map geometry, visibility, collision and simulation separate from art asset IDs. Renderer should show the same authoritative map state that movement, LOS and interaction use.
- A perspective asset contract and a viewport workbench are attractive future tools: slot templates, asset preview, missing-piece checks, walk/turn through representative layouts. Decide the geometry and art specs before asking the owner to produce assets. Initial prototypes should provide their own replaceable placeholders.

See [ART_PIPELINE.md](ART_PIPELINE.md) for the approved art direction and proposed capture/asset contract. The renderer and art rig should share a single perspective specification.

## Grid/world model (proposed)

Use a source-neutral map model that can represent both solid cells and shared edges between adjacent cells. A cell may carry terrain, floor/ceiling or sky, entity placements and traversal properties; an edge may carry a wall, doorway, door, window, fence or other boundary. Each shared edge has one authoritative identity/state rather than two conflicting copies. Movement, sight, targeting, rendering and interaction may have distinct permissions, but use the same geometry. Cardinal facing and orthogonal grid proposed as baseline; vertical map travel and stairs/pits/teleports desirable later.

Authored maps and generated maps should resolve into the same representation. Tiled layers/objects could import this model, but a dedicated top-down editor with a live first-person preview may fit it better. Native format, editor and importer not yet chosen. Outdoor and city maps should be possible, including open sky and buildings, without assuming all maps are enclosed stone corridors.

## Party and characters (proposed)

Separate stable character identity and persistent progression from party grid position/facing, formation slot, currently active form, portraits and controlled combat entity. Support independent stats, skills, feats, health, resources, equipment, damage types, resistances, effects and action readiness. Consider configurable front/rear ranks, reach and targeting, party size (including optional solo), formation changes, species, authored archetypes/classes and classless advancement. No hardcoded four-person party.

Forms can have differing visuals and capabilities without replacing persistent character identity. A combined vehicle/robot can be a separate controlled entity at an alternate map scale, with the original party retained/suspended and possible crew contributions. Define transition, clock and resource semantics later; do not duplicate party actions or invent a separate combat engine unnecessarily.

For enemy grouping and directional combat, see [SPATIAL_COMBAT.md](SPATIAL_COMBAT.md).

## Procedural game direction (proposed)

Seeded dungeon generation, potentially multi-level; rooms/templates/corridors, encounters, loot, traps, secret rooms and reachable key/lock placement. Same gameplay and renderer for handcrafted and generated maps. Consider full disposable roguelike runs, optional permanent death, or persistent party expeditions from authored hubs; configurable survival pressures (food/light/ammunition), recruitable characters, progression and deterministic seeds. No commitment yet to specific generator algorithms, persistence policies or scope.

## Open decisions before first commission

- Remaining timing edge cases: movement command eligibility, encounter detection/disengagement, surprise calculation, idle actors, action preparation/recovery and pending timed actions at mode transitions (TIMING_DESIGN.md).
- Perspective camera and art slot geometry, visible depth/width, composition/occlusion, sprites and environmental lighting; detailed UI controls and panel contents.
- Grid cell/edge representation, map authoring workflow, automap and visibility, authored vs generated world layout.
- Exact formation layouts, group capacity, target selection, engagement distances, shared vs personal inventory/resources, recruitment and character creation. See SPATIAL_COMBAT.md.
- Exact CC0 SRD adaptation, stat/skill/feat definitions, combat rolls, time-unit costs, gear, magic/technology, advancement and optional rules.
- Campaign/expedition structure, death, save/load, procedural generation priorities, game discovery, UI and tooling.
- Technology/toolchain confirmation, first vertical slice and milestones. Keep the first commission narrow and playable; no milestone specifications yet.

Update confirmed decisions here as discussion proceeds; keep rejected/superseded alternatives labelled rather than silently treating suggestions as requirements.
