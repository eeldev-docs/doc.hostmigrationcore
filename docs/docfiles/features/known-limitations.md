---
sidebar_position: 12
title: Known limitations
---

# Known limitations

## What does not carry over

- Timers, animation state and in-flight RPCs, unless you save them yourself. See
  [Restoring timers](what-gets-saved#restoring-timers).
- Attributes, active effects and granted abilities of the Gameplay Ability System. Write them in
  [`IHostMigratable`](../cpp/host-migratable) on the owner of the Ability System Component.
- Actors without a Host Migration Id. References to them only survive for placed actors.
- References to the PlayerStates of players who have not reconnected yet come back as null. Store the unique net id if
  you need it later.
- Soft object pointers (`TSoftObjectPtr`) to actors spawned at runtime. Use hard or weak pointers.
- The blackboard and behavior tree progress of AI controllers without a Host Migration Id.
- Owners that are neither migrated actors nor a player's PlayerController, and owners whose player does not return
  during the grace period.
- Custom match states. Only "in progress" and "ended" are restored.
- Movement and physics velocity, unless **Save Motion** is on. See
  [Movement and physics](what-gets-saved#movement-and-physics).
- After a crash, progress made since the last snapshot.

## Levels

- Placed actors in a level that was unloaded on the old host come back as they are placed in the level. See
  [Level streaming and World Partition](what-gets-saved#level-streaming-and-world-partition).
- In PIE, a placed actor with **Net Load on Client** off counts as spawned at runtime until its level has been saved and
  opened again.

## Traffic and connections

- A record that changes at all is sent again in full, and the host hashes every record each **Snapshot Interval**. Large
  records that change often (big inventories) cost their full size every time.
- A kept pawn (**Keep In World**) is a new actor with the old pawn's id and state. References to the old pawn from
  actors without an id go stale.
- Rejoining and split-brain detection need an adapter with presence and announcements (Steam, EOS). With Null, two
  hosts can still happen on a LAN.
- On Steam, a client keeps trying to rejoin a crashed host until Steam removes it from the lobby or its heartbeat has
  not changed for **Heartbeat Timeout**.
- Split screen is not supported. A machine takes part with its first local player.
