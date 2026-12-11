# Stepwise: timing design

Status: living design, 2026-12-11. Not an implementation specification.

## Confirmed behavior

True turn-based play; elapsed real-world time spent deciding does not advance simulation. Initial action order is influenced by surprise, character speed and similar initiative factors. Each entity then acts when ready. Different actions impose different delays until that entity can act again, e.g. a quick dagger stab might cost 2 time units (TU) while a complex spell might cost 10 TU. Players and enemies share this model. Values are examples, not balanced defaults. No fixed combat rounds required.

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

## Shared party movement (open)

The party moves as a shared grid position and facing, while its characters may be independently ready.

| Candidate policy | Behavior | Tradeoff |
|---|---|---|
| Acting character | Spend the selected/ready member's action to move or turn the party | Simple queue; potentially unfair or exploitable if one fast member moves everyone |
| Collective | Move consumes time for every member under explicit readiness/recovery rules | Cohesive party; may stall movement due to a single slow member |
| Separate locomotion schedule | Shared movement has its own readiness independent of character actions | Flexible combat and vehicle/crew model; requires careful input arbitration and restrictions |

All three are suggestions; no selection yet. The separate locomotion schedule is the initial assistant preference, not a confirmed decision. Whether a game can choose the policy is likewise open.

If movement has a separate schedule, define what happens when locomotion is ready but no character is, when a member is ready but movement is not, and when both are ready. Avoid forcing the player to manually pass every idle member during ordinary exploration. Movement/turning while casting, immobilized, recovering or changing form must have explicit rules. Prevent free repositioning via zero-cost turn/move loops; avoid extra actor actions from entering or leaving encounters.

## Exploration and environmental timing (proposal)

One continuous world clock for exploration and combat is attractive. Steps, turns, door opening, searches, object manipulation and waiting may consume configurable TU. Torches, poison, enemy patrols, traps and other timed effects can progress against simulation time. Inspection, character sheets and planning consume no time. Clarify which actors are scheduled during peaceful exploration and inactive/distant scenes, whether and how encounter initiative is initialized, how new actors join, and whether facing changes cost time. Avoid repeatedly rolling initiative or clearing recovery to exploit combat entry. Safe exploration must not require dozens of meaningless individual passes per step.

## Interface and tests (proposed)

Optional upcoming-ready queue with visible actor identity, current time and relative TU until readiness. Show actual known upcoming events, not speculative enemy action choices; optional preview of a selected action's effective cost/next readiness. Make expensive attacks vs quick attacks intuitive without mental arithmetic. Input and visual transitions must never advance time by themselves.

Future tests: unequal action costs, initial initiative/surprise, deterministic ties, AI vs human ordering, no elapsed real-time advancement, invalid/free inspection actions, positive costs, death/removal and scheduled-effect cancellation, movement arbitration, transition between exploration/combat, and save/restore of exact queue/time once persistence exists.

## Next discussion

Choose how party locomotion and individual character readiness interact, especially in routine exploration and when engaged in combat. Then refine the action model and prepare a narrow first vertical slice.
