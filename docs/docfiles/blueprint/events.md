---
sidebar_position: 2
title: Events
---

# Host Migration Events

Implement the **Host Migration Events** interface (Class Settings → Interfaces → Add) on an actor, a component, the
PlayerState, the GameState or the GameMode.

## On Host Migration Save

Runs on the host right before the object is written into a snapshot. Copy transient state into SaveGame variables here,
for example the remaining time of a timer or the current AI target.

It runs every **Snapshot Interval** while other players are connected, and also when **Save Snapshot To Slot** or a
handover takes a snapshot, so keep it cheap.

## On Host Migration Restored

Runs on the new host after everything is restored and references to other migrated actors point at the right actors
again. Use it to update things that depend on the restored state. During a migration it runs **before BeginPlay**, so
start timers, effects and AI in **On Host Migration Resumed** instead.

- PlayerStates get it when their player reconnects.
- Kept and respawned pawns of [returning players](../features/players-coming-back) get it too.

## On Host Migration Resumed

Runs once, after both **On Host Migration Restored** and **BeginPlay**. Restart timers, effects and AI here.

## Order against BeginPlay

| When | Order |
|---|---|
| A migration | Restored, BeginPlay, Resumed |
| A migration with [Wait For Game Ready](../features/game-ready) | BeginPlay, Restored, Resumed |
| A player who comes back later (PlayerState and pawn) | BeginPlay, Restored, Resumed |

In the first case, start values that BeginPlay sets (health to max health) would overwrite the restored ones. Check
**Was Actor Restored** on the subsystem first:

1. **BeginPlay:** add a **Branch** on **Was Actor Restored** with **Self** as the actor.
2. Set the start values only on **False**.

## Example: a round timer

1. Add a SaveGame float `RemainingTime` to the GameState, and add **Host Migration Events** to its interfaces.
2. **On Host Migration Save:** `RemainingTime = Get Timer Remaining Time by Handle (RoundTimer)`.
3. **On Host Migration Resumed:** `Set Timer by Event (RoundEnded, RemainingTime)`. It replaces the timer that
   BeginPlay started.

![Round timer GameState: Set Timer by Event on BeginPlay, Remaining Time saved in On Host Migration Save and the timer started again in On Host Migration Resumed](../../../static/img/blueprints/BP_RoundGameState_EventGraph.png)

The events show up under **Interfaces** in the My Blueprint panel once the interface is added. Only `RemainingTime`
needs **SaveGame**. The timer handle is not valid on the new host, and **On Host Migration Resumed** sets it again.

To save a point in time instead (for example `RoundStartTime = Get Game Time in Seconds`), convert it with **To
Restored World Time** on the subsystem in **On Host Migration Restored**. The new world's clock starts from zero. See
[World time](../features/what-gets-saved#world-time).

## Showing a "reconnecting" message

The built-in overlay already does this. For your own UI, bind **On State Changed** on the subsystem, or set an
**Overlay Widget Class**. See [Pause and overlay](../features/pause-and-overlay).
