# Stepwise: spatial combat

Status: design exploration, 2026-12-11. Not a Codex commission.

## Confirmed direction

- Party and enemy formations are supported.
- Multiple enemies may occupy one grid square as an enemy group; a group may contain a single large creature instead.
- Enemies may approach from multiple directions. Facing and positioning matter.
- Individual actors continue to use their independent initiative and action-cost schedules; sharing a cell does not imply sharing a turn.

The user's classic dungeon-crawler screenshot is a useful visual reference: multiple visible enemies are arranged at different lateral positions and apparent depths; six party panels occupy the right side. The screenshot illustrates desired presentation, not proof of exact underlying cell occupancy or a commitment to six characters.

## Proposed model

Separate map position/facing of a group from member identity, formation slot and individual readiness. Data-defined group capacity and formation layout; avoid hardcoding a four- or six-character grid. A single large enemy can occupy the same group capacity as several smaller enemies if appropriate, without requiring actual multi-cell footprints in the initial implementation.

Consider front/rear and left/right slots; slot assignment affects reach, protection and target eligibility where enabled. Ranged attacks, reach weapons and spells may bypass ordinary melee restrictions according to authored rules. Relative attack direction may change which members are exposed; rear or flank attacks should be distinguishable from attacks from the front. Define how party facing changes interact with formation. Formation change cost is open.

Enemy groups move as spatial units but members act individually. How group locomotion interacts with individual schedules, how groups form/split, and whether enemies use the same collective movement delay as the player are open. Avoid free movement from each independent enemy member and duplicate occupancy.

## Proposed visual and interaction model

Render individual enemy sprites at authored subpositions within visible perspective cell slots, with deterministic depth/order and sensible scaling or authored distance variants. Allow single large sprites in place of a cluster. Targeting should resolve stable member IDs, not just the cell or draw index. Consider click-to-target visible sprites and keyboard/controller cycling with a clear target highlight and party member action readiness. Offscreen threats may be represented by directional UI indicators if desired; no omniscient reveal of unknown enemies. Exact hit regions, overlap handling, slot offsets, target selection, LOS, attack arcs and visibility are open.

## Next decisions

- Formation capacity and layout; whether six members is a default or a game-specific configuration.
- Melee/ranged reach, front/rear targeting, flank/rear exposure, same-cell party/enemy occupancy and large creature footprint.
- Enemy group movement and initiative, splitting/merging, surrender/retreat, blocked movement and crowding.
- Viewport/UI layout and perspective asset contract; how to fit party portraits, action readiness, target information, movement and combat log on 480x270.
