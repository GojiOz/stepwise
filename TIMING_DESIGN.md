# Stepwise: timing design

Status: living design, 2026-12-11. Not an implementation specification.

## Confirmed behavior

True turn-based play; elapsed real-world time spent deciding does not advance simulation. Initial action order is influenced by surprise, character speed and similar initiative factors. Each entity then acts when ready. Different actions impose different delays until that entity can act again, e.g. a quick dagger stab might cost 2 time units (TU) while a complex spell might cost 10 TU. Players and enemies share this model. Values are examples, not balanced defaults. No fixed combat rounds required.

The party uses shared grid movement. A step or turn costs 10 TU. In non-combat no individual party turn management is needed; elapsed time still advances effects such as poison and torch consumption. In combat movement/turning delays every party member equally by that cost. When no active threats remain, non-combat applies. A new encounter from non-combat recalculates initial initiative; multiple foes or reinforcements in an ongoing combat share the existing encounter schedule until threats are resolved. Details of threat detection, retreat, and pending actions remain open.

## Proposed scheduler

Use integer simulation time and an ordered queue of actor-ready events (and potentially other scheduled events). Advance to the next due event, resolve AI or wait indefinitely for a valid player command, resolve the action, and schedule readiness at current time + effective positive action cost. A deterministic tie-break policy is needed. No wall-clock timers in simulation. Animation can present resolved steps independently of simulation time. Invalid commands, previews and inspections should not consume time; whether a deliberately attempted but failed action costs time depends on authored rules.

Separate initial initiative (when first ready), base action duration and effective action speed modifiers. Consider skill, equipment, attributes, injuries and effects. Establish rounding, minimum positive cost, bounded values, stable event identity, removal/cancellation rules, and deterministic random streams before implementation. No free infinite actions or duplicate ready events.

Illustrative timeline (repeated immediate-resolution actions):

| Entity | First ready | Action cost | Ready times |
|---|---:|---:|---|
| Rogue | 0 | 2 | 0, 2, 4, 6, 8, 10, 12 |
| Mage | 1 | 10 | 1, 11 |
| Knight | 2 | 5 | 2, 7, 12 |
| Monster | 3 | 4 | 3, 7, 11 |

## Optional preparation and recovery (proposal)

An immediate action resolves at command time and consumes recovery TU. A prepared action can schedule resolution after a wind-up, then recovery. For example, a spell might take 6 TU to prepare and 4 TU recovery, total 10 TU. Other actors may act before resolution. Potential applications: interruptible casting, telegraphed attacks, charges and delayed effects. Need explicit interrupt/cancel, targeting at resolution, resource debit/refund and movement policies. Default preparation zero if adopted. User has not yet committed to this extension.

## Shared party movement (confirmed direction, proposed implementation details)

The collective movement-delay approach supersedes the earlier alternatives of charging only the acting member or maintaining an independent locomotion readiness schedule. The agreed baseline is 10 TU per step or turn. Whether games may configure alternate costs is a proposal, not yet confirmed.

Proposed exact combat interpretation: at a player decision boundary, commit a valid party move/turn and add 10 to every participating party member's existing next-ready timestamp (including the acting member). Keep each member's remaining recovery and relative readiness order; do not replace all readiness times with now + 10, which would erase long recovery. Enemy schedules are unchanged. Resume event processing from the current world time, advancing only to the next due event. Do not additionally advance the clock by 10 or double-charge the initiating character. A successful move is proposed to change the position/facing immediately, so enemies subsequently act against the new position. Delayed movement resolution is not yet selected.

Illustrative example at world time 20 TU:

| Actor | Next ready before move | Next ready after move |
|---|---:|---:|
| Rogue (currently ready) | 20 | 30 |
| Knight | 23 | 33 |
| Mage | 28 | 38 |
| Enemy A | 22 | 22 |
| Enemy B | 26 | 26 |

The next event is Enemy A at 22, not a jump to 30. Fast enemies could act multiple times before the party can act again. The mage keeps the remaining 8 TU of recovery plus the 10 TU movement delay. In non-combat a successful step or turn instead advances simulation through a 10 TU interval, processing due environmental events chronologically. No need to pass each member's turn.

Open implementation decisions:
- Propose allowing a collective move/turn when any eligible player character is ready; no need to wait for every member. Clarify restrictions for paralysis, formation constraints, prepared actions and immobilization.
- What blocked movement, door interaction, stairs and formation changes cost; whether an explicit wait action is available and how long it costs.
- If preparation/recovery split is adopted, decide whether moving interrupts, delays or allows prepared resolutions; never create duplicate events or erase existing action costs.

## Encounter lifecycle and environmental timing

Confirmed: non-combat applies when no active threats remain; opening initiative is recalculated only for a new combat from non-combat. Defeating one of multiple foes or encountering a reinforcement does not reset an ongoing fight.

Proposed:
- Maintain a single monotonic world clock across exploration and combat. Initiative resets only actor readiness for a new encounter, not absolute time, torch fuel, poison, status duration or other persistent timed effects.
- Determine active threats from actual engagement/awareness rather than requiring every monster in the dungeon to be dead. An enemy behind a corner can remain engaged; briefly breaking line of sight must not automatically reset initiative. Define pursuit, surrender, escape and combat-end conditions separately. Defeating all engaged foes is the confirmed ordinary end case.
- Add a newly engaged foe to the existing queue using an appropriate initial delay relative to current time; do not reroll existing combatants. Initiative and surprise calculations remain open.
- When a threat is detected during a non-combat move interval, resolve the transition at a defined simulation boundary, without skipping due events or charging the same movement twice. Decide how any outstanding combat recovery, prepared actions, cooldowns and durable effects behave when combat ends or rapidly restarts. Prevent exploitative encounter resets.
- Environmental events (poison, torches, traps, patrols) advance according to elapsed TU in both modes, not number of individual actor actions. Process due events in chronological order. Inspection/planning are free; inactive scene timing, exploration actions besides movement and actor scheduling outside combat remain to be specified.

## Interface and tests (proposed)

Optional upcoming-ready queue with visible actor identity, current time and relative TU until readiness. Show actual known upcoming events, not speculative enemy action choices; optional preview of a selected action's effective cost/next readiness. Make expensive attacks vs quick attacks intuitive without mental arithmetic. Input and visual transitions must never advance time by themselves.

Future tests: unequal action costs, initial initiative/surprise, deterministic ties, AI vs human ordering, no elapsed real-time advancement, invalid/free inspection actions, positive costs, death/removal and scheduled-effect cancellation, collective 10 TU movement delay retaining relative readiness, enemies acting during the delay, no double advancement, 10 TU exploration steps with environmental ticks, new encounter initiative vs reinforcement continuity, transition between exploration/combat, and save/restore of exact queue/time once persistence exists.

## Next discussion

Resolve the remaining encounter/movement edge cases and the optional preparation/recovery model. Then refine party formation, target selection and the action model alongside the graphical and map design. No implementation commission yet.
