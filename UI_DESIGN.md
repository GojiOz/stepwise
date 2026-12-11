# Stepwise: interface design

Status: living design, 2026-12-11. Not an implementation commission.

## Reference layout

The owner's revised mockup gives the log more height (and less width than the previous full-width log) and keeps the right column dedicated to party and tactical UI. Native canvas 480x270; scale exactly 4x to 1920x1080 with nearest-neighbour filtering. The following is the nominal pixel budget, derived from the stated dimensions rather than measuring the mockup's borders.

| Region | X | Y | Width | Height |
|---|---:|---:|---:|---:|
| Perspective viewport | 0 | 0 | 320 | 200 |
| Message/combat log | 0 | 200 | 320 | 70 |
| Party region | 320 | 0 | 160 | 180 |
| Navigation/system (tentative) | 320 | 180 | 160 | 45 |
| Contextual information (tentative) | 320 | 225 | 160 | 45 |

Coordinates are top-left, rectangles nonoverlapping, borders/padding included within UI allocations. The viewport remains a full unframed 320x200 content area, a window into the world. Bevels/borders belong to surrounding UI panels and fit inside their allocations. Thickness and skin remain flexible; the rough mockup does not fix them. Do not encroach on the viewport. The right tactical region totals 160x90. Its equal split is the owner's suggested starting point, not a mandatory allocation for every game.

The party reference arrangement is 2 columns by 3 rows, each panel 80x60 native pixels (320x240 at presentation resolution). The owner tested visual fit by adapting the classic Eye of the Beholder character panels in a discussion mockup. Do not import reference-game artwork into the engine. Six panels are a reference arrangement, not a hardcoded maximum party size or a required starting roster.

## Agreed character panel structure

Each 80x60 reference panel has a name strip at top, portrait at middle left, two vertically arranged action buttons at middle right, and HP at bottom. Exact subrectangle dimensions and bevel thickness remain open.

The two action buttons are player-customizable shortcuts to available character actions, not fixed hand/equipment slots. Sensible equipment-derived defaults are a proposed convenience, not a restriction on player choice. Use the same scheduler, costs, targeting and eligibility as all other actions. Assigning or inspecting shortcuts does not advance TU; committing an action uses its normal rules. Preserve shortcut assignment as character-specific state when persistence is implemented (proposed). If a bound action becomes unavailable, show it as unavailable rather than silently substituting a different action (proposed). Detailed assignment UX and form-specific binding behavior remain open.

## Proposed panel contents and interaction

Optional presentation details for party panels: short name, portrait (can vary by form), health, important secondary resource or status, current weapon/action shortcut if space permits, readiness/active highlight and compact damage/healing feedback. Exact priorities and internal layout remain open. Keep font and icons crisp and readable at native size, use original replaceable assets. Portrait selection may lead to a dedicated character sheet or inventory; exact mouse/keyboard/controller workflow undecided. Do not require all optional rules to be visible in every game.

Readiness can be shown through highlights and disabled states without adding another permanent row; detailed TU can appear in contextual information. Portrait selection and detailed character menus remain proposals.

Navigation/system panel: movement and turning controls plus system shortcuts (e.g. inventory, map, camp, options). Context panel: initiative preview, selected target/action information or contextual commands as needed; consider compact queue with overflow rather than shrinking text or implying the entire queue fits. Persistent action readiness should remain discoverable even when context changes. Message/combat log: chronological feedback, scrolling/history and readable wrapped lines; no need to fit the entire history in the region. UI actions that merely inspect information do not advance TU.

The precise button set, portrait content, menu layouts, variable party-size presentation, accessibility and game-specific layouts remain open. Keep the 320x200 perspective geometry stable across layouts that use the same art set. No executable UI or assets created yet.
