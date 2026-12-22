---
title: HostMigrationCore 1.3.0
slug: 1-3-0
---

This release closes the open findings from the review of 1.2.1. It adds a few settings and Blueprint nodes. Saved snapshots from 1.2.0 and 1.2.1 can still be loaded.

## Highlights

- A lobby member can no longer take over a match by announcing itself as the host.
- The Steam adapter handles lobby events on the game thread.
- The host can end the match for everyone with **End Match**. A host that leaves with a plain `open` ends it too.
- **Set Local Player Can Host** is remembered after a migration and a map change.
- The state survives in more cases: objects inside an actor, components that were added at runtime, placed actors with *Net Load on Client* off and level instances loaded at runtime.

## New

- **End Match (Travel URL, Reason)** and the event **On Match Ended By Host**. The clients leave without migrating. The host waits until they have left, at most 2 s, and then travels. **Was Match Ended By Host** tells the two kinds of disconnect apart.
- **On Host Migration Resumed** in the Host Migration Events interface, and `PostMigrationResume` in `IHostMigratable`. It runs once after both the restore and BeginPlay, in every flow. Start timers, effects and AI there.
- **Was Actor Restored**. Check it in BeginPlay to skip start values that would overwrite the restored state.
- **Can Local Player Host** and **Get Host Id**.
- **Blueprint adapter:** *On Adapter Initialized*, *On Adapter Deinitialized*, *On Begin Waiting For Host*, *On Stop Waiting For Host* and *Is Announcement Trusted*.
- **C++ adapters:** `IsAnnouncementTrusted`, `IsSameMember`, `NeedsCandidateIpAddress` and `GetTrustedHosts`. All of them have defaults, so existing adapters compile unchanged.
- **Settings:** `bEndMatchOnHostTravel` (on) and `MissingPlayerPawn` (KeepInWorld), which decides what happens to the pawn of a player who does not come back after a migration.

## Fixed

- **Host announcements.**
  - An announced address has to belong to the lobby member who wrote it. The EOS adapter also ignores a host id that names someone else.
  - A host does not yield to a player who was never in the match, who was removed from it, or who is still connected to it. Epochs more than 32 ahead are ignored.
  - Lobby ownership only goes to the host of the current match. Before, it went to whoever announced the highest epoch.
- **Steam adapter.** `LobbyEnter_t` can arrive on the online thread, as it does with SteamCorePRO and OnlineSubsystemSteam. The adapter now copies the result and continues on the game thread.
- **Leaving as the host.**
  - A plain `open` or `disconnect` on the host ends the match for the clients, as the README already said. Before, they migrated.
  - Leaving, quitting or changing map during the grace period finishes the migration first, so the handover takes a last snapshot. Before, there was no handover.
  - The clients decide what to do when the host closes the connection without reading the engine's English error text.
  - The 1.5 s wait after the host closed the connection is no longer cut short by the next frame.
- **Waiting without a Client Wait Map.** The engine reported *connection lost* again every frame while the world was held. It is now reported once.
- **Coming back quickly.** A player who returns before the host has noticed that the old connection is gone, for example after a power cut, gets their state and pawn back. Before, they started over and the old connection stayed until it timed out.
- **Set Local Player Can Host.** The choice is stored on the player's machine and sent to every new host. It also works before the player joins a match and on the host itself.
- **Actor transforms.** The successor only replaces a saved transform with its own when the actor replicates movement and is relevant to it. Before, placed actors far away moved back to where the successor last saw them.
- **Placed actors with Net Load on Client off** keep their id, so they are no longer replaced by a copy.
- **Level instances loaded at runtime** get the same ids on the new host when they are loaded at the same place.
- **Attachments.** Actors keep their relative transform, for example a weapon in a hand socket. Components that were added at runtime are attached to their parent again instead of ending up at the world origin.
- **World time.** The restored time is the time when the host was lost, also when nothing had changed in the world for a while. Before, countdowns went back to the last change.
- **Choosing the successor.** A client counts as having a snapshot only when it has one of the last 8.
- **After reconnecting,** `Get Epoch`, the host and the successor list are right at once. Before, they were those of the old host until the first update.
- **Host From Saved Snapshot** returns false in a match with other players instead of replacing it.
- **Duplicate Host Migration Id warning.** Clients no longer log it when a pawn is kept in the world.
- **EOS adapter.**
  - A notification from another lobby the player was already in, such as a party lobby, no longer moves the match.
  - A failed attribute update is kept and tried again. Before, some failures dropped the announcement.
- **Null adapter.** It uses the project's default port instead of 7777 and puts brackets around IPv6 addresses.

## Traffic

- A host without other players builds no snapshots.
- A delta that would be larger than the full snapshot is replaced by the full snapshot.
- Heartbeat and the checks for other hosts run on their own timer, so a long **Snapshot Interval** no longer delays them.
- A client gets at most one requested full snapshot every 2 s, and acknowledgements it could not have received are ignored.
- **Chunk Size** is 8 KB by default (was 16 KB), so snapshots hold up other PlayerController RPCs for a shorter time.
- The Steam and EOS adapters no longer send the players' connection addresses in the successor list.

## Upgrade notes

- **A plain `open` on the host now ends the match for the clients.** Turn off `bEndMatchOnHostTravel` if your game relies on them migrating, or call **Leave Session**.
- Move code that starts timers, effects or AI from *On Host Migration Restored* to *On Host Migration Resumed* if it needs the actor to have begun play.
- SaveGame references to objects inside an actor now restore the object itself when its class has SaveGame properties. Before, they came back as null when the object was created at runtime.
- `ListenPort` on the Null adapter is 0 by default, which means the project's default port. Adapters that set it keep their value.
- In Shipping builds the debug overlay needs `bShowDebugOverlay`. The console variable alone no longer shows it.
- All players in a match need the same version of the plugin. The snapshot format and the network calls have changed since 1.2.1.
